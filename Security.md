# Security

Security is treated as non-negotiable in this codebase. This page collects the controls.

---

## Two-credential model

| Credential | Scope | Storage |
| --- | --- | --- |
| `ADMIN_API_KEY` | endpoint + tenant CRUD | single Worker secret |
| `ingest_key` (`ingk_…`) | publish to **one** endpoint | per-endpoint, encrypted in D1 |
| `signing_secret` (`whsec_…`) | proves origin to the **receiver** | per-endpoint, encrypted in D1 |

The endpoint **id is not a credential** — it appears in admin listings and the dashboard.
Without a separate `ingest_key`, anyone who learned an id could make Hookline sign and
deliver arbitrary payloads under that endpoint's secret. So ingestion requires
`Authorization: Bearer <ingest_key>`, compared in **constant time** (`timing-safe-equal.ts`).
The admin gate (`auth.ts`) is likewise a constant-time compare.

---

## Payload signing (outbound authenticity)

HMAC-SHA256 over `` `${timestamp}.${rawBody}` ``, returned as `v1=<hex>` in
`X-Hookline-Signature` with `X-Hookline-Timestamp`. See [[Delivery Semantics]] for the
construction. Receiver verification:

1. Reject if `X-Hookline-Timestamp` is outside your tolerance window (replay protection).
2. Recompute `HMAC(secret, "<timestamp>.<raw request body>")` and constant-time compare
   against the header.
3. Trust the `id` **inside** the verified body — never the `X-Hookline-Event-Id` header — and
   dedupe on it (at-least-once means duplicates are possible).

There is **no global signing secret**. Each endpoint's secret is generated at creation
(`whsec_` + 256 bits of entropy) and used by the DO to recompute the MAC at delivery time.

---

## Credential encryption at rest

`packages/api/src/crypto-secret.ts`. HMAC is symmetric, so the signing secret can't be
hashed — but it is **envelope-encrypted** with a master key (`SECRET_ENCRYPTION_KEY`, a
Worker secret) before storage:

```
enc:v1:<base64(iv)>:<base64(ciphertext+tag)>      AES-256-GCM, 96-bit IV
```

D1 is already encrypted at rest by Cloudflare; this is **defense in depth** against a
logical read (a backup, support access, a query-level leak). Values without the `enc:`
prefix are treated as legacy plaintext and pass through (then get encrypted on next write),
so the scheme rolled out without a flag day. A tampered ciphertext fails GCM's auth check
and throws — by design.

Both credentials are **returned exactly once** on creation and never selected by
list/read — not even loaded into memory. Rotation (`/rotate-secret`, `/rotate-ingest-key`)
is the remediation path for a leak.

---

## SSRF guard on endpoint URLs

`packages/api/src/ssrf.ts`. A registered URL becomes a `fetch` target, so registration
(admin-gated) validates it:

- **https only** — a cleartext target would expose the signed payload to on-path observers.
- **No embedded credentials** (`https://user:pass@host/`) — they'd be persisted and surfaced
  in the dashboard.
- **Blocks internal/loopback/metadata addresses** across IPv4, IPv6, and the obfuscated
  IPv4 encodings (decimal-packed `2130706433`, hex `0x7f000001`, octal `0177.0.0.1`, short
  forms `127.1`) that bypass a naive dotted-quad check. Covers `127/8`, `10/8`, `172.16/12`,
  `192.168/16`, `169.254/16` (incl. cloud metadata `169.254.169.254`), `100.64/10` CGNAT,
  `0/8`, and the IPv6 loopback/link-local/unique-local ranges plus v4-mapped forms.

**Known residual risk (documented, not silently ignored):** DNS rebinding — a public name
that resolves to a private address at fetch time. A true fix is resolve-and-pin at delivery,
which the Workers runtime doesn't allow (`fetch` exposes neither the resolved IP nor a way
to pin the connection), so a TOCTOU window is unavoidable. Admin-gated registration bounds
the exposure.

---

## Bounded reads everywhere untrusted bytes flow in

- **Ingestion body:** hard 128 KB cap enforced *during* the read (not via a trusted
  `Content-Length`), → `413`.
- **Receiver response:** hard 1 KB cap, read with a cancelled stream — never
  `await res.text()` then `.slice()`, so a hostile endpoint streaming gigabytes can't OOM
  the Worker before the slice.

---

## Ingestion rate limiting

A per-endpoint token bucket (`IngestLimiterDO`, 100 rps / burst 200) gates `POST /v1/events`
*after* auth, so only an authorized publisher's own volume is capped and a flood never
reaches D1 or delivery. Over-limit returns `429` with `Retry-After`.

---

## Logging discipline

Full event payloads and receiver response bodies are **never logged**. Unhandled errors log
only a bounded `name: message` — never the whole error object, whose `stack` or `cause` could
carry request data. The only persisted copy of a receiver response is the 1 KB
`response_snippet`, capped for exactly this reason.

---

## Dashboard surface

The dashboard is **read-only** and never selects or displays `signing_secret` / `ingest_key`.
It is gated by HTTP Basic Auth (`DASHBOARD_BASIC_AUTH`); an optional `DASHBOARD_PUBLIC=true`
opt-out (for the seeded portfolio demo) additionally redacts `response_snippet`. See
[[Dashboard]].
