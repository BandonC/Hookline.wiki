# Data Model

Cloudflare D1 (SQLite) via Drizzle. `packages/db/src/schema.ts` is the **single source of
truth** — migrations, inferred types, and every query elsewhere derive from it. The API
Worker and the dashboard both import the inferred row types (`Endpoint`, `Event`,
`DeliveryAttempt`, `Tenant`, `DeadLetter`) rather than redefining shapes by hand.

v1 shipped four tables; v2 added `tenants` and extended `endpoints` / `events` with feature
columns (noted below).

## Tables

### `tenants` (v2) — the unit of fairness

| Column | Type | Notes |
| --- | --- | --- |
| `id` | text PK | `ten_<nanoid>` |
| `name` | text | |
| `weight` | int | DRR credit accrual rate; default `1` |
| `max_in_flight` | int? | per-tenant concurrency override; null = code default |
| `created_at` | int (ms) | |

A default tenant row (`ten_default`) is inserted by migration to satisfy the non-null FK on
pre-migration endpoints.

### `endpoints` — registered delivery targets

| Column | Type | Notes |
| --- | --- | --- |
| `id` | text PK | `ep_<nanoid>` |
| `tenant_id` | text FK → tenants | v2; non-null, DB-default `ten_default` |
| `url` | text | SSRF-validated at creation; https only |
| `signing_secret` | text | outbound HMAC secret; **encrypted at rest**, shown once |
| `ingest_key` | text | inbound publish credential; **encrypted at rest**, shown once |
| `description` | text? | |
| `ordered` | bool | v2 opt-in ordered delivery; default `false` |
| `rate_limit_rps` / `rate_limit_burst` | int? | v2 outbound rate limit; both-or-neither |
| `circuit_breaker_enabled` | bool | v2 breaker intent flag; default `false` |
| `breaker_open_sec` / `breaker_threshold_pct` | int? | v2 breaker tunables; null = default |
| `breaker_state` | enum | `closed` / `open` / `half_open`; managed by the DO via D1 CAS |
| `breaker_opened_at` / `breaker_open_until` | int (ms)? | breaker runtime timers |
| `created_at` | int (ms) | |

### `events` — ingested events

| Column | Type | Notes |
| --- | --- | --- |
| `id` | text PK | `evt_<nanoid>` — **IS the idempotency key** |
| `endpoint_id` | text FK → endpoints | |
| `payload` | text (JSON) | |
| `status` | enum | strict: `pending` / `delivered` / `failed` |
| `attempt_count` | int | default `0` |
| `next_attempt_at` | int (ms)? | null = not currently scheduled |
| `last_delay_ms` | int? | previous decorrelated-jitter delay (the stateful `prev`) |
| `ordering_key` | text? | v2; nullable, required-when-ordered enforced at the API |
| `last_defer_reason` | enum? | v2; `rate_limited` / `breaker_open` / `tenant_throttled` |
| `created_at` | int (ms) | |

### `delivery_attempts` — one row per attempt

| Column | Type | Notes |
| --- | --- | --- |
| `id` | text PK | `att_<nanoid>` |
| `event_id` | text FK → events | |
| `attempt_number` | int | |
| `status_code` | int? | null on network error / timeout |
| `response_snippet` | text? | capped 1 KB, enforced in the DO during the read |
| `latency_ms` | int? | |
| `attempted_at` | int (ms) | set explicitly to ms precision (rate-limit replay needs it) |

### `dead_letters` — events that exhausted retries

| Column | Type | Notes |
| --- | --- | --- |
| `event_id` | text PK → events | |
| `failed_at` | int (ms) | |
| `final_error` | text? | bounded: `HTTP <code>` or a network error name |

## Indexes

| Index | Columns | Why |
| --- | --- | --- |
| `pending_due_idx` | `events(status, next_attempt_at)` | reconciliation cron scans pending-by-due-time |
| `ordered_head_idx` | `events(endpoint_id, ordering_key, status, created_at)` | per-key head query for ordered delivery |
| `attempt_by_event_time_idx` | `delivery_attempts(event_id, attempted_at)` | rate-limit bucket replay + breaker window |

## Schema rules

- `events.id` **is** the idempotency key — there is no separate idempotency column.
- `events.status` is a strict three-value enum. No other values are permitted.
- `endpoints.ordered` was present from v1 (defaulting `false`) so enabling v2 ordering
  needed no migration.
- `delivery_attempts.response_snippet` exists to hold a *bounded* snippet; the 1 KB cap is
  enforced in the delivery code, not the column.

## Migrations

Generated with `drizzle-kit generate` (never hand-edited), applied via Wrangler from the
`api` package (`wrangler d1 migrations apply`). Existing migration files are an applied
history — never squashed or deleted. The current chain runs `0000`–`0007`.
