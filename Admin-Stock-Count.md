# Admin Stock Count

Set the stock of many products at once from a count sheet.

**Where:** Inventory, sub-item "Stock count".

## Who can use it

`stock.edit`: Owner, Manager, Warehouse / Stock, Developer.

## How it works

1. **Download count sheet.** You get a CSV with one row per product and location.
2. Write the counted quantity for each product. Leave it empty if you did not count it. Save as CSV (in Excel: File, Save As, CSV).
3. **Upload filled sheet (CSV).** You now see a **preview**: how many quantities will change, how many are already correct, and rows with a problem (line number, what is wrong, the value in the file). Changes are listed with Product, Location, Now, Counted and Difference.
4. **Update stock** and confirm. The shop shows the new stock right away.

Nothing is saved until you confirm. Rows with a problem are skipped and the other rows are applied. Products not in the file keep their stock. If the stock changed between your preview and the confirm, the update is refused and you preview again. Uploading the same sheet twice changes nothing the second time.

## What is audited

Every changed stock level gets its own entry in the [[Admin Activity Log]], all sharing one **batch id** that the screen shows after the update (search for it in the log).

## Gotchas

- Count only what you really counted; an empty cell means "do not touch".
- Single stock edits are done on the Inventory pages of Medusa.
