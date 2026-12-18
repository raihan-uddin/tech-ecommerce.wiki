# Admin Screens Overview

The shop admin lives at `admin.<shop domain>`. It is the Medusa admin with extra screens added for this platform. This section of the wiki describes the extra (custom) screens and the cards added to Medusa's own pages.

## How access works

- Every person has **one role**. The role is a set of permission keys (for example `orders.view`). The default roles are Owner, Manager, Order manager, Sales / Showroom, Warehouse / Stock, Accounts, Content & SEO, Writer, Support (read-only) and Developer / our support. See [[Admin Roles and Staff]].
- The server checks the permission on every request. The menu also **hides links** a role cannot open, so you only see pages you can use.
- Anything not listed in the permission table is **Owner only**. This includes Promotions, Campaigns (Medusa's own), API keys and Medusa's workflow screens.
- Each page in this section says "Who can use it" using the default roles. An owner can change roles, so check [[Admin Roles and Staff]] if something looks different.

## Menu map (custom screens)

| Menu item | Where in the menu | Page |
|---|---|---|
| Order queue | Orders, sub-item | [[Admin Order Queue]] |
| Products overview | Products, sub-item | [[Admin Products Overview]] |
| Brands | Products, sub-item | [[Admin Brands]] |
| Spec attributes | Products, sub-item | [[Admin Spec Attributes]] |
| Stock count | Inventory, sub-item | [[Admin Stock Count]] |
| Media library | Main menu | [[Admin Media Library]] |
| SEO Center | Main menu | [[Admin SEO Center]] |
| Redirects | Main menu | [[Admin Redirects]] |
| Comparisons | Main menu | [[Admin Comparisons]] |
| Home banners | Main menu | [[Admin Home Banners]] |
| Shop by need | Main menu | [[Admin Shop by Need]] |
| Campaign pages | Main menu | [[Admin Campaign Pages]] |
| Builder rules | Main menu | [[Admin Builder Rules]] |
| Demand | Main menu | [[Admin Demand]] |
| Reviews & questions | Main menu | [[Admin Reviews and Questions]] |
| Business & legal | Settings | [[Admin Business and Legal]] (includes [[Admin Integrations]]) |
| Theme & layout | Settings | [[Admin Theme and Layout]] |
| Roles & staff | Settings | [[Admin Roles and Staff]] |
| Activity log | Settings | [[Admin Activity Log]] |

Placement comes from each screen's route file (a "nested" screen sits under the named core menu item; the Settings screens sit in Settings).

## Core Medusa screens that matter

- **Orders, Draft orders** (view `orders.view`, change `orders.edit`; phone/showroom orders need `orders.create`). The order page also gets extra cards, see [[Admin Product Widgets]].
- **Products, Categories, Collections** (view `catalogue.view`). Product and category pages carry many added cards, see [[Admin Product Widgets]].
- **Price lists** (view `prices.view`, change `prices.edit`), see [[Admin Price Lists]].
- **Inventory, Reservations** (view `stock.view`, change `stock.edit`).
- **Customers** (view `customers.view`; export `customers.export`; deleting a customer is Owner only). **Customer groups**: view `customers.view`, change Owner only.
- **Promotions and Campaigns**: Owner only. Coupon cards are described in [[Admin Product Widgets]].
- **Settings → Store, Regions, Locations, Sales channels, Shipping**: view needs `settings.view`, change needs `settings.edit`.
- **Settings → Tax**: changes are blocked in Medusa's screen. VAT is edited only in [[Admin Business and Legal]] (Owner only).
- **Settings → Users and Invites**: replaced in practice by [[Admin Roles and Staff]].
- **Refunds, returns, claims and exchanges**: Owner only by default (`refunds.create`).

## Other things to know

- Every successful change made in the admin is written to the [[Admin Activity Log]].
- The sign-in page shows the shop's logo and name, with a note that it is for staff only. Logging out returns you to this page.
- The shop's page content system (Payload CMS), where installed, is at `admin.<shop domain>/cms` and is not covered here.
