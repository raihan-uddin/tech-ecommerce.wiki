# Dev Testing and CI

## Test layers

| Layer | Where | Run |
|---|---|---|
| Unit (backend) | `apps/backend/src/**/__tests__/*.unit.spec.ts`, no DB | `pnpm --filter @technova/backend test` |
| Unit (packages, storefront) | Vitest in `packages/*/test`, `apps/storefront/test` | `pnpm test` |
| Backend integration | `apps/backend/integration-tests/**` using `@medusajs/test-utils` against real Postgres, plus Redis and Meilisearch in CI | `pnpm --filter @technova/backend test:integration` (needs `CLIENT` and `DATABASE_URL`, see [[Dev Local Setup]]) |
| End to end | Playwright in `e2e/`, desktop (1440) and mobile (390) | `CLIENT=<id> E2E_BASE_URL=... pnpm test:e2e` |
| Accessibility | axe inside component tests and `e2e` `a11y.spec.ts` | part of the above |
| Performance | Lighthouse CI | see below |

**e2e uses a mock API.** The storefront under test talks to `e2e/mock/store-api.ts` (a fake Medusa Store API that can also impersonate Meilisearch), so no backend or database is needed. `CLIENT` must equal the client the storefront was built for: tests read expected text from `clients/<CLIENT>/` so nothing in `e2e/` names a client. Without `E2E_BASE_URL` the specs are skipped, and e2e is not part of `pnpm test`. Details: [e2e/README.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/e2e/README.md).

Write tests first from the acceptance criteria. Every new route needs happy path, permission-denied and validation tests (see [[Dev Admin Extensions RBAC and Audit]]).

## CI (GitHub Actions)

Workflows: `ci.yml`, `guardrails.yml`, `lighthouse.yml`, `release.yml` ([[Dev Release and Deploy]]), `daily-status.yml`, `uptime.yml`.

**CI by area.** A short `detect code changes` job inspects the PR's files and the heavy jobs run only when needed (a skipped required check counts as passed):

| Job | Runs when the PR touches |
|---|---|
| lint, typecheck, test, build for every client, Storybook, dependency audit, format check, generated client schema committed | any code (not docs-only) |
| backend integration tests | `apps/backend`, shared packages, `clients/`, lockfile, CI, or any unrecognised path |
| e2e per client (matrix over client folders), CMS smoke (Payload + Postgres) | storefront, `e2e/`, `packages/ui`, `packages/tokens`, shared packages, `clients/`, or any unrecognised path |

Docs-only PRs (`docs/**`, `*.md`) skip the heavy jobs. Pushes to `main` run everything the workflow has. Every workflow has `concurrency` with cancel-in-progress and a timeout, to stay within free Actions minutes. The backend integration suite takes about 20 to 24 minutes; the timeout is 40.

**Lighthouse** is deliberately not run on pull requests. It runs on `main` after a merge that touches the storefront, UI, tokens, client config or mock API, and by hand from the Actions tab (also on a branch). It measures five templates of one client on mobile against budgets in `.github/lighthouse/lighthouserc.json`: [docs/runbooks/lighthouse-ci.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/runbooks/lighthouse-ci.md).

## Guardrails

Local git hooks (`.githooks/`, installed by `tools/guardrails/install.sh`) and the `guardrails` workflow on every PR:

- no commit or push to `main`; Conventional Commit messages;
- no design exports (`.fig`, PDFs, images, zips), no files over 5 MB, no `.env` files or obvious secrets;
- gitleaks secret scan;
- branch name must be `type/<issue#>-<slug>`; the PR body should say `Closes #n`;
- **no test-only `E2E_*` switches** in production code, `next.config`, `turbo.json` or `infra/` (`tools/guardrails/check-test-switches.sh`): e2e data stays in `e2e/`.

Branch protection requires guardrails, lint/typecheck/test/build, backend integration and both e2e checks.

## Token lint

`@technova/tokens/eslint` (`tokens.configs.recommended`, used by the storefront and `packages/ui`) blocks hard-coded colours (hex, `rgb()`, `hsl()`, `oklch()`) and arbitrary Tailwind values such as `w-[13px]`. Use a token utility (`bg-brand-primary`) or `var(--tn-...)`. Comments are ignored. A rare legitimate exception can carry the marker `tn-allow-hardcoded` on the same line. One known quirk is in [[Dev Gotchas]].

## Other checks worth knowing

`apps/storefront/test/messages.test.ts` fails on missing, extra or empty translation keys, Bangla digits and non-NFC text in `bn.json`. `packages/clients/test/no-client-names.test.ts` enforces the client-neutral rule ([[Dev Clients and Themes]]).
