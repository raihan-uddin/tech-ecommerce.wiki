# Dev Gotchas

Things that have already cost someone time. Each one was checked against the code or docs; the source is given. The running list is in [docs/HANDOFF.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/HANDOFF.md) (section 4 and the "Gotchas" sections).

## Medusa and the backend

- **`updateShopSettings` deep-merges JSON objects.** A key you removed (even nested) stays; arrays and scalars are replaced. Any code that writes a `shop_setting` value must use `replaceSettingValue` ([apps/backend/src/lib/shop-setting-value.ts](https://github.com/raihan-uddin/tech-ecommerce/blob/main/apps/backend/src/lib/shop-setting-value.ts)), which replaces the whole value in one `UPDATE`. It is not triggered by sending the same keys again, only by removing one. Fixed in #1400.
- **Route middleware runs after core body validation** (Medusa 2.23). To change a request, set `req.validatedBody` as well as `req.body`.
- **Use inventory module events** (`inventory.inventory-level.*`, `inventory.reservation-item.*`); they fire on every path (admin, checkout, stock-count import). Workflow names do not. Our own modules emit no product events, so their workflows end with `syncSearchStep`.
- **Module link tables are not part of module migrations.** `db:rollback <module>` leaves them; remove a link by deleting its file in `src/links/` and running `db:sync-links`. Details in the backend README.
- **Meilisearch nested filters:** `filterableAttributes: ["attrs"]` makes every `attrs.<key>` filterable; the pattern `"attrs.*"` does not match nested keys.
- **Product `metadata` is public** (Store API). Only allow-listed storefront keys belong there. Customer-facing order routes strip all staff metadata except an allow-list (`src/lib/order-privacy.ts`); add a key there only if customers may see it.
- **Admin shell reads** (`/admin/modules`, layout configuration GETs and a few more) are open to every signed-in staff member. Denying them made the dashboard retry in a loop (#739).
- **Packages run through Node's type stripping.** `@technova/clients` is TypeScript run by Node 26 directly, and `packages/permissions` JSON is read at runtime, so the production image must contain `packages/clients`, `packages/permissions` and `clients/`.
- **Patched Medusa dashboard (`patches/`).** The root `package.json` has a pnpm `patchedDependencies` entry for `@medusajs/dashboard@2.23.1`. It fixes upstream medusajs/medusa#17285: the logout redirect is dropped when the menu unmounts. The backend Dockerfile copies `patches/` into the runtime manifests, because pnpm refuses to install without the patch file. Remove the patch (and the entry) when Medusa ships the fix, and re-check it on every Medusa upgrade.
- **Admin build hoisting:** the Medusa admin build needs the patterns in the root `.npmrc` (`public-hoist-pattern`). Do not remove them.
- **Integration tests need a roomy heap (4 GB, set in the script).** They create `medusa-integration-*` databases, and the audit log refuses TRUNCATE unless the test session opts in (`PGOPTIONS` in `integration-tests/setup.js`).

## Storefront and caching

- **A page that reads `searchParams`, makes a `no-store` fetch, or has a dynamic segment without `generateStaticParams` is rendered per request and sent `no-store`.** Use the cached redirect helper, not the uncached one, on catalogue pages (#1274). Listings are per request on purpose.
- **`next start` also reads `next.config.ts`, so `CLIENT` must be set at runtime**, not only at build.
- **Payload migrations** are committed files run by Node's type stripping: change the generated imports to `import { type MigrateDownArgs, type MigrateUpArgs, sql }` and add `.ts` in `migrations/index.ts` (apps/storefront README). Never use schema "push" in dev.
- **Cloudflare Access is in front of the admin host** (including `/cms`), and the origin verifies the Access token as well. If staff "cannot open the admin", start with [cloudflare-access](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/runbooks/cloudflare-access.md). The shop host answers 404 for `/cms*`.

## Bangla

- **Digits are Latin on `/bn`** (owner decision): `৳12,500`, never Bangla digits. `formatPrice` does this; `messages.test.ts` fails on Bangla digits in `bn.json`. Text must be UTF-8 NFC (never pasted from Bijoy or SutonnyMJ). Placeholders such as `{store}` stay exactly as in `en.json`. Hind Siliguri is used for Bangla and the Taka sign. [docs/l10n/glossary.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/l10n/glossary.md).
- **Product names, specs and descriptions stay English** at launch; `/bn` product pages without a Bangla description show English and are `noindex`.

## Tooling

- **Token lint false positive on issue numbers.** The hex-colour rule (`packages/tokens/src/lint/check.ts`) counts `#1234` in code as a 4-digit hex colour because it contains a digit. Comments are masked, but a string literal such as `"fixes #1234"` is flagged. Put the number in a comment, reword it, or add the marker `tn-allow-hardcoded` on that line. Three-digit references like `#367` can hit the same rule.
- **Do not put `E2E_*` variables in production code or config.** The guardrail fails the PR ([[Dev Testing and CI]]).
- **Use `pnpm typecheck`, not bare `tsc`**, in the storefront (Next generates route types). A fresh worktree needs `pnpm -C packages/tokens build` first.
- **Homebrew Node only.** `export PATH=/opt/homebrew/bin:$PATH`; the nvm Node 14 binary on the dev Mac fails with "Bad CPU type".
- **Dhaka midnight:** the "prices updated" pill e2e checks had to be made safe across Dhaka midnight (#1391); avoid tests that depend on the current day boundary.
- **Server env files:** values must not contain spaces, quotes, backslashes or `$`, and an empty value must not be followed by a comment (Compose would take the comment as the value). `deploy.sh` itself runs from the server's repo checkout, so pull before deploying ([[Dev Release and Deploy]]).

## Figma (design work)

Move frames between pages with `appendChild`. Never clone across pages: it drops tint opacity and breaks prototype links. Load fonts through `getRangeAllFontNames`. Master design is node 283:1159 in the project's Figma file.

## Hard rules, repeated

Never bypass a website's bot protection. Never use a client's current dummy website as a data source. Never commit to `main`. Never put secrets, hostnames or identifiers in the public repo or wiki.
