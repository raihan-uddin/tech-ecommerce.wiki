# Staff Inviting and Offboarding

Staff are managed in **Settings, Roles & staff**. Only people with the right to manage staff see it: the Owner, and the Manager for a limited set of roles.

## How to invite someone

1. Go to **Settings, Roles & staff**.
2. Press **Invite staff**.
3. Type the person's own email address. Use a personal address, never a shared mailbox.
4. Pick one **role**. The screen shows what that role can and can't do.
5. For **Sales / Showroom** and **Warehouse / Stock**, also pick the showroom or warehouse. If the list is empty, add the location under **Settings, Locations** first.
6. Press **Send invite**.

The person must then follow the steps in [[Staff Getting Started]].

Rules:

- **Nobody can be invited as Owner.** Invite the person with another role. After they accept, the Owner changes the role.
- The Owner can invite any other role.
- A Manager can invite only Sales / Showroom and Warehouse / Stock.
- An email that already has a staff account is refused.

## What the invite does

- The shop **emails the accept link** to the person. It sends it again when you press **Resend**. This needs the shop's email connector to be set up.
- If the email connector is not set up, no email goes out. Instead, open **Settings, Users**, find the invite and use **Copy invite link**. Send the link to the person yourself, privately.
- The role you picked is stored by the shop. The person gets it when they accept.
- After they accept, check the role in the staff list.
- Every invite is written in the Activity log.

## How to resend or cancel an invite

Open **Settings, Roles & staff**. Invites that nobody has accepted are listed under **Waiting invites**. Each shows the email, the role and the end date. An old one shows **Expired**.

- Press **Resend** to email the link again.
- Press **Cancel invite** to stop it.

## How to change a role

1. Find the person in the staff list.
2. Open the row menu and choose **Change role**.
3. Pick the new role and save.

One person has one role.

## Automatic Cloudflare Access sync

The admin address sits behind Cloudflare Access. Staff must be on its allow list before they can even see the sign-in page. The shop can keep that list up to date by itself.

When the sync is set up:

- Active staff and people with a waiting invite are let in.
- Switching an account off, deleting it or cancelling an invite takes the email out again.
- A nightly job (04:15 Dhaka time) removes invites that expired.

Safety rules of the sync:

- It removes only the emails it added itself.
- Emails added by hand in Cloudflare, such as the owner's own, stay as they are.
- It never empties the group.
- Each run is written in the Activity log, with counts only.

The Owner or support sets this up once, in **Settings, Business & legal, Integrations, Cloudflare Access (staff sync)**. It needs three values from the shop's Cloudflare account. Never share them in chat or email. After saving, the admin says whether the staff emails are in step or whether Cloudflare refused.

If the sync is not set up, the Owner adds and removes emails in Cloudflare by hand.

## How to switch an account off

Do this **the same day** someone leaves, or when you must stop access at once.

1. Open **Settings, Roles & staff**.
2. Open the row menu for the person.
3. Choose **Switch off** and confirm.

The person is signed out at once. The account stays, with its history, and can be switched on again. With the sync on, their email also leaves Cloudflare Access.

Also:

- The last active Owner cannot be switched off.
- If the person had other access (server, code, Cloudflare), tell support so keys can be changed.
- The Developer role (our support) stays off. The Owner switches it on for a support session and off again afterwards.

See also [[Staff Roles and Permissions]] and [[Staff Troubleshooting]].
