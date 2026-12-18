# Admin Price Lists

Price lists are a **core Medusa screen** (Pricing, "Price lists"). The platform adds a **Flash deal** card to each price list page.

**Where:** Main menu, Price lists, then open a list.

## Who can use it

- **See lists and the Flash deal card:** `prices.view` (Owner, Manager, Order manager, Sales / Showroom, Warehouse / Stock, Accounts, Content & SEO, Support (read-only), Developer).
- **Create or change a list, and save the card:** `prices.edit` (Owner, Manager, Developer).

## Flash deal card

Shows a **Sale** price list on the home page as "Flash Deals", with a countdown to the end date, and on the deals page. Shoppers pay the prices of this list.

- **Show as flash deal** switch. Only a **Sale** list can be a flash deal, not an Override list.
- It needs a **start date and an end date**, the status **Active**, and **no customer groups** (a deal is for every shopper). The card tells you which condition is missing.
- **Deal quantity** per product: a whole number from 1, or empty for no bar. The home page shows "N of M claimed", counted from real orders since the start date (units returned later still count). When a product's quantity is reached its deal price stops ("Sold out, deal price stopped"). A product with tiered price rules cannot be capped.
- **Status line:** Off, Not shown (no dates or still a draft), Scheduled, Live, Ended, or Waiting (another deal that ends sooner is shown first; this one takes over when it ends).

## What is audited

Saving the card (`price_list.flash_deal.update`) and price changes on the list (`price_list.prices`) are in the [[Admin Activity Log]].

## Gotchas

- Add products and deal prices to the list first; a list with no products cannot hold deal quantities.
- Struck-through "was" prices on the shop are shown only for real previous prices.
