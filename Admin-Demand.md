# Admin Demand

Customers asking for products that are out of stock. Call them back and mark what happened.

**Where:** Main menu, "Demand".

## Who can use it

- **See:** `demand.view` (Owner, Manager, Order manager, Sales / Showroom, Warehouse / Stock, Content & SEO, Support (read-only), Developer).
- **Change a request's status:** `demand.edit` (Owner, Manager, Order manager, Sales / Showroom, Developer).
- **See names, phones and emails:** also needs `customers.view`. Without it the contact details are hidden (the server also strips them).

## What is on the screen

- **Number tiles:** People waiting, New requests, Called back, New in 7 days.
- **Product requests tab:** requests from the "Request this product" form. Filter by status (New, Called back, Done) or search by product, name or phone. Table: Product (links to the product, or free text for a product you do not list), Qty, Contact, Note, Asked on, and a **Change status** control (New, Called back, Done).
- **Notify me tab:** customers who asked to be told when a product is back in stock. Search by product, phone or email. This tab is read only.

## What is audited

Status changes (`demand.request.update`, `demand.alert.update`).

## Gotchas

- Whether the "Notify me" and "Request this product" forms show on the shop is set in [[Admin Business and Legal]] (Stock tab).
- A "Notify me" customer is emailed automatically when the product returns; you do not send it from here.
- The page asks you to call back, but no response time is promised to customers.
