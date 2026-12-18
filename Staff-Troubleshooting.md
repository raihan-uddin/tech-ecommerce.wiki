# Staff Troubleshooting

Find your problem, try the fix, and ask if it does not work. Do not guess on the live shop. Take a screenshot of what you see, and write down the time.

First check: is the shop itself open for customers? Open the shop address. The shop is not behind the admin door, so it keeps selling even when the admin is unreachable.

## I cannot reach the admin

| What you see | Likely cause | Fix |
|---|---|---|
| A Cloudflare page says your email is not allowed | Your email is not on the allow list, or you typed it differently | Ask the Owner to check the invite or the staff list. Type the exact address the invite went to |
| No code arrives | Spam folder, a typo, or the code expired | Look in spam. Ask for a new code. Codes expire quickly |
| Asked for a code again and again | The browser blocks Cloudflare's cookie | Allow cookies for the admin address. Try a normal window, not a private one |
| A plain **Forbidden** or 403 page, with no Cloudflare page | The request did not pass Cloudflare Access | Tell support. Do not try to work around it |
| The code works, but the admin says you are not allowed | You have no role, or your account is switched off | Ask the Owner to check your role and that your account is on |
| Everyone is locked out | A Cloudflare problem, or the allow list was emptied | Tell support at once |

## The admin says Unauthorized

Your session has ended, for example after a long time away (sessions last about 10 hours). Choosing **Log out** takes you back to the sign-in page.

1. Reload the page.
2. If it still says Unauthorized, open `https://admin.<shop domain>` again and sign in.

## Too many failed sign-ins

After 5 wrong passwords for one email in 15 minutes, sign-in is blocked for a while. Wait 15 minutes, then try again with the right password. Ask the Owner if you forgot it.

## My invite link has expired

Ask the Owner or Manager to open **Settings, Roles & staff**. In **Waiting invites**, the old invite shows **Expired**. They press **Resend**. The shop emails a new link. If you do not get it, check spam. If the shop's email connector is not set up, the Owner opens **Settings, Users**, uses **Copy invite link** and sends it to you privately.

## I see no menu, or a button is missing

Your role does not allow it. See [[Staff Roles and Permissions]]. Ask the Owner if you think you need it.

## Cloudflare sync refused

When the Owner saves the **Cloudflare Access (staff sync)** card, the admin may say Cloudflare refused it.

1. Check the account ID, the group ID and the token. Paste them again without extra spaces.
2. Check the token still exists in Cloudflare and has permission to edit Access groups.
3. If the token was leaked or deleted, make a new one and save it again.

Until the sync works, the Owner adds and removes staff emails in Cloudflare by hand. See [[Staff Inviting and Offboarding]].

## A price or stock change does not show on the shop

A change should show within about a minute.

1. Wait one minute. Reload in a private window. Prices in the cart are always current.
2. Open the product in the admin. Does it show the new value? If not, the change was not saved. Save again.
3. If the admin is right and the shop is still old after two minutes, tell support. Write down the product and the time.

## Search does not find a new product

New products can take a few minutes to appear in search. If it is still missing after 15 minutes, check that the product is **Published** and tell support.

## Order emails stopped

Customers and the shop may stop getting order emails. The orders are safe. Keep confirming COD orders by phone. Tell support. Emails that failed are tried again automatically for one day.

## An invite or reset email did not arrive

For an invite, check spam, then ask the Owner to press **Resend** or to copy the invite link. For a forgotten staff password, ask the Owner. The admin's "forgot password" link may not send an email, so the Owner can ask support to help.

## When to ask for help

- Anything about keys, passwords or access that looks wrong.
- An odd message you do not understand.
- Orders that look wrong, such as a customer who paid but has no order. Do not create a second order.

Never send passwords or keys by chat or email.
