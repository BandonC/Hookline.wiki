# Architecture

Three logical components, all on Cloudflare. D1 (SQLite) via Drizzle is the **single
source of truth**; the Durable Objects schedule and deliver but do not become a second
source of truth.

```
            POST /v1/events
                  │
                  ▼
        ┌───────────────────┐        poke (fire-and-forget)      ┌──────────────────────┐
        │   Ingestion API   │ ───────────────────────────────▶  │   Per-endpoint DO     │
        │  (Hono / Worker)  │                                    │  scheduler + delivery │
        └─────────┬─────────┘                                    └──────────┬───────────┘
                  │ write `pending`                                          │ alarm() fires
                  ▼                                                          │ load due events
        ┌───────────────────┐ ◀────────────────────────────────────────────┘ sign + POST + record
        │   Cloudflare D1   │           source of truth                       │
        │  (Drizzle / SQLite)│ ◀───────────────────────────────────┐         ▼
        └─────────┬─────────┘                                       │   target endpoint
                  ▲                                                 │   (consumer's server)
                  │ reads                                           │ acquire / release slot
        ┌─────────┴─────────┐                              ┌────────┴───────────┐
        │  Read-only        │                              │  Coordinator DO    │
        │  Dashboard (Next) │                              │  (fair scheduling) │
        └───────────────────┘                              └────────────────────┘
              ▲
              │  */5 * * * *  reconciliation cron re-pokes stuck `pending` events
              └──────────────────────────────────────────────────────────────────
```

## 1. Ingestion API — Hono on Cloudflare Workers

`packages/api/src/index.ts` + `src/routes/`. Accepts events and endpoint/tenant CRUD.

On `POST /v1/events`, in order:

1. Require a bearer token (the endpoint's `ingest_key`) — cheap pre-check before any work.
2. Read the body with a hard 128 KB cap enforced *during* the read.
3. Validate it's a JSON object with `endpoint_id` + `payload` (+ optional `ordering_key`).
4. Load the endpoint, constant-time compare the presented key against its `ingest_key`.
5. Check the per-endpoint ingestion rate limit (token bucket in a DO).
6. Generate `evt_<nanoid>`, write the event to D1 as `pending` with `next_attempt_at = now`.
7. **Poke** the owning (sub-)DO to schedule delivery — fire-and-forget via `waitUntil`.
8. Return `202 Accepted`.

**Ingestion never blocks on delivery** — this is a project invariant. The poke is
best-effort; a lost poke is recovered by the reconciliation cron.

## 2. Per-endpoint Durable Object — the scheduler *and* the delivery worker

`packages/api/src/do/endpoint-do.ts`. Each endpoint gets its own DO instance
(`idFromName(endpointId)`). It uses the DO **alarm** API to wake at the exact moment a
delivery is due, loads the event from D1, signs it, `POST`s to the target, records the
attempt, and on failure re-arms its own alarm with backoff. This is the in-house
scheduler that replaces a managed queue.

See [[Durable Objects]] for the full delivery loop and [[v2 Features]] for how ordered
delivery shards this DO into sub-DOs.

### Why DO alarms instead of Cloudflare Queues

Cloudflare Queues requires the Workers Paid plan ($5/mo); DO alarms are on the free tier.
More importantly, Queues' retry delay is not a real configurable backoff-with-jitter
curve, so the backoff has to be computed in code anyway — meaning "the platform handles
retries" was never fully true. Owning the scheduler on DO alarms is $0, gives exact
(sub-second) retry timing, and is the *same primitive* v2 builds on.

## 3. Dashboard — Next.js on Cloudflare Workers (via OpenNext)

`packages/dashboard/`. **Read-only.** Lists endpoints, recent deliveries, per-event
attempt history, and dead-lettered events. No mutation routes, no retry buttons — this
keeps its security surface trivial. See [[Dashboard]].

## Supporting Durable Objects (v2)

- **Coordinator DO** (`SchedulerDO`, single instance) — meters every delivery so one
  noisy tenant can't exhaust shared platform capacity. See [[v2 Features]] § Fair scheduling.
- **Per-endpoint ingestion limiter** (`IngestLimiterDO`, one per endpoint) — a token
  bucket on `POST /v1/events` so a compromised publisher can't flood. See [[Security]].

## Reconciliation cron — the at-least-once backstop

`scheduled()` in `src/index.ts`, running every 5 minutes. It queries D1 for `pending`
events past their `next_attempt_at` and re-pokes each owning DO. It **never delivers
directly** — delivery is always the DO's job, so there is exactly one delivery code path.
Re-poking a DO whose alarm is already correct is a no-op, which is what makes the backstop
idempotent.
