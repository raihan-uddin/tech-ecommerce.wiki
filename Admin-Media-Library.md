# Admin Media Library

Every photo and PDF used on the shop, in one place. Upload once, reuse on any product.

**Where:** Main menu, "Media library".

## Who can use it

- **See:** `media.view` (Owner, Manager, Order manager, Sales / Showroom, Warehouse / Stock, Accounts, Content & SEO, Writer, Support (read-only), Developer).
- **Upload, edit, delete:** `media.edit` (Owner, Manager, Content & SEO, Writer). Developer can view only.
- **Adding library photos to a product** also needs a product photo right (`catalogue.edit_content` or `catalogue.edit`).

## What is on the screen

- **Upload area:** drop files or choose files. Photos: JPEG, PNG, WebP or AVIF, up to 5 MB. Documents: PDF, up to 10 MB. Each file shows waiting, uploading, added. If some fail you see how many.
- **Search** by name, tag, alt text or product; filter by **Type** and **From** (where it is used); switch between **Grid** and **List**; page through.
- **Each file** shows "Used in N" (or "Not used yet").
- **Open a file** to see its address with a **Copy** button, edit **Alt text** in English and Bangla (it describes the picture for people who cannot see it, and for Google), edit **Tags**, and see **Where it is used** (product, brand logo, banner). PDFs open in a new tab.
- **Delete:** removes the file from the library and from storage. It cannot be undone, and a file still used somewhere cannot be deleted: remove it from where it is used first.

## What is audited

Upload, update, attach to a product and delete (`media.upload`, `media.update`, `media.attach`, `media.delete`).

## Gotchas

- Product pages list PDFs under "Downloads" after you add them to the product (see [[Admin Product Widgets]], Documents card).
- Home banner and campaign photos have their own size limits; see [[Admin Home Banners]] and [[Admin Campaign Pages]].
