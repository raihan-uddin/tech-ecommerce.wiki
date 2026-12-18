# Admin Brands

The list of brands shown on product pages and in the brand filter.

**Where:** Products, sub-item "Brands".

## Who can use it

- **See the list:** `catalogue.view` (Owner, Manager, Order manager, Sales / Showroom, Warehouse / Stock, Accounts, Content & SEO, Writer, Support, Developer).
- **Create, edit, delete a brand:** `catalogue.edit` (Owner, Manager, Developer).
- **Edit a brand's page text:** `catalogue.edit`, or `catalogue.edit_content` together with `content.publish` (so Content & SEO can do it; a Writer cannot).

## What is on the screen

- **Search brands** and a table: Brand, Handle, Products (count), Status (Shown or Hidden), Order.
- **New brand / Edit:** Name, web address (handle), Logo, Description in English and Bangla, Website, Sort order (lower shows first), and "Show on the website".
- **Page text:** the text shoppers and Google read on the brand's page: intro, a heading and longer text under the products, up to a limited number of questions and answers (a question needs its answer in the same language), and search title, description and sharing image in both languages. Plain text only; a language left empty shows nothing in that language. Write only claims you can back up.
- **Delete:** only brands with no products.

## What is audited

Creating, updating and deleting a brand (`brand.create`, `brand.update`, `brand.delete`) and saving page text (`brand.content.update`).

## Gotchas

- Changing a brand's handle leaves one-hop redirects from the old brand page and from its filter pages, so old links keep working.
- A product's brand is chosen on the product page (the Brand card, see [[Admin Product Widgets]]).
- Brand pages for Google (for example `/cctv-camera/dahua`) are managed on each category page, not here.
