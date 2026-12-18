# Staff Roles and Permissions

Each person has **one role**. The role decides which menus you see and what you can change. The admin checks this on the server, not only on the screen. If a button is missing, your role does not allow it.

## The ten built-in roles

| Role | Can | Cannot |
|---|---|---|
| **Owner** | Everything: staff, cost prices, refunds, settings, coupons, customer data requests | Nothing is blocked, but the shop must always keep one active Owner |
| **Manager** | Products, prices, stock, orders, content, reviews, demand, customer lists and exports, cost prices (view), activity log (view). Invites Sales and Warehouse staff | Change settings, switch accounts off, change cost prices, issue refunds, create coupons |
| **Order manager** | View and confirm orders, cancel, add notes and tracking, pack and ship, create phone and showroom orders, handle demand requests | Edit products, prices or stock. See cost prices |
| **Sales / Showroom** | Create and confirm orders, approve reviews and answer questions, handle demand requests, see prices and stock | Pack and ship, edit products, see cost prices |
| **Warehouse / Stock** | Edit stock and run the stock count, pack and ship orders | Confirm or cancel orders, change prices, see cost prices |
| **Accounts** | View orders, prices, cost and margin, customers and the activity log, mark payments as received, export customers and the activity log | Change products, stock, orders or settings |
| **Content & SEO** | Edit and publish product text, pages and blog posts, manage media, banners, campaigns and SEO, approve reviews | Change prices or stock, see cost prices |
| **Writer** | Edit product text and photos, write draft pages | Publish pages, change prices, products' status or address |
| **Support (read-only)** | Look up orders, products, customers and stock | Change anything |
| **Developer / our support** | Technical help: settings, integration keys, theme, and most daily work | Change staff, cost prices or refunds. The account is **switched off** until the Owner turns it on |

Sales / Showroom and Warehouse / Stock are tied to one showroom or warehouse location.

## Owner-only actions

Only the Owner can:

- Invite someone and give any role, change roles, and switch accounts on or off.
- Change cost prices.
- Issue refunds.
- Create and edit coupons (Promotions).
- Change VAT settings.
- Export or erase a customer's personal data.
- Do anything the admin has no rule for. By default such a screen is Owner only.

Only the Owner and Accounts can export the activity log.

## Who sees cost prices

Cost price and margin show only to Owner, Manager, Accounts and Developer. Everyone else never receives these numbers, even in lists.

## Safety rules

- The last active Owner cannot be demoted, switched off or deleted.
- A switched-off account is signed out at once and cannot use the admin.
- Deleting an account removes its role and switches it off.
- Roles that cannot export customers see at most 50 rows a page in customer and order lists. This is on purpose.

## Custom roles

Custom roles are planned, not available yet. Use the ten built-in roles for now. When custom roles arrive, they will be made by copying a built-in role. The shop owner decided that a custom role can never hold these five permissions: manage staff, change cost prices, export customers, export the activity log, issue refunds.

## How to see what a role can do

1. Go to **Settings, Roles & staff**.
2. Press **Invite staff** or **Change role**.
3. Pick a role. The screen lists what the role **can** and **can't** do.

Related pages: [[Staff Inviting and Offboarding]], [[Staff Getting Started]].
