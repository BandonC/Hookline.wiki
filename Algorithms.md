# Algorithms

Each algorithm is present because the domain requires it. The pure math is split out of the
Durable Objects into standalone, seeded-test-friendly modules.

---

## Decorrelated jitter backoff

`packages/api/src/backoff.ts`. Retry delay for a failed delivery.

```
next = min(CAP, random_between(BASE, prev * 3))
```

- `BASE = 1 s`, `CAP = 1 h`.
- `prev` is the *actual* delay used last time (persisted as `events.last_delay_ms`) — this
  is the stateful part that makes it a random walk, not memoryless jitter.
- The RNG is injectable so tests can seed it.

**Why decorrelated and not full/equal jitter:** when many events to the same dead endpoint
back off together, decorrelated jitter spreads them best and avoids a thundering herd on
recovery. (AWS, *Exponential Backoff and Jitter*.)

This is computed in code, not read from any platform retry config — owning the scheduler is
the whole reason the curve is real, explainable code.

---

## Consistent hashing (ordered delivery)

`packages/api/src/sharding.ts`. Maps `(endpoint, ordering_key) → one of K sub-DOs`.

```
shard = uint32(SHA-256(ordering_key)[0..4], big-endian) mod K     where K = 16
doName = shard === null ? endpointId : `${endpointId}#${shard}`
```

Web Crypto only, no deps. Stable across Worker invocations and across packages, so
ingestion, the cron, and the DO all derive the same shard from the same key. K is fixed in
code (not per-endpoint) — changing it later would re-route existing pending events to
different sub-DOs.

---

## Deficit round-robin (fair scheduling)

`packages/api/src/scheduler.ts` (pure) + `tenancy.ts` (constants). Per-tenant credit + slot
accounting in the coordinator DO.

- **Lazy accrual:** on each `/acquire`, a tenant gains `(elapsed / 1000ms) × weight` credits,
  capped at `CREDIT_CAP_PER_TENANT = 10`. Accrual is computed against elapsed wall time, not
  a clock tick — the event-driven equivalent of DRR's round duration.
- **Acquire decision order** (each layer's retry hint reflects what must change next):
  1. `globalInFlight ≥ GLOBAL_MAX_IN_FLIGHT (50)` → deny `global_cap` (protect the platform).
  2. `tenant.inFlight ≥ tenant cap` (default 10) → deny `tenant_cap` (protect other tenants).
  3. `credits < 1` → deny `no_credits` (DRR fairness), retry after credit-accrual time.
- **Grant** spends one credit and increments both in-flight counters. **Release** decrements
  in-flight; credits are **not** refunded (the slot was consumed by a real attempt).
- New / idle tenants start at the full credit cap, so a first event isn't denied for lack of
  accrual. Weight scales steady-state throughput, **not** burst size.

| Constant | Value |
| --- | --- |
| `GLOBAL_MAX_IN_FLIGHT` | 50 |
| `DEFAULT_TENANT_MAX_IN_FLIGHT` | 10 |
| `CREDIT_CAP_PER_TENANT` | 10 |
| `ACCRUAL_INTERVAL_MS` | 1000 |
| `SLOT_TTL_MS` | 30 000 |

---

## Token bucket (rate limiting)

`packages/api/src/rate-limit.ts` (outbound) and `ingest-limit.ts` (inbound). Stateless
outbound replay:

```
tokens = burst                              // anchor at window start
for each attempt t in [now - window, now]:  // sorted ascending
    tokens = min(burst, tokens + rate * (t - prev) / 1000) - 1
tokens = min(burst, tokens + rate * (now - prev) / 1000)
```

- `bucketWindowMs = ceil(burst * 1000 / rate)` — across any quiet gap that long the bucket
  refills to full, so older history can be ignored.
- `nextTokenAvailableAt(tokens, rate, now)` gives the defer alarm time when the bucket is dry.
- Reconstructing fill from `delivery_attempts` keeps D1 the source of truth and survives DO
  eviction with no persisted bucket state.

The inbound ingestion limiter (`ingest-limit.ts`) is the same idea but **stateful** in the
`IngestLimiterDO` (it gates *before* an attempt exists to replay).

---

## Circuit-breaker state machine

`packages/api/src/circuit-breaker.ts` (pure math) + the CAS transitions in `endpoint-do.ts`.

- **Failure rate** is a pure function of the attempt window — replayed statelessly, same as
  the rate-limit bucket.
- **State + timers** (`closed`/`open`/`half_open`, `open_until`) are persisted on the
  endpoint row, because a wall-clock timer and a shared half-open trial slot across K DOs
  cannot be reconstructed from attempts alone. *"Replay what we can; persist what we must."*
- `shouldTrip` requires **both** `count ≥ minSamples (5)` and `rate ≥ threshold` — so a
  single failure on a quiet endpoint never opens the breaker.

| Constant | Value |
| --- | --- |
| `BREAKER_WINDOW_MS` | 30 000 |
| `BREAKER_MIN_SAMPLES` | 5 |
| `BREAKER_OPEN_SEC_DEFAULT` | 30 |
| `BREAKER_THRESHOLD_PCT_DEFAULT` | 50 |

See [[v2 Features]] § Circuit-breaking for the operational state diagram.
