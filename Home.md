# Hookline

> Reliable webhook delivery service. Applications send it events; it guarantees
> delivery to consumer-registered HTTP endpoints with **at-least-once** semantics,
> signed payloads, automatic retries, and a dead-letter path for failures.

Hookline sits in the middle of every "Stripe sent your server a `payment.succeeded`
event" interaction — the part that handles signing, retries, failure isolation, and
delivery bookkeeping. An upstream application `POST`s an event; Hookline takes
responsibility for delivering it reliably to one or more pre-registered HTTP endpoints.

It deliberately occupies the pure backend / distributed-systems lane. The interesting
problems are delivery guarantees, idempotency, retry semantics, ordering, and fair
resource sharing — not UI, not CRUD.

**Status:** v1 **and** v2 are shipped. The four v2 features — ordered delivery, fair
scheduling, per-endpoint rate limiting, and circuit-breaking retry — are built, tested,
and deployed. Everything runs on the Cloudflare free tier at **$0/month**.

---

## Start here

| If you want to… | Read |
| --- | --- |
| Understand the moving parts | [[Architecture]] |
| Know what guarantees Hookline makes | [[Delivery Semantics]] |
| Call the service | [[API Reference]] |
| Understand how delivery actually runs | [[Durable Objects]] |
| See the v2 depth features | [[v2 Features]] |
| Read the load-bearing algorithms | [[Algorithms]] |
| Review the security posture | [[Security]] |
| Look at the data layer | [[Data Model]] |
| See the observability UI | [[Dashboard]] |
| Run it yourself | [[Local Development]] |

## The one-paragraph version

`POST /v1/events` validates the request, writes the event to D1 as `pending`, pokes the
endpoint's **Durable Object**, and returns `202` without ever awaiting a delivery. The DO
is both the scheduler and the delivery worker: it wakes on a DO **alarm**, loads due
events from D1, HMAC-signs each one, `POST`s it to the target with a timeout, records the
attempt, and on failure re-arms its alarm on a decorrelated-jitter backoff curve. After
six failed attempts the event is marked `failed` and lands in `dead_letters` — never a
silent drop. A low-frequency reconciliation cron re-pokes DOs for any stuck `pending`
event as an at-least-once backstop.

## Tech stack

| Layer | Tool |
| --- | --- |
| API routing | [Hono](https://hono.dev) on Cloudflare Workers |
| Scheduling + delivery + coordination | Durable Objects (SQLite-backed, free tier) |
| Relational store | Cloudflare D1 (SQLite) |
| ORM | Drizzle |
| Payload signing | HMAC-SHA256 via Web Crypto |
| Dashboard | Next.js (OpenNext) on Cloudflare Workers |
| Package management | npm workspaces |

TypeScript end-to-end, Cloudflare-native, no Workers Paid plan required.

## Repository layout

```
packages/
  api/         Cloudflare Worker: Hono ingestion API, reconciliation cron, Durable Objects
  db/          Drizzle schema, inferred types, migrations (single source of truth for the data model)
  dashboard/   Next.js read-only observability UI (OpenNext on Workers)
```

> This wiki documents the codebase as it stands. The authoritative design narrative lives
> in `HOOKLINE.md`; per-package `CLAUDE.md` files hold the build-time conventions.
