# Stock and Inventory

Stock is the shop's own number. It does not come from any other program. Every stock change is written in the Activity log.

Roles that can edit stock: Owner, Manager, Warehouse / Stock, Developer. Many roles can view it.

## The three stock states

Customers see a state, not the exact number.

| State | When |
|---|---|
| **In stock** | The available quantity is at or above the threshold |
| **Low stock** | The quantity is 1 or more, but below the threshold. The shop shows the count |
| **Out of stock** | The quantity is 0 |

The default threshold is 4. To change it, go to **Settings, Business & legal, Stock** (needs the settings right: Owner or Developer). A change refreshes the shop pages, search and listings.

Products with stock tracking switched off always show as in stock.

## How to change the stock of one product

1. Open **Products** and open the product.
2. Open its variant.
3. Change the stock level and save.

## How to do a stock count (many products)

Where: **Inventory, Stock count**.

1. Press **Download count sheet**. It is a CSV file with every product, its SKU and the stock the system has.
2. Open it in Excel. Type the number you counted on the shelf. Leave a row empty if you did not count it.
3. Save as **CSV**, not `.xlsx`.
4. Upload the file under **Upload filled sheet (CSV)**.
5. Read the **preview**. Each change shows the old number, the new number and the difference. Rows with a problem, such as a wrong SKU or a letter instead of a number, are listed and skipped.
6. Check the big differences against the shelf.
7. Press **Update stock** and confirm. Nothing changes before this step.
8. Check two products on the shop.

Products that are not in the file keep their stock. If an order arrives between the download and the upload, count those products again.

## Notify me alerts

On an out of stock product, customers can press **Notify me** and leave their contact. When stock goes above 0, the shop sends the email by itself.

- Staff see who is waiting in **Demand**. See [[Customers Reviews and Demand]].
- The switches are in **Settings, Business & legal, Stock**: **Notify me** and **Request this product**. If you turn Notify me off, price alerts stop too.
- For a discontinued product, Notify me is hidden once it sells out.

## Good habits

- Do the stock count weekly and after every delivery of goods.
- Never upload a sheet without reading the preview.
- Do not pack an order in the system before it is packed on the table. See [[Orders and Order Queue]].
