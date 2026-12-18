# Dev Theme Drafts Versions and Preview

How Theme & layout is built since v0.18.0 (drafts, versions, rollback) and v0.19.0 (preview, logos). Staff view: [[Admin Theme and Layout]]. Source of truth: `docs/architecture/modules-and-apis.md` section 1.9 and `docs/runbooks/theme-preview.md` in the repository. No client-specific code: both shops use it.

## Data (no migration)

Everything lives in `shop_setting` rows, so there is no database migration:

| Key | Content |
|---|---|
| `theme` | The live value: `{palette, hero, flags, logos?}`. Read by the storefront as `storefront.theme` |
| `theme_draft` | `{value, updated_by, updated_by_email, updated_at}` |
| `theme_versions` | `{next, items}`, newest first, last **20** kept. Item: `{version, value, note, by, by_email, at, rollback_of}` |

`theme_draft` and `theme_versions` are not setting keys, so `/admin/settings/:key` refuses them. `logos` is `{light?, dark?, footer?}`, each `{url, width, height}` (https, sides 1 to 4096), schema in `packages/clients`.

## Admin routes and permissions

| Route | Needs |
|---|---|
| `GET /admin/theme/draft`, `GET /admin/theme/versions`, `GET /admin/theme/options` | `theme.view` |
| `POST /admin/theme/draft`, `DELETE /admin/theme/draft` | `theme.edit` |
| `POST /admin/theme/publish {note, value?}` | `theme.edit` + `theme.publish` (note 1 to 140 characters; publishes `value` or the saved draft) |
| `POST /admin/theme/rollback/:version` | `theme.edit` + `theme.publish` |
| `POST /admin/theme/preview` | `theme.view` or `theme.edit` (400 without a saved draft, 503 without config) |
| `POST /admin/theme/logo {filename, content}` | `theme.edit` (its own route because Developer has no `media.edit`) |
| `POST /admin/settings/theme` (old direct save) | `theme.edit` + `theme.publish`; runs the same workflow, kept as a version with an empty note |

All are exact rules in the RBAC route table and in `SELF_AUDITED` (see [[Dev Admin Extensions RBAC and Audit]]), with 403 integration tests for custom roles.

## Publish workflow and the advisory lock

Publish, rollback and the direct save run one workflow (`publish-theme`) under a **Postgres advisory lock** (`runThemePublish`), so two publishers cannot overlap across processes and lose a version entry.

- The whole `theme` value is replaced (`replaceSettingValue`), so removed keys really go.
- On the **first** publish, the look live until then is added as v1 "Live before versions".
- Fail-closed with compensation: if the audit entry fails, the change is undone, and the undo removes only its own version entries.
- The draft is cleared only if it is still the one published (the screen sends `draft_updated_at`). A newer draft is kept (`draft_cleared: false`).
- Rollback re-validates the old value (palette still exists, logo files still valid) and refuses with 400 if not. It publishes as a new version with note "Rollback to vN" and keeps the draft.
- Publish revalidates the storefront cache tag `settings`.

## Logos

`POST /admin/theme/logo` checks the bytes: PNG, WebP or JPEG (no SVG, no AVIF), at most 2 MB, at most 4096 px a side, size read from the file header. The file goes to the media library (tag `logo`) and is audited as `media.upload` with `purpose: "theme.logo"`. Draft save, publish, rollback and the direct save re-check each logo URL (on the media host, answers as an image, 2 MB or less), so a deleted file cannot be published.

Storefront: header and phone header use `light`/`dark`, footer uses `footer` else `dark`, fitted to 200 x 48, only from the client's own domains (the CSP allows no others). **Open Graph image:** `[locale]/opengraph-image` draws the published dark logo on the published palette's `brand-primary-dark`. WebP is converted to PNG with sharp (pixel limit), cached under the `settings` tag, rebuilt at least every 10 minutes. Not done yet: square mark (favicon, app icons, manifest) and the checkout header logo.

## Preview: the two-token design

Goal: show the draft to one staff browser, with no way to leak admin access.

1. `POST /admin/theme/preview` is audited first (`settings.theme.preview`, never the token), then returns `{url, expires_at}`: `<STOREFRONT_URL>/api/theme-preview?token=...` with a **link token valid 60 seconds**.
2. The storefront route `/api/theme-preview` exchanges it at once, server to server, with `POST /store/theme/preview/session` for a **session token valid 30 minutes**. The session token only ever lives in the cookie.
3. It turns on Next.js **draft mode**, sets the `tn_theme_preview` cookie (HttpOnly, SameSite=Lax, Secure outside dev) and answers 303 with `Referrer-Policy: no-referrer`. The redirect target `?to=` must be a same-site path (no `//`, `/\`, `/api`, control characters).
4. On each render in draft mode the layout calls `GET /store/theme/preview` (session token in the `x-theme-preview-token` header, never in a URL) and shows the draft plus the preview bar. **Exit preview** goes to `/api/theme-preview/exit`, which clears both cookies.

Tokens are `base64url(payload).base64url(HMAC-SHA256)`, payload `{v, u (staff user id), exp, n (nonce)}`. Two separate keys derive from `COOKIE_SECRET` (`...:link:v1` and `...:session:v1`), so a link never works as a session or the other way round. Comparison is constant-time, malformed input returns null, max length 512. Without `COOKIE_SECRET` (outside `NODE_ENV=test`) or `STOREFRONT_URL`, preview answers 503.

Every use re-checks that the staff member exists, is enabled and still has `theme.view` or `theme.edit`, otherwise 401. A leaked link shows only the draft look (colours, hero, flags, logos): no admin access, no customer or order data. It is dead after 60 seconds.

`/store/theme/preview` and `/session` are **storefront-only**: Caddy closes them on the API host (also with a trailing slash) and allow-lists `/api/theme-preview` and `/api/theme-preview/exit` on the shop host.

## Cache rules

- Draft mode makes Next.js skip the ISR and data cache for reads and writes. Pages are per-request for that browser only. The static build never sees draft mode, so pages stay static.
- The proxy sets `Cache-Control: private, no-store` and `X-Robots-Tag: noindex, nofollow` on every response to a browser that has either cookie, and ends draft mode left over without its token cookie.
- The backend preview endpoints also send `private, no-store` and `noindex`.
- **Cloudflare:** the "Shop pages" cache rule must skip requests with the `tn_theme_preview` cookie (`and not http.cookie contains "tn_theme_preview"`). Without it, a previewing admin may be served a page Cloudflare already holds (live look). Customers are not affected either way.
- Customers never have the cookies, so they always get the live theme.

## Audit actions

`settings.theme_draft.save`, `settings.theme_draft.discard`, `settings.theme.publish` (`version`, `note` in `after`), `settings.theme.rollback`, `settings.theme.update` (direct save), `settings.theme.preview` (`draft_updated_at`, `expires_at`), and `media.upload` with `purpose: "theme.logo"`.

## Operations

- After a release that changes the Caddyfile, reload Caddy (404 on `/api/theme-preview` means it was not reloaded).
- To end all previews at once, rotate `COOKIE_SECRET` (this also ends other signed tokens, so only for a real leak). To end one person's, remove their theme permissions or switch the account off.
- Full troubleshooting: `docs/runbooks/theme-preview.md`.

Tests: backend unit and integration (`theme-versions`, `theme-preview`), storefront unit and Playwright e2e `theme-preview` (desktop and mobile). See [[Dev Testing and CI]].
