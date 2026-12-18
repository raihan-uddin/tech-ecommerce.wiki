# Admin Roles and Staff

Invite staff, give each person one role, and switch accounts off or on. The role decides what a person can see and change everywhere in the admin.

**Where:** Settings, "Roles & staff".

## Who can use it

- **Owner** (`staff.manage`): everything on the page, any role.
- **Manager** (`staff.invite_limited`): can invite and change people only to **Sales / Showroom** or **Warehouse / Stock**, and only people who have no role or one of those two. A Manager who is tied to one location can only act inside that location.
- Nobody else sees the page.

## What is on the screen

- **Staff table:** Name, Email, Role, Account on (On or Off), and Actions. The screen lists what each role **Can** and **Can't** do.
- **Invite staff:** email and role. The invite **emails the accept link** to the person (this needs the email connector to be set up and live, see [[Admin Integrations]]). **Resend** emails it again. If email is not set up, use Medusa's Settings, Users, Invite, then the row menu, **Copy invite link**, and send the link yourself. The person gets the chosen role when they accept; check it afterwards. If the **Cloudflare Access (staff sync)** connector is saved, inviting also lets the email through the sign-in gate automatically. Nobody can be invited as Owner (invite, then the Owner changes the role). Sales / Showroom and Warehouse / Stock can be given a **location** (a showroom or warehouse added under Settings, Locations); the Owner can choose "All locations".
- **Change role:** one role per person. The last active Owner cannot lose the Owner role.
- **Switch off / Switch on** (Owner only): switching off signs the person out at once and they cannot use the admin until switched on again. With the Cloudflare Access sync, switching off, deleting an account or cancelling an invite also removes the email from the gate (only emails the sync added itself).
- **Waiting invites:** people who have not accepted yet, with the **role** each invite will give, Expired marks, **Resend** and **Cancel invite**.

### Default roles

| Role | In short |
|---|---|
| Owner | Full control, including staff, cost prices and refunds. |
| Manager | Runs the shop day to day: catalogue, prices, orders, content. Cannot change settings or roles. |
| Order manager | Orders from confirmation to delivery, and customer requests. |
| Sales / Showroom | Showroom and phone customers; creates and confirms orders; never sees cost prices. |
| Warehouse / Stock | Stock counts, packing and shipping. |
| Accounts | Sees orders, prices, cost and margin for bookkeeping; changes nothing. |
| Content & SEO | Writes and publishes product copy, pages, SEO and banners. |
| Writer | Writes product text and drafts; cannot publish. |
| Support (read-only) | Looks things up to answer questions. |
| Developer / our support | Technical support; **switched off by default** until the Owner turns it on for a support session. |

## What is audited

Invites, role changes and account switch on/off (`staff.invite`, `role.change`, user changes) appear in the [[Admin Activity Log]].

## Gotchas

- **Log out** returns you to the sign-in page.
- If the Cloudflare Access connector is set up, staff emails are kept in step with the sign-in gate automatically (see [[Admin Integrations]]).
- Permissions are checked on the server, so hiding a menu link is a convenience only.
