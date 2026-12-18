# Admin Business and Legal

The one place for the shop's contact details, address, hours, legal numbers and several shop-wide settings. The website, emails and invoices read from here. This page also holds the connectors, see [[Admin Integrations]].

**Where:** Settings, "Business & legal".

## Who can use it

Each tab shows only if your role may use it.

- **Business details:** see with `settings.view` (Owner, Manager, Accounts, Developer) **or** `content.publish` (Content & SEO). Edit with `settings.edit` (Owner, Developer). A Content & SEO user can change **only the Highlights**.
- **Order alerts, Stock, Pricing, Delivery, Payments, Couriers:** see with `settings.view`, edit with `settings.edit`.
- **VAT:** **Owner only** (view and edit).
- **Integrations:** see status with `integrations.keys.view_status` (Owner, Manager, Accounts, Developer); change keys with `integrations.keys.edit` (Owner, Developer).

## Tabs

- **Business details:** shop name, legal name (as on the trade licence), short name, tagline, "about" text; contact (hotline, general/sales/support emails, website domain, department phone numbers for Sales, Support, Installation, Accounts, Other); address in English and Bangla with country, Google Maps link and map pin; opening hours (each open day needs opening and closing time) and a holiday note; social links (https); legal numbers (Trade licence, TIN 12 digits, BIN 9 or 13 digits); support hours; return policy summary; replacement period in days; free site survey area; up to 5 **Highlights** (short promises such as "Official warranty": only write what the shop really offers).
- **Order alerts:** staff emails that get a message for every new order, one per line, up to 10.
- **Stock:** show "Notify me" on out-of-stock products; show the "Request this product" form (requests land in [[Admin Demand]]); the number of units from which a product reads "In stock" (below it customers see Low stock; the exact count shows only when low, "Only N left").
- **Pricing:** minimum margin percent. When staff set a price below cost plus this margin the price box warns before saving; they can still save. Only roles that can see cost see the warning.
- **VAT:** rate and whether prices already include VAT. Applies to new orders. Ask your accountant first.
- **Delivery:** "Free delivery on orders from" an amount. Applies inside and outside Dhaka; store pickup is always free. It is saved as a zero price on the home-delivery options. Empty switches it off and removes those free prices.
- **Payments:** the order the checkout lists payment methods, the name shown (English and Bangla), and when each is offered (order amount from / up to, optional districts). Online methods also take a **fee percent** (0 to 10), charged on items plus delivery and rounded up to whole taka. Cash on delivery is for home delivery only; pay at showroom is for pickup only. SSLCOMMERZ and bKash appear at checkout only once switched on under Integrations.
- **Couriers:** a tracking link per courier, using the courier's https link with `{tracking_number}` where the number goes.
- **Integrations:** see [[Admin Integrations]].

## What is audited

Every save is a settings change (`settings.<name>.update`), done so that if the audit entry cannot be written the change is undone. Integration saves are audited with field names only, never secret values. Free delivery is `settings.delivery.update`.

## Gotchas

- Most changes reach the website within a minute.
- Each tab has its own **Save**. Leaving with unsaved changes asks you to confirm; an "Unsaved changes" badge shows.
- Medusa's own Tax screens cannot change VAT. Use the VAT tab.
