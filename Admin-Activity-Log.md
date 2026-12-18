# Admin Activity Log

A record of every change staff made: prices, stock, orders, roles and settings. Entries cannot be edited or deleted.

**Where:** Settings, "Activity log". Short **History** cards also appear on product, order and inventory pages.

## Who can use it

- **See:** `audit.view` (Owner, Manager, Accounts, Developer / our support).
- **Export CSV:** `audit.export` (Owner, Accounts).

## What is on the screen

- **Filters:** What changed (Prices, Price lists, Cost prices, Stock, Orders, Products, Roles, Staff accounts, Settings, VAT, Exports; or Everything), Record type (for example `order`), Record ID, Where (Shop admin, Content admin, System, or Anywhere), and a From / To date in Dhaka time. **Clear filters** resets.
- **Table:** When, Who, What, Record. Entries made by the support account are marked **Support access**; automatic ones say System.
- **Details** on a row shows each field with its **Before** and **After** value.
- **Export CSV** downloads what is filtered now, up to the newest 50,000 rows. Narrow the date range to export everything.

## What is recorded

Every successful change made in the admin is recorded with who, what, when and, for prices, stock, order and payment status and tax, a before and after. Customer and draft-order changes record only the names of the fields changed, not personal data. **Secrets and keys are masked** (shown as dots) wherever they would appear. Examples of actions: price and cost updates, stock adjustments and counts, order notes and COD calls, role changes, settings saves, media and product edits, redirect changes, IndexNow submissions, courier bookings. The export itself is also recorded.

## History cards

On a product, order or inventory item page, the **History** card shows the last 20 entries for that record with a link **Open in Activity log**. It needs `audit.view`.

## Gotchas

- Most settings and staff changes are saved together with their log entry: if the entry cannot be written the change is undone. A few routine admin writes are logged on a best-effort basis, retried and flagged if they still fail.
- The log shows who did something, so each person should use their own account.
