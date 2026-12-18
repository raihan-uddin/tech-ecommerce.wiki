# Admin Products Overview

A to-do list for the catalogue. It helps you find products that need work: no description, no SEO text, no photo or low stock.

**Where:** Products, sub-item "Products overview".

## Who can use it

`catalogue.view`: Owner, Manager, Order manager, Sales / Showroom, Warehouse / Stock, Accounts, Content & SEO, Writer, Support (read-only), Developer. The **Stock** column also needs `stock.view`; without it the column is hidden.

## What is on the screen

- **Search** by name, handle or SKU.
- **Status chips:** All, Active, Draft, and stock states Low stock and Out of stock.
- **"Also only show" chips** to narrow further: No SEO text, No description, Needs photo, Hidden from Google, Needs check, Possible duplicates.
- **Table:** Product, Stock (In stock, Low or Out), **To do** (what is missing, as small tags), Status. A duplicate row shows "Same as:" with the other product. Click a product to open and edit it.
- **Import specs from a CSV file** card at the bottom (only with `catalogue.edit_content` or `catalogue.edit`): first column is the product handle (or SKU), then one column per spec key. An empty cell keeps the value, `-` clears it, several values are written `a|b`, yes/no for on/off, at most 2000 lines. **Check the file** previews with nothing saved; **Import the good lines** saves them. Refused lines are listed with their line number.

## What is audited

The list only reads. The spec import is audited as product spec changes (`product.attributes.update`). Edits made after opening a product are audited on that product (see [[Admin Product Widgets]]).

## Gotchas

- "Needs check" shows products someone flagged with the **Flag for check** card on the product page.
- "Possible duplicates" means the same model code or the same name.
