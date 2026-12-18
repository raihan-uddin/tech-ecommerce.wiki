# Admin Order Queue

A working list of orders by status, newest first. Use it to find orders to pack, check cash-on-delivery (COD) calls, print invoices and export.

**Where:** Orders, sub-item "Order queue".

## Who can use it

- **See the page:** `orders.view`. Default roles: Owner, Manager, Order manager, Sales / Showroom, Warehouse / Stock, Accounts, Support (read-only), Developer.
- **Mark packed:** also needs `orders.fulfil` (Owner, Manager, Order manager, Warehouse / Stock, Developer).
- **Export CSV:** needs `customers.export` too (Owner, Manager, Accounts). Without it the button is not shown.
- **Print invoices:** `orders.view`.

## What is on the screen

- **Status tabs** with live counts: All, New, Paid, Packed, Shipped, Delivered, Cancelled.
- **Filters:** payment method (COD or Showroom), COD call result, delivery (inside Dhaka, outside Dhaka, pickup), district, and a From / To date range.
- **Table:** order number (opens the order), date, customer and area (phone shown under the name), items, total, payment (with a green "paid" mark; COD orders that are New or Paid also show the call result or "Not called yet"), courier and status.
- **Tick boxes** at the start of each row, plus "Select all on this page".
- **Mark packed:** creates the fulfilment for every ticked order that still has items to pack, after you confirm. If some fail you are told how many; open those orders to see why. Only do it when the goods are really packed.
- **Print invoices:** opens the ticked orders' invoices as PDFs in a new tab, up to 50 at once.
- **Export CSV:** downloads the list as filtered now.

## Limited view for some roles

A role **without** `customers.export` (for example Sales, Warehouse, Support) sees at most the first 200 rows of a result and at most 31 days at a time, because the list holds customers' names, phones and addresses. A note on the page tells you the range in use. Narrow the filters to reach older orders. A date range with very many orders asks you to choose a shorter range.

## What is audited

The page itself only reads. Packing creates a normal order fulfilment, which the [[Admin Activity Log]] records like any admin change. A CSV export is a customer-data download and needs the export permission.

## Gotchas

- Mark packed does not book the courier. Booking and tracking numbers are done on the order page (see [[Admin Product Widgets]], "Order handling").
- Phone numbers and addresses are customer data. Do not share exports.
