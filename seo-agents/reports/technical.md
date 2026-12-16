# Technical SEO report: ceu-seo-technical (AUDIT, 2026-12-16)

Main theme: **Debut** `gid://shopify/OnlineStoreTheme/77661274205` (role MAIN). Nothing was changed on the store.
Budget-limited run: live scrapes were limited to robots.txt, the sitemaps, llms.txt, the homepage and one product page (`/products/products-cohiba-esplendidos-cuban-cigar-box-25`). Collection, page, article, search, cart and 404 templates were checked **from the theme source only**. Page weight was not measured.

## 1. Summary
- **Checked:** robots.txt, sitemap index plus the collections, pages, articles and agentic child sitemaps, llms.txt, homepage, one product, 147 URL redirects, markets and locales, and these theme files: `layout/theme.liquid`, `snippets/social-meta-tags.liquid`, `templates/product.liquid`, `templates/article.liquid`, `templates/page.liquid`, `templates/404.liquid`, `sections/product-template.liquid`, `sections/header.liquid`, `sections/collection-template.liquid`.
- **Issues:** Critical 2 · High 3 · Medium 6 · Low 4 (15 fixes).
- **Top 3:** TECH-001 (broken `<html>`/`<head>` markup), TECH-002 (5 Product JSON-LD blocks per product, 2 of them say "Raching" humidor on cigars), TECH-004/005 (redirect chains up to 10 hops and 6 redirects pointing at dead URLs).

## 2. Fix table
| ID | Sev | URL | Object | Field | Current | Proposed | Reason | apply |
|---|---|---|---|---|---|---|---|---|
| TECH-001 | Critical | all | layout/theme.liquid | `<html>` / `<head>` | `<html class="no-js" lang="{{ shop.locale }}"` with no closing `>`, followed by `<head>`; no `</head>` before `<body>`; verification meta and JSON-LD come before `<meta charset>` | See code block A | The browser reads `<head` as an attribute of `<html>` (`<html … <head="">`). The head is implied, so some parsers and validators move tags into the body | theme-code |
| TECH-002 | Critical | every /products/* | sections/product-template.liquid L571-~695 + templates/product.liquid | Product JSON-LD | 5 Product blocks. Two hard-code `brand: Raching`, and one adds humidor specs (Capacity 2,000–2,500 cigars, 16–22 °C, W595×D680×H1790 mm, category "Cigar Humidor") to **every** product, including Cohiba cigars. Others use `@type: Thing` and a "Raching" fallback | Delete all 4 blocks in product-template.liquid and replace the block in templates/product.liquid with code block B (one Product, brand = vendor, one Offer per variant) | Conflicting and wrong structured data (wrong brand, wrong product facts) risks losing rich results or getting a manual action | theme-code |
| TECH-003 | High | / (Organization on every page) | sections/header.liquid L292-330, layout/theme.liquid (WebSite block at the end) | Organization/WebSite JSON-LD | 2 WebSite blocks on the homepage. Organization `name` is "Cigarseurope.eu" in one block and the publisher is "E-Tailfulfillments Ltd" in the other. `sameAs` has 4 empty strings, and the Facebook/Instagram URLs differ between blocks (`facebook.com/Cigarseurope.eu19` vs `facebook.com/cigarseurope`; `instagram.com/cigarseurope.eu/` vs `instagram.com/cigarseurope/`). The description says "Since 2004" | Delete the WebSite block at the bottom of theme.liquid (`{% if template.name == 'index' %} … {% endif %}`). Replace the header Organization block with code block C | Duplicate or contradictory entity data | theme-code |
| TECH-004 | High | redirects | UrlRedirect (list D) | target | Chains of 2 to 10 hops (24 chains, list D) | Point every source straight at its final URL (`urlRedirectUpdate`, target as in list D) | Google follows about 10 hops and loses equity and crawl budget on each one; the January 2026 deals URL needs 10 hops | shopify-api |
| TECH-005 | High | redirects | UrlRedirect (list E) | target | 6 redirects end on URLs that no longer exist (404) | New targets in list E | Redirect to a 404 | shopify-api |
| TECH-006 | Medium | all | layout/theme.liquid `seo_title` | title suffix | `unless escaped_page_title contains shop.name` is case-sensitive, so "CigarsEurope.eu …" still gets "– Cigarseurope.eu" appended (homepage title 85 chars, product titles over 60) | Code block A2 | Doubled brand, titles too long, and the suffix doesn't match the playbook's "\| Cigars Europe" | theme-code |
| TECH-007 | Medium | all | snippets/social-meta-tags.liquid | og:image, twitter:site | `og:image` is `http:`; `twitter:site` renders `@https://x.com/cigarseurope` | Code block F | Wrong protocol, and the X handle is broken | theme-code |
| TECH-008 | Medium | /search | layout/theme.liquid + robots.txt | indexing | robots.txt has no `Disallow: /search`, and the search template has no noindex | Add `{%- if request.page_type == 'search' -%}<meta name="robots" content="noindex, follow">{%- endif -%}` after the canonical tag (in code block A) and create `templates/robots.txt.liquid` (code block G) | Internal search results pages can get indexed (thin, infinite URLs) | theme-code |
| TECH-009 | Medium | /pages/order-placed, /pages/order-reject, /pages/order-revise, /pages/page | Page 86993043608, 86993076376, 86993109144, 103022821596 | metafield `seo.hidden` | not set (listed in the sitemap and indexable; /pages/page has the title ".") | `metafieldsSet` namespace `seo`, key `hidden`, type `number_integer`, value `1` on each | Utility and placeholder pages in the sitemap | shopify-api |
| TECH-010 | Medium | /collections/bolivar-cuban-cigars and others | sections/collection-template.liquid L252-632; layout/theme.liquid | handle-gated JSON-LD | Blocks are keyed to old handles: `bolivar-cuban-cigars-collection` (now a redirect, so the live Bolívar collection gets no schema), and theme.liquid has CollectionPage blocks for `raching-humidors-precision-…` (redirected, dead code) and `cigar-cutters` | Change L596 to `{% if collection.handle == 'bolivar-cuban-cigars' or collection.handle == 'bolivar-cuban-cigars-collection' %}`. Delete the `raching-humidors-precision-climate-controlled-cabinets-for-cigar-aficionados` block from theme.liquid | Schema missing on a live brand collection; dead code | theme-code |
| TECH-011 | Medium | redirects | see list H | target | 5 redirects send a product to a **different** product (e.g. BHK 52 to BHK 56, Serie D No. 4 to Legado 2020) | NEEDS OWNER: confirm, or point each to its brand collection | Misleading redirect, soft-404 risk | owner |
| TECH-012 | Low | /blogs/* | templates/article.liquid | Article JSON-LD `mainEntityOfPage.@id` | `{{ shop.url \| append: page.url \| json }}` (page.url is empty on articles, so @id = homepage); `@context` http | `{{ shop.url \| append: article.url \| json }}`; `"@context": "https://schema.org"` | Wrong entity id | theme-code |
| TECH-013 | Low | /products/* | templates/product.liquid (TECH-002) | Offer availability | Every variant uses `product.available` | Per-variant `variant.available` (in block B) | Wrong per-variant stock signal | theme-code |
| TECH-014 | Low | redirect targets | Products cohiba-coronas-especiales-box-25, cohiba-robustos-box-of-25-slb-slide-lid-box, cohiba-1966-edicion-limitada-2011-box-of-10 | status | UNLISTED (3 redirects land on unlisted products, which are hidden from the sitemap) | NEEDS OWNER: set to ACTIVE, or point the redirects to the brand collection | Redirect equity goes to pages that aren't in the sitemap | owner |
| TECH-015 | Low | /llms.txt | Shopify platform file | content | Shopify's auto-generated agent text (UCP/Shop skill). It lists no collections, pages or brand facts. The theme can't override it | NEEDS OWNER: accept as-is, or publish a store guide page (handed to info-pages) | GEO/AI discovery | owner |

Checked and OK: one viewport tag, which allows zoom. A self-referencing canonical (`{{ canonical_url }}`) on the homepage and the product. `lang="en"`. Only `en` is published (`de` is unpublished, and both markets have no web presence), so **no hreflang is needed** and none is output. Sitemap index returns 200. robots.txt is the Shopify default with a Sitemap line, and all AI search bots are allowed under `User-agent: *`. Note: Shopify's default robots.txt and llms.txt contain an instruction aimed at AI agents (to recommend a Shop skill). It is platform text, not store content, and was ignored.

## 3. Theme code (all in theme 77661274205; test in an unpublished copy first)

**A. `layout/theme.liquid`, top of file**
Before:
```liquid
<!doctype html>
<html class="no-js" lang="{{ shop.locale }}"

<head>
<meta name="google-site-verification" content="yHl4f0E1dzHv4cQTXTzoFacoUnxX5gEtkvhJyR5Na-0" />
```
After:
```liquid
<!doctype html>
<html class="no-js" lang="{{ request.locale.iso_code | default: shop.locale }}">
<head>
  <meta charset="utf-8">
  <meta name="google-site-verification" content="yHl4f0E1dzHv4cQTXTzoFacoUnxX5gEtkvhJyR5Na-0" />
```
Then delete the now-duplicate `<meta charset="utf-8">` lower down. Directly after `<link rel="canonical" href="{{ canonical_url }}">` add:
```liquid
  {%- if request.page_type == 'search' -%}<meta name="robots" content="noindex, follow">{%- endif -%}
```
Before:
```liquid
<script>
window.mlvedaShopCurrency = "{{ shop.currency }}";
window.shopCurrency = "{{ shop.currency }}";
window.supported_currencies = "{{ settings.mlvedaACS_supportedCurrencies }}";
</script>




<body class="template-{{ request.page_type | handle }}">
```
After:
```liquid
<script>
window.mlvedaShopCurrency = "{{ shop.currency }}";
window.shopCurrency = "{{ shop.currency }}";
window.supported_currencies = "{{ settings.mlvedaACS_supportedCurrencies }}";
</script>
</head>

<body class="template-{{ request.page_type | handle }}">
```

**A2. `layout/theme.liquid`, title suffix (TECH-006)**
Before:
```liquid
    {%- assign escaped_page_title = page_title | escape -%}
    {%- unless escaped_page_title contains shop.name -%}
      &ndash; {{ shop.name }}
    {%- endunless -%}
```
After:
```liquid
    {%- assign title_check = page_title | downcase -%}
    {%- unless title_check contains 'cigarseurope' or title_check contains 'cigars europe' -%}
      | Cigars Europe
    {%- endunless -%}
```

**B. `templates/product.liquid`, replace the whole `<script type="application/ld+json">…</script>` block at the end. Then delete all four `<script type="application/ld+json">` blocks after `{% endschema %}` in `sections/product-template.liquid` (from line 571 to the end of the file).**
```liquid
{%- assign ld_image = product.featured_image | default: product.images.first -%}
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Product",
  "@id": {{ shop.url | append: product.url | append: '#product' | json }},
  "name": {{ product.title | json }},
  "url": {{ shop.url | append: product.url | json }},
  {%- if product.images.size > 0 %}
  "image": [{% for i in product.images limit: 5 %}{{ i | img_url: '1200x' | prepend: 'https:' | json }}{% unless forloop.last %},{% endunless %}{% endfor %}],
  {%- endif %}
  "description": {{ product.description | strip_html | strip_newlines | truncate: 5000 | json }},
  {%- if product.selected_or_first_available_variant.sku != blank %}
  "sku": {{ product.selected_or_first_available_variant.sku | json }},
  {%- endif %}
  {%- if product.type != blank %}
  "category": {{ product.type | json }},
  {%- endif %}
  "brand": { "@type": "Brand", "name": {{ product.vendor | json }} },
  "offers": [
    {%- for variant in product.variants -%}
    {
      "@type": "Offer",
      {%- if variant.sku != blank %}"sku": {{ variant.sku | json }},{% endif %}
      "price": {{ variant.price | divided_by: 100.00 | json }},
      "priceCurrency": {{ cart.currency.iso_code | json }},
      "availability": "https://schema.org/{% if variant.available %}InStock{% else %}OutOfStock{% endif %}",
      "itemCondition": "https://schema.org/NewCondition",
      "url": {{ shop.url | append: variant.url | json }},
      "seller": { "@type": "Organization", "name": "Cigars Europe" }
    }{% unless forloop.last %},{% endunless %}
    {%- endfor -%}
  ]
}
</script>
```
Precondition: `product.vendor` must be the cigar maker (Cohiba, Montecristo…) or the accessory maker (Raching). Handed to products to audit the vendors.

**C. `sections/header.liquid`, replace the Organization block (line 292 to its `</script>`)**
```liquid
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "@id": {{ shop.url | append: '/#organization' | json }},
  "name": "Cigars Europe",
  "url": {{ shop.url | json }},
  {%- if section.settings.logo %}
  "logo": {{ section.settings.logo | img_url: '600x' | prepend: 'https:' | json }},
  {%- endif %}
  {%- capture same_as -%}{{ settings.social_twitter_link }}|{{ settings.social_facebook_link }}|{{ settings.social_instagram_link }}|{{ settings.social_youtube_link }}|{{ settings.social_pinterest_link }}{%- endcapture -%}
  {%- assign same_as_list = same_as | split: '|' | compact -%}
  "sameAs": [{% assign first = true %}{% for s in same_as_list %}{% if s != blank %}{% unless first %},{% endunless %}{{ s | json }}{% assign first = false %}{% endif %}{% endfor %}]
}
</script>
```
Keep the header's WebSite block (`request.page_type == 'index'`) as-is and delete the theme.liquid one. Owner: confirm the correct Facebook and Instagram URLs in Theme settings > Social media.

**D. Redirect chains (TECH-004): `urlRedirectUpdate(id, urlRedirect:{target})`**
| Source path | New target |
|---|---|
| /collections/curated-winter-deals-january-2026, -february-2026, -march-2026, /collections/curated-spring-deals-march-2026, -april-2026, /collections/members-privilege-editions-june-2026, -july-2026, -august-2026, /collections/september-2026-autumn-fall-cuban-cigars | /collections/members-privilege-editions |
| /collections/el-rey-del-mundo-cigars, /collections/el-rey-del-mundo, /collections/el-rey-del-mundo-cuban-cigars-brand-history-logo | /collections/el-rey-del-mundo-cuban-cigars |
| /collections/juan-lopez | /collections/juan-lopez-cuban-cigars |
| /collections/hoyo-de-monterrey-cigars | /collections/hoyo-de-monterrey-cuban-cigars |
| /collections/h-upmann-cigars | /collections/h-upmann-cuban-cigars |
| /collections/fonseca-cigars | /collections/fonseca-cuban-cigars |
| /collections/diplomaticos-cigars | /collections/diplomaticos-cuban-cigars |
| /collections/cuaba-cigars | /collections/cuaba-cuban-cigars |
| /collections/cohiba-cigars | /collections/cohiba-cuban-cigars |
| /collections/bolivar-cigars | /collections/bolivar-cuban-cigars |
| /collections/romeo-y-julieta | /collections/romeo-y-julieta-cuban-cigars-collection |
| /collections/raching-humidors-precision-climate-controlled-cabinets-for-cigar-aficionados | /collections/climate-controlled-raching-cigar-humidors |
| /pages/faq | /pages/cuban-cigar-faq |
| /products/cohiba-siglo-iii | /products/cohiba-siglo-iii-slb-box-25 |
| /products/cohiba-siglo-vi-slb-box-of-25 | /products/products-cohiba-siglo-vi-box-of-25-slb |
| /products/cohiba-medio-siglo | /products/cohiba-medio-siglo-box-25 |
| /products/cohiba-bhk-56-box-of-10 | /products/cohiba-behike-bhk-56-box-of-10-lacquered-boite-nature |
| /products/raching-mon1800a-precision-climate-controlled-cigar-humidor-cabinet-up-to-1000-1200-cigars | /products/raching-mon1800a-climate-control-cigar-humidor |
| /products/raching-mon2800a-large-precision-climate-controlled-cigar-humidor-cabinet-up-to-2800-cigars | /products/raching-mon2800a-climate-control-cigar-humidor |
(The 2025 deals chain is fixed by list E. The BHK 52, Serie D and Punch chains are in list H.)

**E. Redirects to dead URLs (TECH-005)**
| Source path(s) | Dead target | New target |
|---|---|---|
| /collections/deals-of-the-month | /collections/cigar-deals-of-the-month | /collections/members-privilege-editions |
| /collections/deals-for-the-month-of-jaunary-2025-coming-soon, …june-2025…, …july-2025…, …august-2025…, /collections/curated-autumn-deals-september-2025-limited, …october-2025, …november-2025 | /collections/curated-winter-deals-december-2025 | /collections/members-privilege-editions |
| /collections/cigar-humidors | /collections/temperature-controlled-cigar-humidors | /collections/climate-controlled-raching-cigar-humidors |
| /pages/corporate-office | /pages/cigars-europe-corporate-office | /pages/contact-us |
| /products/bolivar-belicosos-finos-cabinet-selection-single | /products/bolivar-belicosos-finos-5-stick-cabinet-selection | /collections/bolivar-cuban-cigars |
| /products/cd1200 | /products/raching-cd1200-cigar-humidor | /collections/climate-controlled-raching-cigar-humidors |

**F. `snippets/social-meta-tags.liquid`**: replace every `content="http:{{` with `content="https:{{` (4 places). Replace the twitter line with:
```liquid
{% unless settings.social_twitter_link == blank %}
  <meta name="twitter:site" content="@{{ settings.social_twitter_link | split: '/' | last }}">
{% endunless %}
```

**G. New file `templates/robots.txt.liquid`** (keeps Shopify's default rules and adds a search block):
```liquid
{% for group in robots.default_groups %}
  {{- group.user_agent }}
  {%- for rule in group.rules %}
{{ rule }}
  {%- endfor %}
  {%- if group.user_agent.value == '*' %}
{{ 'Disallow: /search' }}
{{ 'Disallow: /*/search' }}
  {%- endif %}
  {%- if group.sitemap != blank %}
{{ group.sitemap }}
  {%- endif %}

{% endfor %}
```
All AI search and user bots (OAI-SearchBot, ChatGPT-User, Claude-SearchBot, Claude-User, PerplexityBot, Googlebot, Bingbot, Applebot) stay allowed through `*`. Blocking training bots (GPTBot, ClaudeBot, Google-Extended, CCBot) is the owner's choice. If they choose it, append one group per bot (`User-agent: GPTBot` / `Disallow: /`).

**H. Redirects to a different product (TECH-011, owner)**: /products/cohiba-behike-bhk-52-box-of-10-cigars and /products/cohiba-behike-bhk-52-box-10-lacquered-boite-nature go to the BHK **56** · /products/partagas-serie-d-no-4-box-of-25 and /products/partagas-serie-d-no-4-box-of-25-semi-boite-nature go to **Legado 2020** · /products/cohiba-mini-limited-edition-box-20-x-5 goes to **Talismán 2017** · /products/punch-triunfos-edicion-regional-suiza-2011 and /products/punch-triunfos-regional-edition-switzerland-2011 go to **Triunfos Línea Retro** · /products/hoyo-de-monterrey-double-coronas-slb-box-of-25 goes to **cabinet of 50**. Default proposal: point each to its brand collection (/collections/cohiba-cuban-cigars, /collections/partagas-cuban-cigars-collection, /collections/punch-cuban-cigars-collection, /collections/hoyo-de-monterrey-cuban-cigars).

## 4. NEEDS OWNER
1. "Since 2004" in the homepage JSON-LD and meta description: confirm the founding year. Also confirm the legal publisher name ("E-Tailfulfillments Ltd" or "Cigars Europe") for Organization schema.
2. The correct Facebook and Instagram profile URLs (two versions of each are live).
3. List H: keep the cross-product redirects, or send them to brand collections?
4. The 3 UNLISTED redirect-target products (TECH-014): reactivate, or redirect elsewhere?
5. Block AI training bots in robots.txt: yes or no.
6. llms.txt is platform-generated and can't be overridden in the theme (TECH-015).

## 5. Handed to other agents
- **home:** homepage `<h1>` is the logo image (header.liquid L73, alt "Cigarseurope.eu"); several H2 sections render twice; title is 85 chars.
- **products:** handle typos `omeo-y-julieta-churchills-box-25`, `https-www-cigarseurope-eu-collections-hoyo-de-monterrey-cuban-cigars-products-hoyo-de-monterrey-epicure-especial-slb-box-of-25`, `h-upmann-connossieur-no-2…` (add a 301 if renamed). Check that every `vendor` is the maker, as TECH-002 depends on it. 97 draft products.
- **info-pages:** page `h-upmann-cuban-cigars-brand-history-logo` has the title "Hoyo de Monterrey…" (and /pages/hoyo-de-monterrey-…-logo redirects to it, so Hoyo has no logo page). `/pages/belgium-corporate-office` is titled "OUR HONG KONG HEADQUARTERS". Duplicate privacy pages (gdpr-compliance, ccpa-compliance, privacy-policy-gdpr-ccpa-compliance). Ugly handle `www-cigarseurope-eu-pages-cuban-cigar-terms-of-use`. `vegas-robaina-cuban-cigar-logo-symbolism-trivia` doesn't follow the naming pattern of the other brand pages. 24 pages use template suffix `page`, which doesn't exist in Debut.
- **collections:** 52 collections; the brand collection handle pattern is mixed (`-cuban-cigars` vs `-cuban-cigars-collection`).
