# Dev Admin Extensions, RBAC and Audit

At launch, staff use **Medusa's own admin**, extended by our code. Anything Medusa lacks is added as admin extensions (UI routes and widgets) on top of **API-first** backend routes, so the later custom admin can reuse them (ADR 0005). Medusa's paid Enterprise RBAC and audit modules are not used; we built our own (`staff_rbac`, `audit_log`; the module keys `rbac` and `audit` are reserved, and core `/rbac/*` routes answer 404).

## Extensions

- UI: `apps/backend/src/admin/routes/*` (attributes, brands, builder rules, campaign pages, demand, home banners, media, order queue, redirects, reviews, SEO, settings, stock count ...) and `src/admin/widgets/*` (product, category, order and login widgets). The admin has its own `tsconfig` and is type-checked by `pnpm typecheck`.
- API: `apps/backend/src/api/admin/*`. Every admin feature is an API first.
- Admin build needs some packages hoisted; the patterns are in the root `.npmrc`.

## RBAC: deny by default

Roles and permission keys come from [packages/permissions/default-matrix.json](https://github.com/raihan-uddin/tech-ecommerce/blob/main/packages/permissions/default-matrix.json) (ten default roles, one role per user). `pnpm seed` creates or updates default roles and gives the first admin the Owner role.

Enforcement is in [apps/backend/src/lib/rbac/guard.ts](https://github.com/raihan-uddin/tech-ecommerce/blob/main/apps/backend/src/lib/rbac/guard.ts), run on every `/admin/*` request after Medusa's login check, using the table in [route-table.ts](https://github.com/raihan-uddin/tech-ecommerce/blob/main/apps/backend/src/lib/rbac/route-table.ts):

- A rule maps `METHOD path` to a need: `all`/`any`/`anyOf` permission keys, `signedIn`, `owner`, `blocked`, or a `check` function that decides from the request body (for example, changing a price on an order line needs `prices.edit`).
- **A route with no rule is Owner only.** The first matching rule wins, so specific paths go before catch-alls. Paths match case-insensitively; encoded `/` or `.`, backslashes, `;` and `//` are refused with 400.
- Response filtering: cost and margin fields are stripped for roles without `cost.view`; customer, order and draft-order lists are capped (50 per page, nothing past row 200) without `customers.export`.
- Safety rules: the last active Owner cannot be demoted or disabled; staff writes must come from the admin app itself (a same-site/CORS and JSON-only guard, `admin-write-guard.ts`).

**Adding an admin route:**

1. Add an exact rule to `ROUTE_TABLE`. The unit test `route-table.unit.spec.ts` fails for any route file under `src/api/admin` that has none, and it snapshots the requirement of every core Medusa route (review the diff after a Medusa upgrade before running `jest -u`).
2. Add 403 tests. `integration-tests/http/rbac.spec.ts` probes the matrix and fails if a permission key is neither probed nor listed in `keys-without-route.ts`. For a new write route, test that a role without the key gets 403 and that the intended role succeeds. The project reviewer rejects PRs that miss this.
3. Never trust the UI to hide things: permission checks live on the server. The admin menu is only a convenience.

## Audit log

Module `audit_log`, library in [apps/backend/src/lib/audit/](https://github.com/raihan-uddin/tech-ecommerce/blob/main/apps/backend/src/lib/audit). Read with `GET /admin/audit` (`audit.view`).

- **Our own writes** (roles, account on/off, settings, cost, stock count ...): the workflow ends with `recordAuditStep`. If the entry cannot be written the workflow fails and the change is compensated (**fail-closed**). Any new workflow that changes prices, stock, cost, settings or roles must end with this step.
- **Core Medusa writes** (prices, stock levels, order and payment status, tax rates ...): middleware `auditCoreWrites` logs successful non-GET `/admin/*` requests with before and after snapshots. This path is fail-open (retries, then a minimal entry and an `[audit] ALERT` log line).
- **Self-audited routes:** our own routes that already audit inside their workflow are listed in `SELF_AUDITED` in `core-writes.ts`, so the middleware skips them. If you add a route that audits itself, add it to that list or you will log twice.
- Secrets are masked before storage (keys containing words such as key, secret, token, pass, auth, otp, pin). Large `before`/`after` values are truncated and flagged.
- **Append-only:** no update or delete route, and database triggers reject `UPDATE`, `DELETE` and `TRUNCATE` on `audit_entry`. Integration tests opt in to TRUNCATE through a session setting, which is why `setup.js` sets `PGOPTIONS`.
- Nightly exports of new entries go to encrypted backups ([infra/README.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/infra/README.md)).

## Staff invites and Access sync

- **Invite email:** `subscribers/staff-invite-email.ts` sends staff invitations straight through Brevo (core emits the invite events but sends nothing). The invite token is never stored or logged.
- **Cloudflare Access staff sync:** `lib/staff/cf-access.ts` keeps the Access policy in step with active staff. It only removes emails it added itself and never empties the group. It runs from a nightly job, on staff events, and when the connector is saved. The API token is stored encrypted in the integrations connector, and the owner restricts it by IP.

## Access in front of the admin

In production the admin host (including Payload's `/cms`) sits behind **Cloudflare Access**, and Caddy additionally verifies the Access token at the origin (`infra/access-verify`) so a bypassed tunnel does not expose the admin. See [docs/runbooks/cloudflare-access.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/runbooks/cloudflare-access.md). Staff login is also rate-limited (5 failed attempts per email in 15 minutes).

Further reading: [apps/backend/README.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/apps/backend/README.md) (sections "Staff roles and permissions" and "Audit log"), [docs/admin-panel-spec.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/admin-panel-spec.md), [docs/security/admin-review-2026-12-12.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/security/admin-review-2026-12-12.md), and [[Dev Gotchas]].
