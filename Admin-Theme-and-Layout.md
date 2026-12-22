# Admin Theme and Layout

How the shop looks: colours, logos, the header, the home page layout and hero, the sign-in page, the heading font, and a few on/off features. You can work on a **draft**, look at it on the real shop, and only then **publish**. Every publish is saved as a **version** you can roll back to. Nothing changes for shoppers until you publish.

**Where:** Settings, "Theme & layout". (Available since release v0.18.0. Logos and preview since v0.19.0. Header, home layout, sign-in style and heading font since v0.20.0. Square icon, checkout logo and logos on the preview card since v0.21.0.)

## Who can do what

| Permission | What it allows | Default roles |
|---|---|---|
| `theme.view` | See the screen, the saved draft and the versions. Can use **Preview draft** | Owner, Manager, Content & SEO, Support (read-only), Developer |
| `theme.edit` | Save a draft, discard it, upload logos, use **Preview draft** | Owner, Developer |
| `theme.publish` | Publish and roll back (together with `theme.edit`) | Owner, Developer |

- **The Owner publishes.** A person who can edit but not publish sees "You can save a draft. The Owner publishes it." This needs a custom role; in the default roles everyone who can edit can also publish.
- The "Developer / our support" account is switched off until the Owner turns it on for a support session ([[Staff Roles and Permissions]]).
- The server checks these permissions on every action. Locked buttons are only a convenience.

## What you can change

- **Colours:** one of the designed palettes (cards show primary, header, buy buttons and highlight). Every palette is checked for readable text (WCAG AA) before it can appear. A page carries only the colours of the palette in use.
- **Header (desktop):** **V2** (default: the menu bar with one drop-down per category) or **V1** (a dark top strip, a white main bar, and a brand-colour bar with a **Browse categories** button that opens a list of categories with their links). Both use the same menu data. Phones keep the same header either way.
- **Home layout:** see "Home layout" below.
- **Home page hero:** version A (slider and side banners), B (photo and search with shortcuts) or C (one offer as a large photo card). The offers and banners are edited in [[Admin Home Banners]]. Layout C replaces the hero with tiles.
- **Sign-in page style:** **C In-site** (default), **A Classic** (dark brand panel first, the form in a card beside it) or **B Modern split** (photo panel first, the form without a card). A and B keep the shop's header and footer.
- **Heading font:** **Inter** (default, the body font), **Poppins** or **Montserrat**, for page and section headings. Body text stays Inter. Bangla and the ৳ sign always use Hind Siliguri. Only the chosen font is downloaded.
- **Features:** switches for **Package Builder** ([[Admin Builder Rules]]), **Installation service**, **Dark mode for shoppers**, the **Bangla site** (see below), and **Wishlist**, **Compare products**, **Product reviews**, **Product questions & answers** and **Store pickup** (see "Shop features you can switch off").
- **Logos:** see below.

Only designs that exist in Figma can be chosen. Card style and corner radius are not options.

## Home layout

| Layout | What the home page shows |
|---|---|
| **A Classic** (default) | The hero, the category icon strip, the trust row, the flash deal and the promo banners, as before |
| **B Editorial** | Five large photo category tiles under the hero. No trust row, no flash deal, no promo banners |
| **C Deals-first** | A **sale bar** above the header, the flash deal first, then **three compact tiles instead of the hero** (made from the first three hero slides in [[Admin Home Banners]]: title, button link and photo) |

**The sale bar (layout C)** shows only what is really running. Nothing new to fill in:

1. The live **campaign** that ends first ([[Admin Campaign Pages]]): its title, its end time and a link to its page.
2. Otherwise the live **flash deal**: "Flash Deals", its end time and a link to the deals page.
3. With either one, the first **public coupon** is added ("Use code X — ৳Y off").
4. A coupon on its own links to the offers page.
5. Nothing running means no bar.

- The bar hides itself at the end time, even in a tab left open. The coupon line also hides at the coupon's own end.
- While layout C is published, the bar is on **every page**, not only the home page.

## Bangla site (/bn)

The **Bangla site (/bn)** switch is **on** by default: the shop has a Bangla version at `/bn` and a language switch (EN | বাং). (Added with issue 1435, in the release after v0.21.0.)

**This is a long-term decision, not a quick test.** Turning it off removes the Bangla pages from Google; after turning it back on, Google can take **weeks** to list them again. The screen shows this warning under the switch and asks you to confirm before you save, publish or roll back a change to it.

When it is **off**:

- No language switch in the header or the phone menu. The admin stays in English and বাংলা.
- Any `/bn` address sends the visitor to the same page in English (a temporary redirect, so the Bangla pages can come back later).
- Search engines get the English pages only: no Bangla links in the page code or the sitemap. English addresses do not change.
- Emails (back in stock, price drop, password reset) link to the English page.

Turn it on again and everything returns. A draft that turns it off can be previewed: in your preview the switch is gone; shoppers still see the live shop.

## Shop features you can switch off

These five are **on** by default, as the shop has always been. A theme published before the switches existed keeps them on. (Wishlist, compare, reviews and Q&A: issues 1426–1429, in the release after v0.21.0. Store pickup: issue 1434, v0.25.0.)

| Switch | When it is off |
|---|---|
| **Wishlist** | No heart in the header, on product cards or on product pages; no Wishlist in the account menu; the account's wishlist page is closed (page not found). Every saved item is kept and comes back when you turn it on. |
| **Compare products** | No compare icon in the header, no Compare buttons on cards and product pages (also "+ Compare" in the similar-products list); the compare page is closed. Your "X vs Y" comparison pages stay. |
| **Product reviews** | No star rating under the product name, no Reviews tab, and no rating in what search engines read (the stars in Google results go away). The compare page has no rating row. Reviews are kept, and staff can still approve and reply in [[Admin Reviews and Questions]]. |
| **Product questions & answers** | No Questions tab and no question count on product pages; shoppers cannot ask. Questions and answers are kept, and staff can still answer them. |
| **Store pickup** | Checkout offers home delivery only: no Store Pickup option and no Pay at showroom. No pickup line in the product page's delivery card and no Pay at showroom mark in the footer. A shopper who is at checkout when you switch it off is asked to choose home delivery. Orders already placed for pickup are not changed, and the showroom page stays. |

The shop's own system refuses these features too while they are off, not only the pages. A draft that turns one off can be previewed like any other change.

**Notify me** (back-in-stock emails) is switched in **Settings → Business & legal → Stock**, not here. Off: no Notify me on product pages, cards or the package builder, no alerts page in the account, and no back-in-stock emails are sent. Sign-ups already made are kept and their emails go out once it is on again.

## The draft workflow

1. Change things on the screen.
2. **Save draft** keeps your work for later and does not touch the live shop. The page shows who saved the draft and when, and a badge "Draft differs from live" when it is not the same as what shoppers see. "Unsaved changes" means edits on the screen that are not saved yet.
3. **Preview draft** to look at it on the real shop (next section).
4. Write a short **version note** (for example "Dark header for Eid") and press **Publish**. You can publish the draft or the values on screen. The shop shows the new look within about a minute.
5. **Discard draft** throws the saved draft away. **Undo changes** goes back to the last published look on screen. **Back to the original look** goes back to the look the shop was first built with.

If someone else saved a newer draft while you were publishing, your publish still works and their newer draft is kept.

## Versions and roll back

The **Versions** section lists the last **20** publishes, newest first: number, note, who and when. The live one has a **Live** badge.

- **Roll back to vN** publishes that older look again. It is added as a **new** version with the note "Rollback to vN", so nothing is lost and you can roll forward again.
- **The first publish keeps the old look.** Before versions existed, the shop had a look but no history. When you publish for the first time, the look that was live until then is stored as **v1, "Live before versions"**, so you can go back to it.
- A rollback is refused if that version uses a palette that no longer exists or a logo file that was deleted. You see an error; nothing is published.
- Your saved draft is kept when you roll back.

## Preview draft

**Preview draft** opens the shop in a new tab showing your **saved** draft. It is enabled once a draft is saved. Unsaved edits are not in the preview, so press **Save draft** first.

- **Only your browser** sees the draft. Other visitors, and other staff, see the live shop.
- The preview link works for **60 seconds**. Open it at once. If it says "expired", press **Preview draft** again.
- Once opened, your preview lasts **30 minutes** in that browser.
- A bar at the top says "Preview of an unpublished theme. Only you can see it." Press **Exit preview** to leave. Closing the tab does not end it; Exit preview or the 30 minutes do.
- Preview pages are never stored for other people and never appear in Google.
- If you lose theme access (role changed or account switched off), your preview stops at once.
- If the draft switches the **Package Builder** on, the builder works in your preview (only for you); shoppers still follow the live setting.
- A preview **does not change the icons** (browser tab, app icon). Browsers keep icons for a long time, so they change only when you publish.

## Logos

Four logo slots, as in the design:

| Slot | Used for |
|---|---|
| **Header (light)** | Header bar on the normal look, and the checkout header |
| **Header (dark)** | Header in dark mode and on dark headers, and the checkout header |
| **Footer** | The footer. If empty, the dark header logo is used |
| **Square icon** | Browser tab icon (favicon), the phone home-screen icon and the installed-app icons |

- File types: **PNG, WebP or JPEG**, up to **2 MB**, at most 4096 pixels on a side. **SVG is not accepted.**
- The **square icon** must be square and at least **512 x 512** pixels. It is drawn as the tab icon, the Apple home-screen icon and the app icons, and is used only once **published** (not in a preview). Browsers fetch the new icon after a publish, but some keep an old tab icon until the tab is reopened.
- Logos are fitted into a 200 x 48 space. An empty slot keeps the shop's built-in logo or icon.
- The **checkout** header uses the uploaded logos too.
- Uploaded logos are saved in the [[Admin Media Library]] (tag "logo") and travel with the draft, publish, versions and roll back like the rest of the theme.
- The small preview card on the screen shows the palette with the uploaded **square icon** and **dark header logo**. Use **Preview draft** to see everything on the real shop.

## Social share image

When a page is shared on Facebook, WhatsApp and similar, the shop's default share image is made automatically from the **published dark logo** on the **published palette's header colour**. Publish a new palette or logo and the image updates (within about 10 minutes). With no logo uploaded it looks as before. You do not upload this image yourself.

## What is audited

Saving and discarding a draft, publishing, rolling back, previewing and uploading a logo are recorded in the [[Admin Activity Log]]. Publish entries include the version number and your note. The preview link itself is never recorded.

## Gotchas

- Publish asks "Publish to the live shop?" and needs a note.
- Layout C with nothing on sale (no live campaign, flash deal or public coupon) shows no sale bar and no flash deal; the page starts with the tiles.
- Not switchable here: "Request this product" and price alerts follow their switches in Business & legal → Stock (price alerts go with Notify me). The PC builder gets a switch when the PC builder exists. There is no "Powered by" credit to switch.
- Store pickup off does not change your info pages: the Delivery, FAQ and How to buy pages still describe pickup until you edit them in the content admin.
- A preview that shows the live look on some pages is a shop cache problem, not yours; ask the developer (see [[Dev Theme Drafts Versions and Preview]]).
- Developers: [[Dev Theme Drafts Versions and Preview]].
