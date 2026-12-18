# SEO Center for Staff

SEO means being found on Google and Bing. The **SEO Center** in the admin shows what the shop hides from search, what needs a fix, and how search is doing.

Roles: Owner, Manager, Content & SEO, Writer, Support and Developer can view. Owner, Manager, Content & SEO and Developer can run actions.

## What to fix first: photos

Product pages are hidden from search when they have **no photo**, when the shop's own text is **not approved**, or when **Hide from Google** is on. Products without a photo are also left out of the Google and Meta product feeds. Photos are the biggest gap.

1. Open **SEO Center** and the **Hidden from search** tab.
2. Work through the reasons: **No photo**, **Own text not approved**, **Text not checked**, **Hidden by staff**, **Draft**.
3. Start with the best sellers.
4. Add photos (see [[Products and Prices]]). The product becomes indexable on its own.
5. Use **Products overview** to find products with no description, no SEO text or no photo.

Search results, cart, checkout and account pages are always hidden. Bangla product pages stay hidden until the product text is translated.

## The issues report

The shop checks itself every night and saves a list of pages that need a fix. Examples: missing description, duplicate title, image without alt text, discontinued without a successor.

- Press **Run now** to check again straight away.
- If the last run did not finish, run it again.
- The list you see is from the last finished report.

## IndexNow and sitemaps

- **IndexNow** tells Bing and other search engines when a page changes. Google uses the sitemaps instead. It runs on the live shop only. Pages hidden from search are never sent.
- **Submit all pages** sends every page once. Use it on launch day. It can be used once an hour at most.
- The two sitemaps are `sitemap.xml` and `sitemaps/bn.xml`. Submit them once in Google Search Console. **Count URLs** shows how many pages each holds.
- **Redirects** has its own page. Add a redirect when a page moves.

## Product feeds

The shop publishes a Google feed and a Meta feed. The SEO Center shows how many products are listed and which are **left out**, and why. Common reasons are no photo, no price, and several variants. The screen reads the counts only. It sends nothing to Google or Meta.

Delivery fees must be set, or the Google feed leaves shipping out.

## Search metrics and Search Console

The **Search metrics** section shows clicks, impressions, average position and top queries for the last 28 days. It refreshes by itself every morning. **Refresh** updates it now, but not more than once in 5 minutes.

To connect Google Search Console:

1. The owner of the Search Console property adds a **read-only service account** as a user.
2. The Owner or support pastes the account's JSON key under **Settings, Business & legal, Integrations**.

The shop only reads. It cannot change anything in Search Console. Until it is connected, the metrics stay blank and show **Not connected**. Business Profile shows **Awaiting Google API access**.

## Weekly check

Once a week, 20 to 30 minutes:

1. In Search Console, check both sitemaps and the page indexing report.
2. In the SEO Center, note **In search** and **Hidden from search**.
3. Fix the top reasons, best sellers first.
4. Look at the issues report and clear what you can.

Call support for server errors, pages blocked by mistake, a manual action from Google, or IndexNow refused on the live shop.

Related: [[Products and Prices]], [[Staff Roles and Permissions]].
