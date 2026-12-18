# Admin Redirects

Send an old page address to a new one, or mark a removed page as gone for good. Also shows pages visitors could not find.

**Where:** Main menu, "Redirects".

## Who can use it

- **See:** `content.view` (Owner, Manager, Content & SEO, Writer, Support (read-only), Developer).
- **Add, import, delete, create from a missing page, hide a missing page:** `content.publish` (Owner, Manager, Content & SEO, Developer).

## What is on the screen

- **Add redirect:** Old path (starts with `/`, no domain), What happens (**Moved to a new page (301)** or **Gone for good (410)**), and New path (not needed for 410). The same rule also covers the Bangla address (`/bn/...`).
- **Search redirects** and a table: Old path, Type, New path, with a delete button.
- **Import from a CSV file:** one line per redirect: old path, new path, type. Leave the type out for 301. For a gone page write `410` and leave the new path empty, for example `/removed-page,,410`. At most 2000 lines. **Check the file** previews (nothing saved); **Import the good lines** saves. Refused lines are listed with their line number.
- **Pages visitors could not find:** addresses that showed "page not found" in the recent past (90 days), most asked first, with how often, the last time, where visitors came from, and a **suggested page** (closest category or product by name). **Create 301** makes the redirect (check the suggestion first); **Hide** removes the entry from the list. Only the address and the linking site are kept, nothing about the visitor.

## What is audited

Create, update and delete of a redirect, import lines, and hiding a missing page (`redirect.create`, `redirect.update`, `redirect.delete`, `redirect.not_found.dismiss`).

## Gotchas

- A change reaches the shop within about a minute.
- Deleting a redirect makes the old address show "page not found" again.
- Deleting a brand page on a category sends its address to that category; you can change where it goes here.
