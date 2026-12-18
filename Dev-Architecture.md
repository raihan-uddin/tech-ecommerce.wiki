# Dev Architecture

Part of the developer guide. Start with [[Dev Repository Layout]] if you want the folder map first.

## What runs

One **installation per client** (one host, one database, one set of secrets). There is no multi-tenant switch: the same code is built once per client and differs only in configuration from `clients/<id>/` (see [[Dev Clients and Themes]]). The decision is ADR 0004: [docs/architecture/adr/0004-one-installation-per-client.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/architecture/adr/0004-one-installation-per-client.md).

| Service | What it is |
|---|---|
| **storefront** | Next.js 16 (App Router) + Tailwind v4, with **Payload CMS 3 inside the same app**. Pages, `/bn` Bangla mirror, `/api/revalidate`, `/cms`. |
| **medusa-server** | Medusa v2 (`apps/backend`): Store API, Admin API, payment webhooks, and the Medusa admin UI with our extensions. |
| **medusa-worker** | Same code in worker mode: subscribers, workflows, scheduled jobs. |
| **PostgreSQL** | Databases `medusa` and `payload`. |
| **Redis** | Events, workflow engine, locks, rate limits. |
| **Meilisearch** | The `products` search index. |
| **Caddy + cloudflared** | Host and path routing behind a Cloudflare Tunnel; no open ports. |

Cloudflare sits in front (DNS, CDN, WAF, **Access** on the admin host) and R2 holds media and private files. Diagrams and the full container list: [docs/architecture/README.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/architecture/README.md). Stack summary: [docs/TECH-STACK.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/TECH-STACK.md).

## Data flow

1. **Shoppers** hit the storefront. Server components read Medusa through **one data layer**, `apps/storefront/src/lib/data/*` (Medusa JS SDK, BDT region, cache tags). Nothing else in the storefront talks to Medusa for catalogue reads. A Medusa outage raises `MedusaUnavailableError`; a 404 becomes `notFound()`.
2. **Search** is written by the backend and read directly by the storefront: the subscriber `src/subscribers/search-sync.ts` re-indexes affected products on product, price, category and inventory events; a nightly job does a full reindex. The storefront uses a search-only key. Cost, margin and exact stock counts are never indexed. Contract: [docs/architecture/modules-and-apis.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/architecture/modules-and-apis.md) and ADR 0007.
3. **Stock** reaches the storefront only as `stock_state` (`in` | `low` | `out`); `inventory_quantity` is stripped.
4. **Staff** use the Medusa admin plus our extensions (`apps/backend/src/admin`), guarded by server-side RBAC and an audit log: [[Dev Admin Extensions RBAC and Audit]]. Content (pages, blog) is edited in Payload's admin at `/cms`. A custom "B · Modern" admin (`apps/admin`) is planned after launch and does not exist yet.

## Backend modules

Custom Medusa modules live in `apps/backend/src/modules/*` (for example `shop-settings`, `staff-rbac`, `audit-log`, `brand`, `demand`, `reviews`, `wishlist`, `redirect`, `product-check`, payment providers for bKash/SSLCOMMERZ/showroom, `auth-phonepass` for phone-number customer login, `file-r2`, `notification-brevo`). Each has reversible migrations. Business logic is in `src/workflows` and `src/lib`; routes in `src/api`. Shop-wide settings are stored in the `shop_settings` module (see [[Dev Gotchas]] before writing to it).

## Caching and ISR

ADR 0006 ([docs/architecture/adr/0006-caching-and-performance.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/architecture/adr/0006-caching-and-performance.md)) describes two layers:

- **Origin:** Next.js data cache with **tags** (`product:<handle>`, `category:<handle>`, `listing`, `settings`, `menu`, ...). There are no time-based expiries. Medusa subscribers (and Payload hooks) call the storefront's signed `POST /api/revalidate` (HMAC with `REVALIDATE_SECRET`), batched.
- **Edge:** a Cloudflare cache rule that respects the origin's `s-maxage` and leaves `no-store` pages uncached.

Product pages, All Brands and showrooms are ISR. **Listings (category, brand, price list) are rendered per request on purpose** because filters and sorting are client navigations. Any page that reads `searchParams` or does a `no-store` fetch becomes per-request and `no-store`; the details and the as-built Cloudflare rule are in the "Cached catalogue pages (#1274)" gotcha of [docs/HANDOFF.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/HANDOFF.md). Cache Components stay off (Payload compatibility).

## CMS (Payload)

Payload runs inside the storefront image. It **fails closed**: unless `PAYLOAD_ENABLED=on`, `PAYLOAD_ADMIN=on`, a secret, a database URL and the correct admin host are set, `/cms` answers 404 and nothing connects to the database. In production the admin is served by its own container from the same image, on the admin host, behind Cloudflare Access; the shop host answers 404 for `/cms*`. Access rules come from `packages/permissions`. Details: [apps/storefront/README.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/apps/storefront/README.md) and [docs/sprints/cms-payload-plan.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/sprints/cms-payload-plan.md).

## Reading list

[docs/architecture/data-model.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/architecture/data-model.md) · [docs/architecture/environments.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/architecture/environments.md) · all ADRs in [docs/architecture/adr/](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/architecture/adr) · [apps/backend/README.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/apps/backend/README.md)
