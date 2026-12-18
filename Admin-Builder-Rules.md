# Admin Builder Rules

The numbers and products the CCTV Package Builder uses to size recording storage, power, cable and installation. This is a custom screen.

**Where:** Main menu, "Builder rules".

## Who can use it

- **See:** `settings.view` (Owner, Manager, Accounts, Developer). The product pickers also need `catalogue.view`.
- **Save:** `settings.edit` (Owner, Developer).

## What is on the screen

A banner says whether the **customer builder is on or off**. The rules can be set up before it is switched on; a note explains that. (The switch itself is in [[Admin Theme and Layout]], Features, "Package Builder".) If nothing was ever saved, the page shows starting values to check, then save.

Sections:
- **Recording storage:** megabits per second for each camera resolution (you can add or remove a resolution), "Motion recording lasts ... times longer", and days of recording wanted. Recording days shown to customers are estimates.
- **Power over the network cable (PoE):** watts per camera and a spare percentage kept free.
- **Cable per camera:** metres assumed per camera, by place (Home, Shop, Office, Factory, Warehouse, Other). The customer can change it.
- **Recorder matching:** suggest the next channel size when all channels are used; prefer the same brand.
- **Accessories the builder adds:** pick the product for the video balun, 12 V power adapter, Cat6 cable (per metre), coaxial cable (per metre) and conduit pipe (per metre). A product that is not set shows a warning in the package instead of being added. Also choose whether the balun product is sold as one unit (2 per camera) or a pair (1 per camera).
- **Installation pricing:** **By price bands** (price depends on the value of the parts, with a band list; above the last band the customer gets a site-survey quote) or **Confirmed by phone** (no installation price is shown; the total is parts only). The bands are kept but not used in phone mode. Also an **extra per camera above 15 ft**.
- **Site survey:** Off, Free, or Paid (with a fee, a whole amount above 0).

Outside Dhaka, travel is not priced; the quote says it is quoted separately.

## What is audited

Saving is a settings change (`settings.builder.update`).

## Gotchas

- A save applies to new builds only.
- The example installation bands are placeholders; set real values before relying on them.
