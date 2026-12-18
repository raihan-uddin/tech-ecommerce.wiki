# Admin Spec Attributes

The list of specifications products can have (for example resolution, channels) and categories can filter by.

**Where:** Products, sub-item "Spec attributes".

## Who can use it

- **See the list:** `catalogue.view`.
- **Edit an attribute:** `catalogue.edit` (Owner, Manager, Developer).
- Product spec **values** are edited on each product (Specifications card) by anyone with `catalogue.edit_content` or `catalogue.edit`, see [[Admin Product Widgets]].

## What is on the screen

A table with Name, Type, Unit and whether a Bangla name exists. Types: One of a list, Several of a list, Number, Yes / no, Text. Click an attribute to edit:

- **Name** in English and Bangla, **Unit** (MP, W, TB ...).
- **On comparison pages, the better value is:** Higher, Lower, or No winner. Used by [[Admin Comparisons]] pages.
- **Options** (for list types): each has a value plus English and Bangla names. Add or remove options.

The **key** and each option **value** cannot be changed once saved, because spec CSV files and filters use them. An option that products use cannot be removed.

## What is audited

Saving an attribute (`attribute.update`).

## Gotchas

- Adding or removing a **filter on a category** is done on that category's page (the Filters card), not here.
- New attributes are added by the data import, not on this screen.
