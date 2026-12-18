# Admin Comparisons

"X vs Y" pages at `/compare/x-vs-y` that compare two products side by side.

**Where:** Main menu, "Comparisons".

## Who can use it

- **See:** `catalogue.view` (Owner, Manager, Order manager, Sales / Showroom, Warehouse / Stock, Accounts, Content & SEO, Writer, Support, Developer).
- **Add, edit, delete:** `catalogue.edit` (Owner, Manager, Developer), or `catalogue.edit_content` together with `content.publish` (Content & SEO). A Writer cannot, because a published page is live and in the sitemap.

## What is on the screen

- **Table:** Products, Address, Status. Status is **On the shop**, **Draft**, or **Product not on sale**.
- **Add comparison / Edit:** first and second product (by handle, the last part of a product's address), Verdict in English and Bangla, Author with optional link (https), and a **Published** switch.
- **Written content** for each product, in both languages: Pros and Cons (one per line), Best for, a Badge (None, Best value, Best performance), "Our verdict", plus author role and description.
- **Delete:** the page leaves the shop and the sitemap.

## What is audited

Create, update, delete (`comparison.create`, `comparison.update`, `comparison.delete`).

## Gotchas

- A page shows only when it is published **and** both products are on sale. It is indexed by search engines only when both product pages are.
- Which spec value "wins" in the table comes from each spec's setting in [[Admin Spec Attributes]].
