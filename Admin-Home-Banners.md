# Admin Home Banners

Change the home page's slides and banners without a new release.

**Where:** Main menu, "Home banners".

## Who can use it

- **See:** `content.view` or `settings.view` (Owner, Manager, Content & SEO, Writer, Support (read-only), Accounts, Developer).
- **Save:** `content.publish` or `settings.edit` (Owner, Manager, Content & SEO, Developer).

## What is on the screen

By default the shop shows its **built-in banners**; the page lists them. **Edit these banners** starts you from them, and **Use the built-in banners** goes back.

Three groups:
- **Hero slides:** the big slider at the top. Only the first 4 that are switched on and in their dates are shown, in the order you set.
- **Side banners:** the two next to the slider.
- **Promo banners:** the three coloured banners further down (tablet and computer).

Each banner has: a tab and small heading, title, subtitle, "after the price" text, a button label and where it goes (optional, for example `/deals`), the **category** it links to, an on/off switch, an order (Move up / Move down / Remove), and optional **Show from / Show until** dates. Photos: a main photo, an optional narrow phone photo, and optional Bangla versions (WebP, AVIF, JPEG or PNG, up to 2 MB each). Without a photo the category's product photo and starting price are used. Promo banners can use artwork with the text inside the image, a colour (Orange, Teal, Purple) or by position.

## What is audited

Saving is a settings change (`settings.home_banners.update`), recorded with the person who made it.

## Gotchas

- A save shows on the shop within about a minute. A banner's start or end date takes effect within about 11 minutes of that time.
- A page that fails checks tells you which field to fix and does not save.
