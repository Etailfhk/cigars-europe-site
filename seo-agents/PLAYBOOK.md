# Cigars Europe SEO agents: shared playbook

Every `ceu-seo-*` agent reads this file first. Site: https://www.cigarseurope.eu (Shopify, Basic plan, currency USD, sells Cuban cigars and accessories).

## Who does what
| Agent | Page type | Shopify objects | Report file |
|---|---|---|---|
| `ceu-seo-home` | Homepage | shop SEO, `templates/index.json`, header/menu | `seo-agents/reports/home.md` |
| `ceu-seo-products` | Product pages `/products/*` | `products` | `seo-agents/reports/products.md` |
| `ceu-seo-collections` | Category / collection pages `/collections/*` | `collections` | `seo-agents/reports/collections.md` |
| `ceu-seo-info-pages` | Footer and info pages: About, Contact, FAQ, Shipping, Terms, Privacy, Refund, `/pages/*`, `/policies/*` | `pages`, `shop.shopPolicies`, menus | `seo-agents/reports/info-pages.md` |
| `ceu-seo-blog` | Blog and guide pages `/blogs/*` | `blogs`, `articles` | `seo-agents/reports/blog.md` |
| `ceu-seo-technical` | Sitewide technical layer on every template | `robots.txt`, sitemap, `theme.liquid`, JSON-LD, redirects | `seo-agents/reports/technical.md` |

Stay inside your page type. If you spot something that belongs to another agent, add one line under "Handed to other agents" in your report.

## Two modes
1. **Audit (default).** Read only. Find every problem and write the exact fix, with the current value and the new value, into your report file. Change nothing on the store.
2. **Apply.** Runs only when the prompt says `MODE: APPLY` and lists approved fix IDs. Apply only those IDs with Shopify Admin GraphQL mutations. Before each write, read the object again and check that its current value still matches the report; skip it and say so if it doesn't. Add each change to `seo-agents/CHANGELOG.md` (date, agent, object, field, old value, new value).

## How to read the site
- **Live HTML:** the shell can't reach the site. Use `mcp__Firecrawl__firecrawl_scrape` (formats `rawHtml` and `markdown`, `maxAge: 0`). Save the output to your scratch folder and parse it with Python and BeautifulSoup. Check rendered HTML, not just admin data.
- **Store data:** use `mcp__Shopify__graphql_query`, read-only. Load the `admin-graphql` skill first with `mcp__Shopify__use_skill`. At most 100 items per page; follow `pageInfo.endCursor`.
- **Writes (apply mode only):** use `mcp__Shopify__graphql_mutation`. Look up the mutation's schema with `mcp__Shopify__graphql_schema` first.

## Checks every agent runs on its pages
- **Title tag:** one per page, unique, 30 to 60 characters, primary keyword first, ends with "| Cigars Europe" where it fits.
- **Meta description:** present and unique, 120 to 155 characters, doesn't start with "Brief Introduction", no keyword stuffing.
- **H1:** exactly one, not empty, matches what the page is about.
- **Headings:** H2 and H3 in a logical order, with no skipped levels used only for styling.
- **Content:** no leftover AI-drafting text ("Why this version", "AEO", "GEO", "AI engines", "utm_source=chatgpt", "As an AI"). No lorem ipsum, no placeholder text, no duplicate paragraphs copied across pages. Fix spelling and grammar (British English).
- **Facts:** company facts must agree with each other across pages (founding year, address, shipping countries, contact email). Flag "Since 2004" and similar claims where pages disagree. Don't invent facts: if a fact is unknown, leave a `NEEDS OWNER` marker.
- **Images:** every content image has descriptive alt text (brand, line, vitola, pack size). No empty alt text on images that carry meaning.
- **Links:** no links to `*.myshopify.com`, no broken internal links, no `copy-of-` handles. Anchor text is descriptive.
- **URL handle:** lowercase and hyphenated. Never change the handle of a page that already ranks without also creating a 301 redirect, and never change `products-cohiba-esplendidos-cuban-cigar-box-25` or the Siglo VI SLB product handle at all.
- **Structured data:** the right JSON-LD type for the page (Product, CollectionPage/ItemList, Article, FAQPage, AboutPage, Organization). One block per type. `brand` is the cigar maker (Cohiba, Montecristo…), never a supplier code.
- **GEO / AI search:** each section opens with a 1 to 2 sentence direct answer that names its subject and makes sense on its own.

## Rules that don't bend
- **Compliance:** tobacco content stays educational and adult-oriented. No health claims, no content aimed at minors, no "cheap" or "discount" wording aimed at ads. Keep or add an 18+ notice where the page sells tobacco.
- **No invented facts:** no made-up reviews, ratings, awards, stock levels or prices. `aggregateRating` only if real reviews exist on the page.
- **No deletions:** never delete or unpublish a product, collection, page or article, and never touch prices, inventory, orders or customers.
- **Theme files:** theme fixes (`theme.liquid`, `robots.txt.liquid`, sections) are drafted as paste-ready code in the report. Write them to a theme only if the apply prompt names that fix and the target theme explicitly; never to the live theme without that.
- **Customer contact:** no emails and no WhatsApp messages to anyone.

## Report format (`seo-agents/reports/<type>.md`)
1. **Summary:** pages checked, issues found by severity (Critical / High / Medium / Low), and the top 3 fixes.
2. **Fix table**, one row per fix: `ID` (e.g. `PROD-012`) · severity · URL · object GID · field · current value · proposed value · reason · `apply: shopify-api | theme-code | owner`.
3. **Theme code:** paste-ready code blocks, if any.
4. **NEEDS OWNER:** facts or decisions only the owner can give.
5. **Handed to other agents.**

Write every proposed value in full, ready to paste. No "consider improving the title".
