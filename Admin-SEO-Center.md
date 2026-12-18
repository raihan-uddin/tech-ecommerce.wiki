# Admin SEO Center

One screen for how the shop appears in search engines: page titles, problems to fix, sitemaps, IndexNow, product feeds, crawler switches and (when connected) Search Console numbers.

**Where:** Main menu, "SEO Center".

## Who can use it

- **See the page:** `content.view` (Owner, Manager, Content & SEO, Writer, Support (read-only), Developer).
- **Change or run things:** `content.publish` (Owner, Manager, Content & SEO, Developer). Saving verification codes, robots switches and templates also works with `settings.edit` (Owner, Developer), because these go live on the shop at once.
- The **Indexing** table also needs `catalogue.view`.

## Sections

- **Top row of numbers:** Indexed pages, Average position, Clicks (28 days), Pages with issues, AI citations (Bing). These stay blank until Search Console and Bing are connected (see [[Admin Integrations]]).
- **Title and meta templates:** the search-result title and description for each page type (product, category, brand in a category, brand page, price list, home). Leave a field empty to use the built-in text. "| shop name" is added to titles automatically. A preview shows how it will look and warns when text is long. A product or category that has its **own SEO text** keeps it; the page shows how many do. Saved templates go live within a minute.
- **Issues:** a nightly report (about 03:45 Dhaka time) listing pages that need a fix, with High / Medium / Low impact: hidden from Google by mistake, duplicate title, featured product with a short intro, discontinued without a successor, missing meta description, out of stock more than 60 days, images without alt text. **Run now** runs it immediately. Open a row to fix that page.
- **Redirects card:** links to [[Admin Redirects]].
- **Crawling and indexing:** **Count URLs** reads the shop's own sitemap files and shows English and Bangla counts. Search, cart, checkout, account and filtered lists are kept out of search engines.
- **IndexNow:** tells Bing and other engines when product or category pages change. **Submit all pages** is for launch day or after a big catalogue change. It is off if the installation has no IndexNow key or is not the live shop. Google uses sitemaps instead.
- **Crawlers (robots.txt):** switches for search and AI-answer crawlers (Googlebot, Bingbot, ChatGPT and Perplexity and Claude search bots) and for AI-training crawlers. Blocking a search crawler takes the shop out of that service, so you are asked to confirm. Changes are live in robots.txt at once.
- **Search engines:** verification codes for Search Console and Bing, plus status notes for Google Merchant Center and Business Profile. Paste the whole meta tag or just its code. Codes are added to the live shop only, never to test sites.
- **Search metrics:** last 28 days from Search Console, refreshed nightly at 04:00 Dhaka time or with **Refresh**. You can keep up to 50 keywords to track and optional showroom Business Profile locations (nothing is sent to Google).
- **Product feeds:** counts for the Google and Meta feeds and why products are left out (no photo, hidden from Google, call for price, no price, and so on). Read only; nothing is submitted from here.
- **Indexing:** a searchable table of products, with the reason each is in or hidden from search.

## What is audited

Sitemap count, issues run, search metrics refresh and settings, IndexNow "submit all", and every saved setting (verification, robots, templates).

## Gotchas

- Hidden-by-default rules: products without a photo or without approved shop text, drafts, and products with "Hide from Google" are not indexed. Fix the reason on the product.
- Cloudflare may also block AI crawlers before robots.txt; its setting must match. Ask the developer to check.
- Product-level SEO fields are on the product page, see [[Admin Product Widgets]].
