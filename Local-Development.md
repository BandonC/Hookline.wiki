# Local Development

npm workspaces monorepo. Node ≥ 18. The committed stack (Hono, Drizzle, `nanoid`,
Cloudflare) is fixed — adding a dependency needs explicit approval.

## Layout

```
packages/api         Worker: Hono API + reconciliation cron + Durable Objects
packages/db          Drizzle schema, types, migrations
packages/dashboard   Next.js read-only UI (OpenNext)
```

## First-time setup

```bash
npm install

# Create the D1 database (paste the printed database_id into packages/api/wrangler.toml)
npx wrangler d1 create hookline-db

# Apply migrations locally
npm run db:migrate:local
```

### Local secrets

Copy the example files (both are gitignored) and fill them in:

```bash
cp packages/api/.dev.vars.example       packages/api/.dev.vars
cp packages/dashboard/.dev.vars.example packages/dashboard/.dev.vars
```

| Var | Package | Purpose |
| --- | --- | --- |
| `ADMIN_API_KEY` | api | bearer token for endpoint/tenant CRUD (`openssl rand -hex 32`) |
| `SECRET_ENCRYPTION_KEY` | api | base64 of 32 bytes, master key for credential encryption (`openssl rand -base64 32`) — treat as long-lived |
| `DASHBOARD_BASIC_AUTH` | dashboard | `user:password` gating the UI |
| `DASHBOARD_PUBLIC` | dashboard | optional `true` to disable the gate for a public demo |

There is intentionally **no** global signing secret — each endpoint's HMAC secret is
generated at runtime and stored (encrypted) in D1.

## Running

```bash
npm run dev:api          # wrangler dev — Worker on localhost
npm run dev:dashboard    # next dev via @opennextjs/cloudflare
```

## Common scripts

| Command | What |
| --- | --- |
| `npm run db:generate` | regenerate Drizzle migrations from `schema.ts` |
| `npm run db:migrate:local` | apply migrations to the local D1 |
| `npm run db:migrate:remote` | apply migrations to the remote D1 |
| `npm test -w @hookline/api` | run the Vitest suite (Workers pool) |
| `npm run typecheck -w @hookline/api` | `tsc --noEmit` |
| `npm run deploy:api` | `wrangler deploy` |

## Testing notes

Tests use `@cloudflare/vitest-pool-workers` and run against the real Workers runtime.
Philosophy: verify observable behavior; mock only the boundaries (network, D1, time,
randomness); seed randomness and use fixed dates so nothing is flaky. The highest-value
targets are the four invariants — backoff bounds, signature stability, exactly-one-attempt
batching, and dead-lettering at max attempts. The suite includes unit tests
(`*.test.ts`) and Workers integration tests (`*.integration.test.ts`) covering ordered
delivery, rate limiting, the tenant gate, the breaker, and reconciliation.

## Deploying

1. `npm run db:migrate:remote` to apply migrations to the production D1.
2. Set production secrets: `wrangler secret put ADMIN_API_KEY`,
   `wrangler secret put SECRET_ENCRYPTION_KEY` (and `DASHBOARD_BASIC_AUTH` on the dashboard
   Worker).
3. `npm run deploy:api`. The reconciliation cron (`*/5 * * * *`) and all three DO classes are
   configured in `packages/api/wrangler.toml`.

Everything sits within Cloudflare free tiers — **no Workers Paid plan required**.
