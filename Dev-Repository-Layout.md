# Dev Repository Layout

A pnpm workspace driven by Turborepo (`pnpm-workspace.yaml`: `apps/*`, `packages/*`, `e2e`, `infra/access-verify`). Packages are named `@technova/<name>`. Root `engines` requires Node 26; `.nvmrc` says 26.

```
apps/
  backend/      Medusa v2 (pinned exactly) + admin extensions in src/admin
  storefront/   Next.js 16 + Tailwind v4 + Payload CMS 3
packages/
  catalogue-import/  one-time ERP extract and media tooling
  clients/           client.json schema (zod) + loader loadClient()
  config/            shared tsconfig, ESLint, Prettier
  permissions/       default role matrix (default-matrix.json) + helpers
  tokens/            design tokens from Figma variables, themes, fonts, token lint
  ui/                shared React components + Storybook
patches/              pnpm patch of @medusajs/dashboard@2.23.1 (see Dev Gotchas)
clients/<id>/        client.json, theme.json, brand/, content/, import/, messages/
e2e/                 Playwright suite + mock Store API / Meilisearch (e2e/mock)
infra/               production Compose stack, Caddy, deploy/backup scripts, access-verify
docker/              local Postgres init
data/                import data (large outputs git-ignored)
docs/                specs, ADRs, runbooks, HANDOFF, WORKFLOW (source of truth)
tools/               guardrails, status script, local demo, services reset
.claude/agents/      the AI team's role definitions
.github/workflows/   ci, guardrails, lighthouse, release, daily-status, uptime
```

## Inside the apps

**apps/backend/src**: `api` (store and admin routes), `admin` (UI routes and widgets for the Medusa dashboard), `modules`, `workflows`, `subscribers`, `jobs`, `links`, `lib` (domain logic; `lib/rbac` and `lib/audit` are covered in [[Dev Admin Extensions RBAC and Audit]]), `scripts` (seed and import scripts). Tests: unit tests as `src/**/__tests__/*.unit.spec.ts`, integration tests in `integration-tests/`.

**apps/storefront**: `src/app` (routes, including `[locale]`, `api`, `(payload)`, `feeds`, sitemaps), `src/lib/data` (the Medusa data layer), `src/i18n` + `messages/{en,bn}.json` (next-intl, English at `/`, Bangla at `/bn`), `src/payload` (collections, access, migrations), `src/components`.

## Where to find things

| Question | Look at |
|---|---|
| Decisions, current state, gotchas | [docs/HANDOFF.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/HANDOFF.md) |
| How we work | [docs/WORKFLOW.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/WORKFLOW.md) and [CONTRIBUTING.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/CONTRIBUTING.md) |
| Stack | [docs/TECH-STACK.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/TECH-STACK.md) |
| Architecture, data model, API map | [docs/architecture/](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/architecture) |
| Operating a server | [docs/runbooks/](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/runbooks) and [infra/README.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/infra/README.md) |
| Per-package detail | the README in each app and package |
| Staff-facing behaviour | [docs/staff-guide/](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/staff-guide) |

Do not look for `apps/admin`: it is planned for after launch and not in the repo.

See also [[Dev Local Setup]] and [[Dev Clients and Themes]].
