# Durable Objects

Hookline runs three Durable Object classes, all SQLite-backed (the free-tier variant,
registered via `new_sqlite_classes` in `wrangler.toml`).

| Class | Binding | Instancing | Role |
| --- | --- | --- | --- |
| `EndpointDO` | `ENDPOINT_DO` | one per endpoint (or sub-DO per shard) | scheduler + delivery worker |
| `SchedulerDO` | `SCHEDULER_DO` | single (`idFromName("scheduler")`) | fair-scheduling coordinator |
| `IngestLimiterDO` | `INGEST_LIMITER` | one per endpoint | ingestion token bucket |

---

## EndpointDO — the heart of the system

`packages/api/src/do/endpoint-do.ts`. This is where correctness is easiest to get subtly
wrong, and where the four project invariants live. It is both the scheduler and the
delivery worker.

### The delivery loop

1. The ingestion API (or the cron) **pokes** the DO via `fetch()` with a due event. The DO
   persists its `endpointId` (and `shard`, for sub-DOs) and arms an alarm to the soonest
   due time — only ever moving an existing alarm *earlier*.
2. `alarm()` fires. The DO loads this endpoint's due `pending` events from D1.
3. For each event, `deliver()` signs it, `POST`s with a 10 s timeout, records exactly one
   attempt row, and decides: delivered → done; failed and under 6 attempts → schedule a
   retry; failed at 6 attempts → mark `failed` + dead-letter.
4. After the loop, if pending events remain, the alarm re-arms to the next soonest due time.

`alarm()` is **safe to run twice** — the platform may retry it if it throws. Idempotency
comes from reloading pending events from D1 on every run; anything already delivered is no
longer pending, so it isn't reloaded.

### Why the poke carries `endpointId`

A DO addressed by `idFromName(endpointId)` cannot recover its own name from `state.id`
(`idFromName` is one-way). So every poke re-asserts the endpoint id (and shard) into DO
storage, which is also what makes the DO self-healing: the only thing that arms the alarm
is the poke handler, so `alarm()` can never fire without an id to scope its query to.

### Two alarm paths (v2 sharding)

The DO's identity decides which path runs — derived from the **event row alone**, never the
`endpoints.ordered` flag (so ingestion, the cron, and the DO never race on a flag flip):

- **Bare DO** (no shard) — drains *all* due events whose `ordering_key IS NULL`, in
  parallel within the endpoint. This is the v1 path, unchanged.
- **Sub-DO** (shard = a number) — for each `ordering_key` this shard owns, delivers only
  the **head** (oldest by `created_at`) and only if it is due. Younger same-key events
  wait. This is strict per-key serialization. See [[v2 Features]] § Ordered delivery.

### The four invariants

1. **Backoff is computed here, in code** (decorrelated jitter) — never read from a platform
   retry config.
2. **Signing covers `timestamp.body`, event ID inside the body** — the Stripe construction.
3. **Exactly one attempt row per attempt, batched** with the event mutation in a single D1
   `batch()` call (one round trip, atomic-ish).
4. **Bounded response read** — at most 1 KB, enforced *during* the read with a cancelled
   stream, never `await res.text()` then `.slice()`.

See [[Delivery Semantics]] and [[Security]] for the why behind each.

### Gate ordering inside `alarm()`

When the breaker and rate-limit and tenant gates are all in play, each due event passes:

```
circuit breaker  →  due + owned  →  rate limit  →  tenant slot  →  deliver()
```

A defer at any gate sets `events.last_defer_reason`, leaves `status` / `attempt_count`
untouched, writes **no** `delivery_attempts` row, and re-arms the alarm to the relevant
retry time. It also pushes `next_attempt_at` forward to that same re-arm time — so the
reconciliation cron (which treats a past-due `pending` event as a lost poke) doesn't keep
re-poking an already-armed DO every run, which would otherwise drag the alarm back to the
past and re-evaluate the breaker on each cron tick instead of once per open window.

---

## SchedulerDO — the fair-scheduling coordinator

`packages/api/src/do/scheduler-do.ts`. A single instance holding per-tenant credit /
in-flight state and the global slot ledger. Every `EndpointDO` calls `/acquire` before
`deliver()` and `/release` after, so fairness is enforced at the one place that can see
across tenants.

- **Pure decision logic** lives in `scheduler.ts` (credit accrual, the acquire decision) so
  it is unit-testable without a Workers runtime. The DO owns only storage + HTTP — the same
  split as `backoff.ts` vs `endpoint-do.ts`.
- **Fails open:** if the coordinator is unreachable, delivery proceeds, because at-least-once
  is sacred and fairness is not.
- **Lazy TTL sweep:** a slot whose holder crashed mid-delivery is reclaimed on the next
  `/acquire` (held-slot TTL 30 s), so a dropped `/release` can't leak capacity.

See [[Algorithms]] § Deficit round-robin for the credit math.

---

## IngestLimiterDO — the ingestion token bucket

`packages/api/src/do/ingest-limiter-do.ts`. One instance per endpoint. The ingestion route
awaits a `/check` before accepting an event, so a compromised publisher can't flood D1 and
delivery past a defensive per-endpoint cap (100 rps, burst 200). It is a DO rather than a
bare counter because the DO serializes concurrent checks, keeping the bucket correct under
parallel ingestion. Decision math lives in `ingest-limit.ts`. See [[Security]].
