# Dev Local Setup

Prerequisites: macOS or Linux, Docker, git, and **Node 26** (see `.nvmrc`; `engines` in the root `package.json` is `>=26 <27` and `engine-strict` is on). On the project's Mac the Homebrew Node is required because the nvm Node 14 binary is broken:

```sh
export PATH=/opt/homebrew/bin:$PATH
corepack enable   # pnpm is pinned in package.json (packageManager)
```

## First run

```sh
git clone https://github.com/raihan-uddin/tech-ecommerce.git && cd tech-ecommerce
bash tools/guardrails/install.sh        # git hooks, once per clone (worktrees inherit)
pnpm install --frozen-lockfile
cp .env.example .env                    # git-ignored; local-only dummy values
pnpm services:up                        # Postgres 17, Redis 7, Meilisearch (bound to 127.0.0.1)
pnpm --filter @technova/backend db:migrate
pnpm --filter @technova/backend user:bootstrap   # first admin from BOOTSTRAP_ADMIN_*
pnpm --filter @technova/backend seed             # store set-up for $CLIENT from clients/<id>/client.json
pnpm --filter @technova/backend dev     # http://localhost:9000, admin at /app
```

Run `user:bootstrap` before `seed`: the seed gives the Owner role to the first admin. Seeding creates what is missing and never overwrites staff edits. It prints a publishable key, which goes into `apps/storefront/.env.local` as `MEDUSA_PUBLISHABLE_KEY`.

Storefront:

```sh
cp apps/storefront/.env.example apps/storefront/.env.local
CLIENT=tmebd pnpm --filter @technova/storefront dev     # http://localhost:3000
```

Without a reachable Medusa the home page shows a "temporarily unavailable" note. Fresh worktrees also need `pnpm -C packages/tokens build` before storefront tests.

`CLIENT` selects the client folder (`tmebd`, `arvex`). Every change should build for **both**: `CLIENT=tmebd pnpm build` and `CLIENT=arvex pnpm build`.

## Loading a catalogue

`import:catalogue` (with `dry-run` first), `search:reindex`, `import:images` and `import:page-content` are documented in [apps/backend/README.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/apps/backend/README.md) and the runbooks [catalogue-first-import](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/runbooks/catalogue-first-import.md) and [search-reindex](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/runbooks/search-reindex.md). Stock is not imported; it comes from a go-live count.

## Running tests

| Command | What |
|---|---|
| `pnpm lint`, `pnpm typecheck`, `pnpm test` | Everything, through Turborepo (use `pnpm typecheck`, not bare `tsc`, for Next route types) |
| `pnpm --filter @technova/backend test` | Backend unit tests, no database |
| `pnpm --filter @technova/backend test:integration` | Backend integration tests; needs `pnpm services:up` |
| `CLIENT=<id> E2E_BASE_URL=http://localhost:3000 pnpm test:e2e` | Playwright (install Chromium once: `pnpm --filter @technova/e2e exec playwright install chromium`) |

**Integration test environment.** Set `CLIENT` (for example `tmebd`) and `DATABASE_URL` (the compose Postgres, for example the value in `.env.example`). `integration-tests/setup.js` derives `DB_HOST`, `DB_PORT`, `DB_USERNAME` and `DB_PASSWORD` from `DATABASE_URL`; Medusa's test utils then create and drop a throwaway database named `medusa-integration-*`, so your dev database is never touched. `REDIS_URL` is removed during tests (in-memory modules) and kept as `TEST_REDIS_URL` for the few Redis tests. To run a single spec from `apps/backend`:

```sh
DATABASE_URL=postgres://technova:technova@localhost:5432/medusa CLIENT=tmebd TEST_TYPE=integration npx jest --runInBand <spec>
```

The whole suite takes 20 to 24 minutes in CI and needs a 4 GB heap (already set in the script). More in [[Dev Testing and CI]].

## Local Payload CMS

Off by default. To try it, set `PAYLOAD_ENABLED=on`, `PAYLOAD_ADMIN=on`, `PAYLOAD_DATABASE_URL`, `PAYLOAD_SECRET` (32+ characters) and `PAYLOAD_OWNER_EMAIL`, run `pnpm payload migrate` in `apps/storefront`, then open `/cms`. Full steps and the migration rules are in [apps/storefront/README.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/apps/storefront/README.md).

## Resetting

`pnpm services:down` stops the services; `pnpm services:reset` (`tools/services/reset.sh`) resets them. Never reuse local dummy credentials anywhere else.

Next: [[Dev Workflow and Conventions]] and [[Dev Gotchas]].
