# v2 Features

All four v2 features build on the same per-endpoint Durable Objects v1 already uses (fair
scheduling adds one shared coordinator DO), so v2 adds effectively **zero infrastructure**
and stays within the free tier. The v1→v2 progression was the point: each v1 choice left
room for v2 rather than painting it into a corner.

---

## 1. Ordered delivery (the centerpiece)

**Opt-in** per endpoint via the `ordered` flag, plus an `ordering_key` carried on each
event. Events sharing `(endpoint, ordering_key)` deliver **serialized in `created_at`
order, one in-flight**; different keys deliver in parallel.

### Consistent hashing maps keys to sub-DOs

`(endpoint, ordering_key) → one of K = 16 sub-DOs` via `SHA-256(ordering_key) mod K`
(`sharding.ts`). Same-key events always land on the same partition, so the algorithm is
**load-bearing**, not decorative. The shard is derived from the event row alone, so
ingestion, the cron, and the DO all agree on ownership with no flag-flip race:

```
ordering_key = null  →  bare DO  (idFromName("ep_x"))      — parallel, v1 path
ordering_key = "k"   →  sub-DO   (idFromName("ep_x#7"))    — serialized per key
```

### Per-key head-of-line blocking

A sub-DO delivers only the **head** (oldest `created_at`) of each key it owns. A stuck event
blocks only its own key's queue; it dead-letters on retry exhaustion (the existing
at-least-once path), then the queue advances. **Other keys keep flowing.**

**The exposed tradeoff:** per-key throughput is capped at one in-flight delivery. Chatty
keys cap there; the rest of the endpoint doesn't. Same-shard different-key deliveries
serialize at the sub-DO — the known cost of finite K, not a correctness issue.

The dashboard surfaces "this event is waiting behind the head of its key's queue" so per-key
HOLB is distinguishable from an ordinary scheduled retry. See [[Dashboard]].

---

## 2. Fair scheduling

Endpoints belong to **tenants**, and a single coordinator Durable Object (`SchedulerDO`)
meters every delivery so one noisy tenant can't exhaust the shared Cloudflare subrequest /
D1 budget the others depend on.

The real starvation risk under per-endpoint DOs isn't queue order — DOs are already isolated
— it's **shared platform capacity**. So the fix is per-tenant in-flight concurrency caps
with **weighted, idle-accruing credits** (deficit-round-robin in spirit, applied to slots
rather than queue position):

- Each `EndpointDO` calls `/acquire` before `deliver()` and `/release` after.
- A grant requires `globalInFlight < 50`, `tenant.inFlight < tenant cap`, and `credits ≥ 1`.
- Credits accrue lazily at `weight` per second, capped per tenant; a grant spends one.
- The coordinator **fails open** with logging — at-least-once outranks fairness.

See [[Algorithms]] § Deficit round-robin and [[Durable Objects]] § SchedulerDO.

---

## 3. Per-endpoint rate limiting

A **token bucket** on outbound delivery so Hookline never floods a receiver beyond its
configured capacity (`rate_limit_rps` + `rate_limit_burst`).

- **Stateless:** the bucket holds no state of its own. Its current fill is *reconstructed*
  from the recent `delivery_attempts` history, so D1 stays the source of truth and the gate
  survives DO eviction with zero work.
- **Defer-not-drop:** a throttled event waits (`last_defer_reason = rate_limited`, alarm
  re-armed to the next-token time); it is **never failed** for being rate-limited.
- **Per-DO:** each sub-DO replays only its own shard's attempts, so an ordered endpoint's
  effective capacity is `K × rate`.

See [[Algorithms]] § Token bucket.

---

## 4. Circuit-breaking adaptive retry

A per-endpoint **closed → open → half-open** state machine driven by a rolling-window
failure rate, replacing fixed-schedule backoff while the breaker is open.

- **Closed:** deliver normally; observe a 30 s window of attempts. If ≥ 5 samples and the
  failure rate ≥ threshold (default 50%), CAS the breaker **open**.
- **Open:** defer all due events (`last_defer_reason = breaker_open`) until `open_until`
  (default 30 s), sparing the failing receiver.
- **Half-open:** exactly one DO wins an `open → half_open` CAS and delivers a single trial
  event. Success → CAS **closed**; failure → CAS back **open** with a fresh timer.

Breaker **state** is persisted on the endpoint row and shared across the bare DO + K sub-DOs
via **D1 compare-and-swap** (`UPDATE ... WHERE id=? AND breaker_state=?`), so only one DO
ever wins a given transition. The **failure rate** is replayed statelessly from
`delivery_attempts` — same pattern as the rate-limit bucket. See [[Algorithms]] § Circuit
breaker.

---

## Why these, and what was deliberately excluded

| Algorithm | Why it's here |
| --- | --- |
| Consistent hashing | same-key events must stay on the same partition for ordering |
| Deficit / weighted round-robin | fair scheduling across tenants |
| Token bucket | per-endpoint outbound rate limiting |
| Circuit-breaker state machine | stop hammering a failing endpoint |

**Excluded on purpose:** a Bloom filter for idempotency (keys are low-volume and need
exactness — false positives would harm correctness), and a custom timing wheel for retry
scheduling (the DO alarm already schedules precisely).
