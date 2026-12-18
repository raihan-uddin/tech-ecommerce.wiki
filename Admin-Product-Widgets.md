# Admin Product Widgets

Besides its own screens, the admin adds **cards** to Medusa's product, variant, category, order, customer, price list, promotion and inventory pages. This page lists them by where they appear. Each card checks your permission; if you lack it the card is hidden or read only.

## On a product page (Products, open a product)

| Card | What it does | Who (default roles) |
|---|---|---|
| **Needs a check / Flag for check** | Flag a product with a note ("what needs checking?"), optionally also take it off the website (draft). **Mark as checked** when done. Shows **Possible duplicates** (same model code or name). | See: `catalogue.view`. Flag or mark: `catalogue.edit_content` or `catalogue.edit`. Taking it off the website: `catalogue.edit`. |
| **Specifications** | The product's spec values; they drive category filters and the spec table. | Save: `catalogue.edit_content` or `catalogue.edit`. |
| **Model, warranty and key specs** | Model number, maker's part number (MPN), warranty in months, key features (one per line), extra spec rows ("Name: value"), "No real photo yet" flag, and "Show first in Featured on the home page". Empty means not shown. | Text fields: `catalogue.edit_content`. **Warranty, photo flag and Featured need `catalogue.edit`** (a promise to customers or home page change). |
| **Our notes on this product** | What is good, what to know before buying, best for, in the box, short Bangla summary, "Compare with" and "Frequently bought together" product handles, product video (YouTube link), spec sheet (PDF link). | `catalogue.edit_content` or `catalogue.edit`. |
| **Search engines (SEO)** (side) | Search title and description, canonical page (another page of this shop only), GTIN, MPN, "List in Google Merchant Center and Meta" (off leaves it out of both feeds), "Hide from Google (noindex)". Leave empty to use the product name and description. | Text: `catalogue.edit_content` or `catalogue.edit`. Hide from Google: `catalogue.edit`, or `catalogue.edit_content` with `content.publish`. |
| **Brand** (side) | Choose the brand. | `catalogue.edit`. |
| **Discontinued by the maker** (side) | Marks the model discontinued (stays on sale while you have stock; "Notify me" hides once sold out), picks a **successor** product, and can send visitors to it with a permanent redirect (also removes the product from the sitemap). | `catalogue.edit`. |
| **Documents (PDF)** | Datasheets, manuals and warranty cards listed under "Downloads". Pick from PDFs already in the [[Admin Media Library]]; title in English and Bangla. | `media.edit` plus a product right. |
| **Photos from the library** | **Pick from library** adds existing photos to the product. | `media.edit` plus a product right. |
| **History** | Last 20 recorded changes for this product. | `audit.view`. |

## On a variant (open a product, then a variant)

| Card | What it does | Who |
|---|---|---|
| **Price info** | Cash price, card price (empty means none), and **Call for price** (hides the price and Add to cart; shoppers call you). A warning appears if the price is below cost plus the minimum margin; you can still save. | See: `prices.view`. Save: `prices.edit`. |
| **Cost price and Margin** | Shown only to roles that may see cost. | See: `cost.view` (Owner, Manager, Accounts, Developer). Change: `cost.edit` (Owner only). |
| **Bulk prices** | Lower price per unit from a quantity (for example from 5, from 10). Each must be lower than the one before. The cart applies them by itself. | See: `prices.view`. Save: `prices.edit`. |
| **Sold by** | Piece or **Metre** (with minimum and step in metres) for cable. For metre selling the variant price is the price of one metre. | See: `catalogue.view`. Save: `catalogue.edit`. |

## On a category page (Products, Categories)

- **Products in this category:** counts including drafts, with and without sub-categories (`catalogue.view`).
- **Category page text:** Bangla name, home page tile, icon, menu group, header note, intro, price-list answer, text under products, questions and answers, and search title and description. Live at once. Save: `catalogue.edit`, or `catalogue.edit_content` with `content.publish`.
- **Filters:** which filters show in the category sidebar, their order and how each is drawn (Checkboxes, Range, Pills). Brand, price and stock filters are always there. Save: `catalogue.edit`.
- **Brand pages for Google:** a page for a category plus one brand (for example `/cctv-camera/dahua`) with its own text; listed in the sitemap. Deleting one redirects its address to the category.

## On an order page

- **Order handling** (side): **COD confirmation call** (result and a staff note; `orders.edit`), **Internal notes** (add only; staff-only, cannot be edited or removed; `orders.edit`), **Courier booking** (book through the courier's API when connected, or book on the courier's website and enter the tracking number, courier and optional link, then **Mark as shipped**; `orders.fulfil`), **Ready for pickup** for pickup orders (`orders.edit`), **Cash on Delivery money** and **Showroom payment** (record cash or payment received; `payments.mark_paid`: Owner, Manager, Accounts), the customer's note, and the online payment fee line. Create the fulfilment first, then book.
- **Invoice** (side): print an invoice PDF in English or Bangla (`orders.view`).
- **History:** last 20 changes (`audit.view`).

## Other pages

- **Customer page, Personal data (Owner only):** export a customer's data (JSON) or **Erase customer**. Erasing removes name, phone, email and addresses from the account and related records; orders and amounts stay; it cannot be undone. Check the request really comes from that customer first.
- **Price list page:** see [[Admin Price Lists]].
- **Promotion page (coupons, Owner only):** **Minimum order** (items total, before discount, excluding delivery) and **Offers page** (publish this code on the Offers and Deals page; off by default).
- **Inventory item page:** **History** (last 20 changes, `audit.view`).
- **Sign-in page:** shows the shop's logo and name, and "For shop staff only".

## What is audited

Saves from these cards are recorded in the [[Admin Activity Log]]: for example `product.content.update`, `product.seo.update`, `product.details.update`, `product.documents.update`, `product.discontinued.update`, `product.check.flag`, `price.update`, `cost.update`, `price.bulk.update`, `variant.sale_unit.update`, `order.cod_call`, `order.note`, `category.content.update`, `customer.data_export`, `customer.erase`.
