# Admin Campaign Pages

Landing pages for a sale or occasion (for example an Eid campaign), at `/campaign/<address>`. Live campaigns also appear on the shop's Offers page.

**Where:** Main menu, "Campaign pages".

## Who can use it

- **See:** `content.view` or `settings.view`.
- **Save:** `content.publish` or `settings.edit` (Owner, Manager, Content & SEO, Developer).

## What is on the screen

A list of campaigns (up to 50) with an **Add a campaign** button. Each campaign has:

- **Title**, optional **Intro** and optional **Terms**.
- **Address** (the part after `/campaign/`, for example `eid-ul-fitr-2027`).
- **Starts / Ends** in **Dhaka time**.
- **Published** switch. A new campaign starts switched off (a draft); its page is not found by visitors.
- **Category (handle):** every product of that category and its sub-categories is shown, up to 48, in stock first.
- **Products (handles, one per line):** shown first, in the order written, up to 48. Use a category, products, or both.
- **Hero photo** (1600 x 800 px) and **Phone photo** (1080 x 608 px), both optional, with a 2 MB limit and a Remove button.
- A status badge: **Upcoming (hidden from search)**, **Live**, **Ended (page stays, says so)**, or **Off (draft)**. **Open the page** goes to it.

## What is audited

Saving is a settings change (`settings.campaign_pages.update`).

## Gotchas

- A save shows on the shop within about a minute; a start or end takes effect within about 10 minutes of its time.
- After the end date the page stays up with an "ended" notice. Before the start it is hidden from search.
- Coupon codes on the Offers page are chosen on each promotion (the "Offers page" card, see [[Admin Product Widgets]]); they are not set here.
