# Dev Release and Deploy

The full procedure is [docs/RELEASE.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/RELEASE.md); commands are in [docs/runbooks/deploy.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/runbooks/deploy.md). This page is the map. **Server addresses, hostnames and credentials are deliberately not in the public repo or this wiki.**

## Principle

One version tag builds the images for **every** client, and each client's installation is deployed from that same tag, one at a time. There is no automatic roll-out across clients.

## Version numbers

Tags are `vMAJOR.MINOR.PATCH`, cut from `main` only, counted from the last tag. Look at everything merged since then; the highest row wins:

| Raise | When |
|---|---|
| **MAJOR** | Only by the owner's decision (declaring the platform stable, or a breaking change to installation data, config or URLs) |
| **MINOR** | Any new user-visible feature, new admin page, API route or integration, a change to what is collected about visitors or the privacy text, or **any database migration** |
| **PATCH** | Only fixes, copy or style, performance, tests, docs, dependency updates: no new feature and no migration |

PR title types help: `feat` means MINOR; `fix`, `perf`, `docs`, `test`, `chore` mean PATCH. The rule applies from v0.3.0. **Never move or reuse a tag**; a bad release is fixed with a new tag.

## Flow

1. **Before tagging:** `main` is green (branch protection already required it). Collect migrations and new or renamed environment variables from the merged PRs; env changes go into the installation's env file *before* the deploy. For production the owner approves the version.
2. **Tag:** `git tag vX.Y.Z && git push origin vX.Y.Z` on up-to-date `main`.
3. **Images:** `.github/workflows/release.yml` builds a backend image and one storefront image **per client folder** (theme and `NEXT_PUBLIC_*` are baked at build), pushes them to GHCR, then creates the GitHub Release with generated notes. Platforms come from the repo variable `IMAGE_PLATFORMS`. A failed build can be re-run from the Actions tab with the existing tag. Add a line for each migration and env var to the release notes.
4. **Deploy:** on the server, as the deploy user, `infra/scripts/deploy.sh <env-dir> vX.Y.Z`. The script takes the `infra/` folder from the tag, validates Compose, pulls images, starts data services, takes a **pre-deploy backup**, **runs migrations**, starts everything and waits for health, then runs a **smoke test** (API health, admin and CMS refused without Cloudflare Access, private files not public, `/ready`). The last log line must read that the version is live. Deploying the same version twice is safe.
5. **After:** open the shop and admin once; reindex search if products, attributes or search settings changed ([search-reindex](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/runbooks/search-reindex.md)); run `infra/scripts/speed-check.sh <shop url>`; refresh caches if imports changed content ([cache-purge](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/runbooks/cache-purge.md)).

## Rollback

- If the script fails (unhealthy containers or smoke test) it restarts the previous release by itself and exits non-zero. Read the end of the deploy log.
- If it passed but is wrong, **deploy the previous tag**; the script keeps the previous release number in the installation folder (`previous-release`).
- Migrations may already have run. If the shop works on the older code, fix forward. If data was damaged, restore the pre-deploy dump (this loses later orders, so the owner decides): [rollback](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/runbooks/rollback.md) and [restore](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/runbooks/restore.md).

## Infrastructure in one paragraph

Per client: a Docker Compose stack (`infra/compose.prod.yaml`) with Postgres, Redis, Meilisearch, medusa-server, medusa-worker, storefront, Caddy and cloudflared, no published ports, plus an optional CMS container from the storefront image. Encrypted nightly `pg_dump` backups go to R2. Read [infra/README.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/infra/README.md) and [docs/architecture/environments.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/architecture/environments.md). Every variable is listed with dummy values in `infra/production.env.example`.

## Runbooks

The index is [docs/runbooks/README.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/runbooks/README.md): incident, monitoring, deploy, rollback, maintenance, restore, catalogue import and re-import, search reindex, cache purge, rotating secrets, order emails, courier API, go-live, Cloudflare Access, security scan, personal data requests, Google sign-in, product feeds, GA4 AI channel, weekly SEO. Production changes and anything destructive need the owner's approval; never paste a secret into an issue, chat or commit.

See also [[Dev Testing and CI]] and [[Dev Workflow and Conventions]].
