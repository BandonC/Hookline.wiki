# Delivery Semantics

These are the defining decisions; everything else follows from them.

| Property | Choice | Rationale |
| --- | --- | --- |
| Delivery | **At-least-once** | Exactly-once is impossible over HTTP. Receivers may see duplicates and dedupe on event ID. |
| Ordering (v1) | No guarantee | Ordering is expensive (head-of-line blocking). v1 does not promise it. |
| Ordering (v2) | Opt-in per endpoint | Endpoints may request strict per-key ordering. See [[v2 Features]]. |
| Idempotency | Receiver-side, via event ID | Each event carries a unique `evt_<nanoid>` ID used as the idempotency key. |
| Authenticity | HMAC-SHA256 + timestamp | Payloads are signed so receivers verify origin; the timestamp prevents replay. |

## At-least-once is sacred

An event is delivered **at least once** or it lands in `dead_letters` — never a silent
drop. Two mechanisms enforce this:

1. The DO delivery loop, which retries on the backoff curve and dead-letters on exhaustion.
2. The reconciliation cron, which re-pokes any `pending` event a lost poke would otherwise
   strand.

Receivers are expected to dedupe on the event ID, because a duplicate delivery is always
possible (e.g. the receiver returns `200` but the response is lost before Hookline records
it — Hookline will retry, the receiver sees the event twice).

## The retry lifecycle

```
pending ──deliver()──▶ 2xx ───────────────▶ delivered
   │                    │
   │                    └─ non-2xx / timeout / network error
   │                              │
   │                    attempt < MAX_ATTEMPTS (6)
   │                              │
   └───◀── re-arm alarm on decorrelated-jitter backoff ───┘
                                  │
                       attempt == MAX_ATTEMPTS (6)
                                  ▼
                       failed  +  dead_letters row
```

- **Max attempts:** 6 (`MAX_ATTEMPTS` in `endpoint-do.ts`).
- **Request timeout:** 10 s per attempt (`AbortSignal.timeout`).
- **Success:** HTTP status in `[200, 300)`. Everything else — including a network error or
  timeout where no status was returned — counts as a failure.
- **Backoff:** decorrelated jitter, base 1 s, cap 1 h, computed in code. See [[Algorithms]].
- **Every attempt** writes exactly one row to `delivery_attempts`, batched atomically with
  the event mutation. See [[Data Model]].

## Signature construction (the Stripe scheme)

Each delivery `POST` carries:

| Header | Value |
| --- | --- |
| `X-Hookline-Timestamp` | Unix seconds at send time (fresh per attempt) |
| `X-Hookline-Signature` | `v1=<hex>` — HMAC-SHA256 of `` `${timestamp}.${rawBody}` `` |
| `X-Hookline-Event-Id` | The event ID — **convenience only, not the source of authority** |

`rawBody` is `{"id": "<event_id>", "payload": {...}}`, signed byte-for-byte as it is sent.

Two load-bearing invariants:

- **The signature covers `timestamp.body`, not just the body.** Signing only the body would
  lose replay protection.
- **The event ID lives inside the signed body.** The `X-Hookline-Event-Id` header is a
  convenience; a receiver must trust the ID inside the verified body, never the header.

A retry re-signs with a fresh timestamp, so the receiver's replay window is measured from
the actual send, not the original ingestion. See [[Security]] for verification guidance.

## What is never persisted

- Full event payloads are never logged.
- The receiver's response body is stored only as a **1 KB-capped snippet** in
  `delivery_attempts.response_snippet`, read with a hard byte cap (never read-then-slice).
- On dead-letter, `final_error` is bounded: the last status code (`HTTP 503`) or the
  network error name — never the payload or a response body.
