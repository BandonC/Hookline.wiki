# API Reference

Base path: `/v1`. All responses are JSON. Two distinct credentials gate the API:

| Credential | Header | Protects |
| --- | --- | --- |
| **Admin API key** | `Authorization: Bearer <ADMIN_API_KEY>` | endpoint + tenant CRUD |
| **Endpoint ingest key** | `Authorization: Bearer <ingest_key>` | `POST /v1/events` for that endpoint |

The admin key is a single Worker secret. Each endpoint's `ingest_key` is minted at creation
and scoped to that one endpoint — a leaked ingest key cannot manage endpoints or publish to
others. See [[Security]].

---

## Events

### `POST /v1/events` — ingest an event

**Auth:** `Bearer <ingest_key>` for the target endpoint.

```json
{
  "endpoint_id": "ep_abc123",
  "payload": { "anything": "json object" },
  "ordering_key": "customer-42"
}
```

- `endpoint_id` — required.
- `payload` — required, must be a JSON object.
- `ordering_key` — optional; a non-empty string when present. **Required** for endpoints
  with `ordered: true` (else `400`). Accepted as a no-op on non-ordered endpoints.

**Flow:** validate → constant-time check the ingest key → ingestion rate-limit check →
write `pending` (`next_attempt_at = now`) → poke the owning DO → `202`. Never awaits delivery.

**`202 Accepted`:**
```json
{
  "id": "evt_xyz789",
  "endpoint_id": "ep_abc123",
  "status": "pending",
  "ordering_key": "customer-42",
  "next_attempt_at": "2026-06-07T12:00:00.000Z",
  "created_at": "2026-06-07T12:00:00.000Z"
}
```

**Other statuses:** `400` invalid body / missing fields, `401` missing or wrong ingest key,
`404` unknown endpoint, `413` body over 128 KB, `429` ingestion rate limited (with
`Retry-After`).

---

## Endpoints

All endpoint routes require `Bearer <ADMIN_API_KEY>`.

### `POST /v1/endpoints` — create

```json
{ "url": "https://receiver.example.com/hooks", "description": "optional", "tenant_id": "ten_abc" }
```

- `url` — required, **https only**, SSRF-validated (internal/loopback/metadata rejected,
  embedded credentials rejected). See [[Security]].
- `tenant_id` — required; must reference a known tenant.

**`201`** returns the endpoint plus its two credentials **exactly once** — they are never
retrievable afterward:
```json
{ "id": "ep_...", "url": "...", "tenant_id": "ten_...", "ordered": false,
  "signing_secret": "whsec_...", "ingest_key": "ingk_..." }
```

### `GET /v1/endpoints` — list · `GET /v1/endpoints/:id` — read one

Returns public columns. **`signing_secret` and `ingest_key` are never selected** — not even
loaded into memory on a read.

### `PATCH /v1/endpoints/:id` — update config

Merge semantics with explicit-null-to-clear. Patchable fields:

- `ordered` (boolean) — flipping `false → true` is refused with `409` if the endpoint has
  pending events without an `ordering_key`.
- `rate_limit_rps` + `rate_limit_burst` — all-or-nothing per call (both ints, or both null
  to clear). `rps ∈ [1,100]`, `burst ∈ [1,1000]`.
- `circuit_breaker_enabled` + `breaker_open_sec` + `breaker_threshold_pct` — independent
  nullables; toggling `circuit_breaker_enabled` resets breaker runtime state to `closed`.

`url`, `description`, and the credentials are **not** patchable.

### `DELETE /v1/endpoints/:id`

`204` on success. `409` if any events reference it (deleting would strand pending events and
destroy delivery history — there is no event-deletion path in v1).

### `POST /v1/endpoints/:id/rotate-secret` — rotate the signing secret

Hard rotate: the old secret stops working immediately. Returns the new `signing_secret`
once. This is the remediation path for a leaked signing secret. Update the receiver's
configured secret promptly — in-flight deliveries fail signature verification until you do.

### `POST /v1/endpoints/:id/rotate-ingest-key` — rotate the ingest key

Same hard-rotate semantics. Returns the new `ingest_key` once.

---

## Tenants

All tenant routes require `Bearer <ADMIN_API_KEY>`.

### `POST /v1/tenants` — create

```json
{ "name": "acme", "weight": 5, "max_in_flight": 10 }
```

- `name` — required, ≤ 128 chars.
- `weight` — optional int `[1,100]`, default `1` (DRR credit accrual rate).
- `max_in_flight` — optional int `[1, GLOBAL_MAX_IN_FLIGHT]` or null (code default).

### `GET /v1/tenants` · `GET /v1/tenants/:id` · `DELETE /v1/tenants/:id`

`DELETE` returns `409` if any endpoint references the tenant, or if it is the protected
default tenant (`ten_default`). There is no cascading reassignment in v1 — move endpoints
to another tenant first.

---

## Error shape

All errors return `{ "error": "<message>" }` with the appropriate status. Unhandled errors
return `500 { "error": "internal error" }` and log only a bounded description — never the
payload, stack, or error `cause`.
