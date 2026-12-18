# Admin Theme and Layout

How the shop looks: colours, logos, the home page hero and a few on/off features. You can work on a **draft**, look at it on the real shop, and only then **publish**. Every publish is saved as a **version** you can roll back to. Nothing changes for shoppers until you publish.

**Where:** Settings, "Theme & layout". (Available since release v0.18.0; logos and preview since v0.19.0.)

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

- **Colours:** one of the designed palettes (cards show primary, header, buy buttons and highlight). Every palette is checked for readable text (WCAG AA) before it can appear.
- **Home page hero:** version A (slider and side banners), B (photo and search with shortcuts) or C (one offer as a large photo card). The offers and banners are edited in [[Admin Home Banners]].
- **Features:** switches for **Package Builder** ([[Admin Builder Rules]]), **Installation service** and **Dark mode for shoppers**.
- **Logos:** see below.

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
- The Package Builder switch is not previewed fully: builder pages still follow the live setting.

## Logos

Three logo slots, as in the design:

| Slot | Used for |
|---|---|
| **Header (light)** | Header bar on the normal look |
| **Header (dark)** | Header in dark mode and on dark headers |
| **Footer** | The footer. If empty, the dark header logo is used |

- File types: **PNG, WebP or JPEG**, up to **2 MB**, at most 4096 pixels on a side. **SVG is not accepted.**
- Logos are fitted into a 200 x 48 space. An empty slot keeps the shop's built-in logo.
- Uploaded logos are saved in the [[Admin Media Library]] (tag "logo") and travel with the draft, publish, versions and roll back like the rest of the theme.
- Not yet: the small square icon (browser tab and app icons) and the checkout header logo still use the built-in ones.
- The little preview on the screen shows colours only, not logos. Use **Preview draft** to see logos.

## Social share image

When a page is shared on Facebook, WhatsApp and similar, the shop's default share image is made automatically from the **published dark logo** on the **published palette's header colour**. Publish a new palette or logo and the image updates (within about 10 minutes). With no logo uploaded it looks as before. You do not upload this image yourself.

## What is audited

Saving and discarding a draft, publishing, rolling back, previewing and uploading a logo are recorded in the [[Admin Activity Log]]. Publish entries include the version number and your note. The preview link itself is never recorded.

## Gotchas

- Publish asks "Publish to the live shop?" and needs a note.
- A preview that shows the live look on some pages is a shop cache problem, not yours; ask the developer (see [[Dev Theme Drafts Versions and Preview]]).
- Developers: [[Dev Theme Drafts Versions and Preview]].
