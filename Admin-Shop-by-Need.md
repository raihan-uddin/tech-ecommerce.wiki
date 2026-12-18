# Admin Shop by Need

The "Shop by need" tiles on the home page. Each tile opens a category.

**Where:** Main menu, "Shop by need".

## Who can use it

- **See:** `content.view` or `settings.view`.
- **Save:** `content.publish` or `settings.edit` (Owner, Manager, Content & SEO, Developer).

## What is on the screen

- A list of up to **5 tiles**, in order. Each tile has a **category** (required), a **title** and a **short line**, each in English and Bangla (title English is required), and an optional icon.
- **Add a tile**, **Move up / Move down**, **Remove**.
- **Edit these tiles** starts from the shop's built-in tiles (the page lists them). **Reset to defaults** goes back to the built-in tiles.
- A saved list with **no tiles** hides the whole section on the home page.

The tile's photo always comes from its category (a product photo), so choose the category that shows what the tile is about.

## What is audited

Saving (`settings.shop_by_need.update`).

## Gotchas

- A save shows on the shop within about a minute.
- A tile whose category does not exist is refused when saving.
