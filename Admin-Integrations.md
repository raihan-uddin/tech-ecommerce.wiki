# Admin Integrations

The connectors that link the shop to outside services. They are managed in **Settings, Business & legal, Integrations tab** (see [[Admin Business and Legal]]).

## Who can use it

- **See status and masked values:** `integrations.keys.view_status` (Owner, Manager, Accounts, Developer).
- **Enter or change keys:** `integrations.keys.edit` (Owner, Developer).

## How every connector behaves

- Each card shows a badge: **Connected** (every required field has a value) or **Not set up**.
- **Secret fields** (keys, passwords, tokens) are stored **encrypted** and are **never shown again**. After saving you see only a mask (for long secrets the last four characters, otherwise just dots). Leave a secret box **blank to keep** the stored value; type a new one to replace it.
- A blank ordinary (non-secret) field clears it. Fields with a fixed list of choices show a drop-down.
- Press **Save <name>**. A save is checked field by field and refused with a message if a value is wrong. It is audited with the **names** of the fields changed, never the values.
- A changed key clears the previous "last test" result.

## The connectors

| Connector | What it is for | Fields |
|---|---|---|
| **Transactional email (Brevo)** | Sends order and account emails. | Provider (Brevo), **Mode** (sandbox: checked but nothing delivered; live: real mail), API key (secret), sender email, sender name, optional reply-to. |
| **Google Analytics 4** | Visitor statistics. | Measurement ID (`G-XXXXXXXXXX`). It is not secret; the storefront reads it. Saving refreshes the shop's settings. |
| **Google Search Console** | Feeds the numbers in [[Admin SEO Center]]. | Service account JSON key (secret): add its email as a read-only user on the property first; optional Property (`https://shop/` or `sc-domain:shop`, empty uses the shop address). |
| **Bing Webmaster Tools** | Bing API access. | API key (secret). The SEO Center does not call Bing for numbers today. |
| **Cloudflare Access (staff sync)** | Lets invited staff through the sign-in gate to the admin automatically. | Cloudflare account ID, Access group ID, API token (secret, needs only "Access: Organizations, Identity Providers, and Groups: Write"). |
| **SSLCOMMERZ** (cards, mobile, net banking) | Online payment. | "Show at checkout" on/off, Mode (sandbox or live), Store ID, Store password (secret). |
| **bKash** (tokenised checkout) | Online payment. | On/off, Mode, Username, Password (secret), App key (secret), App secret (secret). |
| **Pathao Courier** | Book parcels and get tracking from the order page. | Mode (off, sandbox, live), Client ID, Client secret (secret), merchant login email, merchant password (secret), Pathao store ID, optional parcel weight in kg (0.5 to 10). |
| **Steadfast Courier** | Same, for Steadfast. | Mode (off or live), API key (secret), Secret key (secret). Steadfast has no test mode: live books real parcels. |

## What saving does

- **Email:** order emails use the saved sender. In sandbox mode nothing is delivered.
- **Payments:** a method appears at checkout only when its switch is **on** and every required key is saved. Payment rules and fees are set in the Payments tab. Saving refreshes the shop's payment display.
- **Couriers:** until every required field is saved and the mode is not "off", staff book on the courier's own website and paste the tracking number on the order. That manual way stays available afterwards.
- **Cloudflare Access sync:** saving runs a sync straight away and tells you whether Cloudflare accepted it ("Staff emails are in step", or an error to check the IDs and token permission). After that the group is kept in step when staff are invited, accept, are switched off or removed, and once a night. It only ever removes emails it added itself, so addresses added by hand (such as the owner's own login) are left alone, and the group is never emptied.
- **GA4:** saving refreshes the shop's settings so the storefront picks up the new Measurement ID. **Search Console:** the saved key is used at the next metrics refresh.

## Gotchas

- Never share keys in chat or email. Enter them only here.
- Use **sandbox** first for email, payments and Pathao, then switch to live.
- Gateway and courier keys are never stored in the code or in files.
