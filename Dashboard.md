# Dashboard

A minimal **read-only** observability UI. Next.js (App Router) on Cloudflare Workers via
OpenNext. `packages/dashboard/`.

## The one rule that defines this package: it is READ-ONLY

The dashboard *reads* delivery state. It does **not** create, retry, delete, or mutate
events or endpoints. No mutation routes, no action buttons that change server state. An
event-replay button and endpoint-management UI are explicitly future work — not snuck in.

This keeps the security surface trivial: a read-only dashboard can't be tricked into
triggering deliveries or leaking signing secrets.

## Pages

| Route | Shows |
| --- | --- |
| `/` (Overview) | endpoints table (URL, ordered, rate limit, breaker state, pending count) + recent deliveries (event, tenant, endpoint, status, attempts, next attempt) |
| `/events/[id]` | one event with its full per-attempt history; for pending ordered events, surfaces the head it is blocked behind (per-key HOLB) |
| `/dead-letters` | events that exhausted retries, with `final_error` and failure time |

The overview's breaker cell renders the live disposition: `OK` (closed), `Half-open`, or
`Open (Ns)` with a server-rendered countdown to `breaker_open_until`.

## Data access

- Reads D1 **server-side** (server components / queries in `lib/queries.ts`). D1 and internal
  query shapes are never exposed to the client.
- Imports row types from `@hookline/db` — never redefines a delivery or event shape.
- **`signing_secret` and `ingest_key` are never selected.** Endpoint reads use an explicit
  `publicEndpointColumns` list so the credentials aren't even loaded into memory.

## Auth & the public demo

Gated by HTTP Basic Auth (`middleware.ts`, credential `DASHBOARD_BASIC_AUTH` as
`user:password`). Fail-closed by default.

`DASHBOARD_PUBLIC=true` is an opt-out for the seeded portfolio demo: it skips the Basic Auth
gate **and** redacts every `response_snippet` to `[redacted]` (preserving the "there was a
response" vs "network error (null)" distinction). Leave it unset for any real deployment.

## Conventions

TypeScript strict; server components by default, `"use client"` only where interactivity
needs it. The styling system is chosen per-package (CSS modules here) and not mixed. The job
is to *see* delivery state clearly — polish data clarity, not feature count.
