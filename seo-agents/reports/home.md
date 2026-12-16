# Homepage SEO audit: ceu-seo-home

Mode: AUDIT (read-only). Date: 2026-12-16. Source: live scrape of https://www.cigarseurope.eu/ (one rawHtml scrape), Shopify Admin GraphQL (shop, menus, collections, pages, URL redirects), and a read of the live theme "Debut" (`gid://shopify/OnlineStoreTheme/77661274205`). The report is compact because the budget was cut partway through.

## 1. Summary
- Pages checked: 1 (homepage `/`), plus the header and footer as they render on it.
- Issues: **Critical 1 · High 7 · Medium 8 · Low 4** (20 in total)
- Top 3 fixes:
  1. **HOME-001**: remove the leftover AI-drafting text ("📌 Why this version? …") from the SEPA payment section.
  2. **HOME-002**: the homepage H1 holds only the logo image, so it has no text.
  3. **HOME-005**: the "DEALS FOR THE MONTH" hero button runs through a 9-hop redirect chain. Point it straight at `/collections/members-privilege-editions`.

Live values found:
- `<title>`: `CigarsEurope.eu | Europe’s Trusted Authentic Cuban Cigars Retailer – Cigarseurope.eu` (about 85 characters, and the brand appears twice).
- Meta description: 187 characters. It contains "since 2004" and "Europe-wide shipping (EU, UK, CH)".
- Canonical: `https://www.cigarseurope.eu/` (OK). `lang="en"` (OK).
- H1: one `<h1>`, but it wraps only the logo `<img alt="Cigarseurope.eu">`.
- H2s: the slideshow is rendered twice, so its 5 slide H2s appear twice (10 H2s). The SEPA section uses an H4 with no H3 above it.
- JSON-LD: 1 Organization and **2 WebSite** blocks. The second WebSite block sits in `<body>` and is not in the theme files, so it probably comes from an app or a custom-liquid block. The sameAs URLs disagree between the blocks.

## 2. Fix table

| ID | Sev | URL | Object GID | Field | Current value | Proposed value | Reason | apply |
|---|---|---|---|---|---|---|---|---|
| HOME-001 | Critical | / | Theme 77661274205, section `16202906282bddb2a2` (rich text, SEPA) | Section text | "📌 Why this version? ✔ Clear & professional – No harsh wording, just factual and reassuring. ✔ Addresses fraud prevention subtly – Without sounding accusatory. ✔ Trust-building – Highlights security and privacy for genuine customers." | Delete these 4 lines completely. Replace the whole section text with the block in §3.1. | Leftover AI-drafting text is visible to shoppers and search engines. | owner (Online Store > Themes > Customize > Home page > SEPA section) |
| HOME-002 | High | / | Theme 77661274205, `sections/header.liquid` | H1 | `<h1>` containing only the logo image (alt "Cigarseurope.eu"), with no text | `Authentic Cuban Cigars Delivered Across Europe` (visually hidden text inside the H1, next to the logo) | The H1 is empty of text. The live theme's code already has this fix (`home_h1` setting), but it has not been published. See Handed to other agents. | theme-code (publish the reviewed header change) |
| HOME-003 | High | / | Shop `gid://shopify/Shop/27852865629` | Homepage title | `CigarsEurope.eu \| Europe’s Trusted Authentic Cuban Cigars Retailer` (renders with "– Cigarseurope.eu" added, about 85 characters) | `Authentic Cuban Cigars Online, Habanos \| Cigarseurope.eu` (56 characters. It contains the shop name, so the theme won't add a second brand suffix.) | Too long, brand appears twice, keyword not first. | owner (Online Store > Preferences > Homepage title) |
| HOME-004 | High | / | Shop 27852865629 | Homepage meta description | `Visit CigarsEurope.eu — specialist in authentic Habanos SA cigars, Europe-wide shipping (EU, UK, CH) since 2004. Discover top brands like Bolívar, Cohiba, Hoyo de Monterrey & more.` (187 characters) | `Buy authentic Cuban cigars from Cohiba, Montecristo, Partagás and other Habanos brands. Factory-sealed boxes, DHL Express to the EU, UK and Switzerland.` (152 characters) | Over 155 characters. "Since 2004" is unverified (see NEEDS OWNER). | owner (Online Store > Preferences > Homepage meta description) |
| HOME-005 | High | / | Theme 77661274205, section `slideshow_tR6dng`, slide 3 button | Button link | `/collections/curated-winter-deals-february-2026` (9 redirects: feb → mar → spring-mar → apr → members-june → july → aug → sept → oct → `members-privilege-editions`) | `/collections/members-privilege-editions` | Long redirect chain from the homepage. Google stops following after about 10 hops. | owner (theme editor > Slideshow > slide 3 > Button link) |
| HOME-006 | High | / | Theme 77661274205 `sections/header.liquid` + app/custom block | JSON-LD | 1 Organization (no contactPoint, empty `""` sameAs entries) + 2 WebSite blocks (different names, different sameAs) | One Organization + one WebSite block, as in §3.2. Remove the second WebSite block (body; publisher "E-Tailfulfillments Ltd"). | Duplicate types, conflicting entity data, empty sameAs values. | theme-code |
| HOME-007 | High | / | Footer section (theme 77661274205, `sections/footer.liquid` settings) | "About Us" link | `https://cigarseurope-eu.myshopify.com/pages/about-us-your-cigar-store` | `/pages/about-cigars-europe` | Link goes to the myshopify.com domain and then through a redirect. Appears on every page. | owner (theme editor > Footer > About Us link) |
| HOME-008 | High | / | Section `16202906282bddb2a2` | Heading level | `<h4>Secure Payments via EURO-SEPA Bank Transfer</h4>` | `<h2>Secure Payment by EURO-SEPA Bank Transfer</h2>` | Skipped heading levels (H2 → H4). | owner (theme editor rich-text heading) / theme-code |
| HOME-009 | Medium | / | Section `slideshow_tR6dng`, slide 4 | Heading | `WORLDWIDE SHIPPING VIA DHL EXPRESS` | `DHL EXPRESS SHIPPING ACROSS EUROPE` | Conflicts with the slide's own text ("EU, UK & Switzerland") and the FAQ (no shipping to the USA). | owner (theme editor) |
| HOME-010 | Medium | / | Section `slideshow_tR6dng`, slide 2 | Subheading | `Explore curated whiskey and Cuban cigar pairings for connoisseurs.` | `Explore curated whisky and Cuban cigar pairings for connoisseurs.` | British spelling. | owner (theme editor) |
| HOME-011 | Medium | / | Section `slideshow_tR6dng` | Slide image alt (background images, no alt) | none | 1 `Hupmannmsg46.jpg`: `H. Upmann Cuban cigars in an open box`; 2 `PorLarranagaGranRobustoEdicionRegionalPaisesBajos2017.jpg`: `Por Larrañaga Gran Robusto Edición Regional Países Bajos 2017 cigars`; 3 `Cuban_Sold_here_…Slide_Show.png`: `Cuban flag with authentic Cuban cigars for sale`; 4 `Cuba-Beaches-World_Wide_Shipping…png`: `Cuban beach, DHL Express cigar shipping across Europe`; 5 `Partagasfactory-1.jpg`: `Partagás cigar factory in Havana` | Hero images carry meaning but have no text alternative. Set alt in Content > Files. The Debut slideshow also needs `role="img" aria-label="{{ block.settings.image.alt }}"` on the slide image div. | owner + theme-code |
| HOME-012 | Medium | / | Section `1575554960905` (image links) | Image alt + empty link text | 4 linked images with no alt and empty anchor text | Link 1 → `/collections/limited-editions`, alt `Limited Edition Cuban cigars`; link 2 → `/collections/regional-editions`, alt `Ramón Allones Regional Edition Mexico Cuban cigars`; link 3 → `/collections/habanos-selection-releases`, alt `Habanos Combinaciones and Selección cigar sets`; link 4 → `/collections/la-casa-del-habanos-editions`, alt `La Casa del Habano exclusive Cuban cigars` (image 4 is a "Regional Edition" picture. Replace it with a La Casa del Habano image.) | Links with no accessible name; mismatched image. | owner (Content > Files alt; theme editor) |
| HOME-013 | Medium | / | Section `1575554960905` | Heading | `We also specialize in Vintage, Limited Editions and rest of Habanos SPECIAL RELEASES` | `Vintage, Limited Edition and Habanos Special Release Cigars` | Grammar, mixed capitals, US spelling. | owner (theme editor) |
| HOME-014 | Medium | / | Section `collection_FgPAAM` | Heading | `MEMBER’S PRIVILEGE EDITIONS – December 2026 \| CIGARS EUROPE` | `Member’s Privilege Editions – December 2026` | Brand and pipe inside an H2 is title-tag style. Mixed capitals. | owner (theme editor) |
| HOME-015 | Medium | / | Theme 77661274205, `templates/index` (new rich-text section under the slideshow) | Intro copy | No intro text. The page has no sentence saying who the shop is, what it sells or where it ships. | See §3.3 | No direct-answer intro for SEO and AI search. No internal links to the top brand collections. | theme-code / owner |
| HOME-016 | Medium | / | Section `slideshow_tR6dng` | Duplicate markup | Slideshow rendered twice (5 H2s × 2) | Render one slideshow (one set of slide H2s), or mark the duplicate copy `aria-hidden="true"` and use `<p class="h2">` in it | Duplicate headings. | theme-code |
| HOME-017 | Low | / | Menu `gid://shopify/Menu/116829192285` (HEADER MAIN MENU) | Item titles | `SELECCION` · `LIMITED EDITION` · `REGIONAL EDITION` · `CIGAR ACCESSORIES` (parent links to `/collections/cigar-cutters`) | `SELECCIÓN` · `LIMITED EDITIONS` · `REGIONAL EDITIONS` · `CIGAR ACCESSORIES` (parent link `#` or an accessories collection if one exists) | Spelling and accuracy. Note: `menuUpdate` replaces the whole item tree, so send every item back unchanged except these. | shopify-api |
| HOME-018 | Low | / | Footer section | Age notice | `*A WORD OF CAUTION* CIGARS EUROPE, INC " DOES NOT " SELL TOBACCO PRODUCTS TO PEOPLE UNDER THE LEGAL SMOKING AGE IN THEIR RESPECTIVE COUNTRY.` | `18+ only. Cigars Europe does not sell tobacco products to anyone under the legal smoking age in their country.` | Broken quotes, all capitals, and a legal entity name that conflicts with the rest of the site (see NEEDS OWNER). | owner (theme editor > Footer) |
| HOME-019 | Low | / | Theme settings: logo | Logo alt | `Cigarseurope.eu` | `Cigars Europe – authentic Cuban cigars online` | More descriptive alt on the homepage H1 image. | owner (Content > Files > logo > alt) |
| HOME-020 | Low | / | Section `16202906282bddb2a2` | Link text | `Read More..` | `How to pay by bank transfer` | Descriptive anchor text, and the stray double full stop goes. | owner (theme editor) |

## 3. Theme code / section text

### 3.1 SEPA section text (HOME-001, HOME-008, HOME-020)
```html
<h2>Secure Payment by EURO-SEPA Bank Transfer</h2>
<p>Cigars Europe accepts payment by bank transfer only (EURO-SEPA and SWIFT). Bank transfers protect both sides from card fraud and chargebacks on high-value orders.</p>
<ul>
  <li>Transfers go through EU-regulated banking partners.</li>
  <li>No card details are stored or shared.</li>
  <li>Your order ships as soon as the payment is received.</li>
</ul>
<p><a href="/pages/safe-online-shopping">How to pay by bank transfer</a></p>
```

### 3.2 JSON-LD (HOME-006): replaces the Organization and WebSite blocks in `sections/header.liquid`. Remove the extra WebSite block in `<body>`.
```liquid
{% if request.page_type == 'index' %}
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "@id": "https://www.cigarseurope.eu/#organization",
  "name": "Cigars Europe",
  "alternateName": "Cigarseurope.eu",
  "url": "https://www.cigarseurope.eu/",
  {% if section.settings.logo %}"logo": {{ section.settings.logo | img_url: '600x' | prepend: 'https:' | json }},{% endif %}
  "email": "info@cigarseurope.eu",
  "contactPoint": {
    "@type": "ContactPoint",
    "contactType": "customer service",
    "email": "info@cigarseurope.eu",
    "url": "https://www.cigarseurope.eu/pages/contact-us",
    "availableLanguage": ["English"]
  },
  "parentOrganization": {
    "@type": "Organization",
    "name": "E-Tailfulfillments Limited",
    "address": {
      "@type": "PostalAddress",
      "streetAddress": "Suite C, Level 7, World Trust Tower, 50 Stanley Street",
      "addressLocality": "Central",
      "addressRegion": "Hong Kong",
      "addressCountry": "HK"
    }
  },
  "sameAs": [
    "https://x.com/cigarseurope",
    "https://www.facebook.com/Cigarseurope.eu19",
    "https://www.instagram.com/cigarseurope.eu/",
    "https://www.youtube.com/@CigarsEuropeTV"
  ]
}
</script>
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "@id": "https://www.cigarseurope.eu/#website",
  "name": "Cigars Europe",
  "url": "https://www.cigarseurope.eu/",
  "inLanguage": "en",
  "publisher": { "@id": "https://www.cigarseurope.eu/#organization" },
  "potentialAction": {
    "@type": "SearchAction",
    "target": "https://www.cigarseurope.eu/search?q={search_term_string}",
    "query-input": "required name=search_term_string"
  }
}
</script>
{% endif %}
```
The sameAs list uses the profiles linked in the live footer. Add LinkedIn or a phone number only after the owner confirms them (NEEDS OWNER 2 and 3).

### 3.3 Homepage intro (HOME-015): new "Rich text" section directly under the slideshow
```html
<h2>Authentic Cuban Cigars, Shipped Across Europe</h2>
<p>Cigars Europe (Cigarseurope.eu) is an online shop for authentic Habanos S.A. cigars, from everyday Cuban favourites to Limited and Regional Editions. We ship factory-sealed boxes by DHL Express to the European Union, the United Kingdom and Switzerland.</p>
<p>Shop by brand: <a href="/collections/cohiba-cuban-cigars">Cohiba</a>, <a href="/collections/montecristo-cuban-cigars-collection">Montecristo</a>, <a href="/collections/partagas-cuban-cigars-collection">Partagás</a>, <a href="/collections/romeo-y-julieta-cuban-cigars-collection">Romeo y Julieta</a>, <a href="/collections/bolivar-cuban-cigars">Bolívar</a> and <a href="/collections/h-upmann-cuban-cigars">H. Upmann</a>, or see this month's <a href="/collections/members-privilege-editions">Member’s Privilege Editions</a>.</p>
<p><strong>18+ only.</strong> We sell tobacco products to adults of legal smoking age in their country.</p>
```

## 4. NEEDS OWNER
1. **Founding year:** the meta description and the WebSite schema say "since 2004", and the footer says "© 2004 – 2026". Is 2004 correct? If it can't be confirmed, keep it out of the new meta description (HOME-004 already leaves it out).
2. **Legal entity:** the footer says "CIGARS EUROPE, INC." and "E-Tailfulfillments Ltd". The schema says "E-Tailfulfillments Limited". Which is the correct legal name? No "Inc." entity is shown anywhere else.
3. **Social profiles:** one block uses `instagram.com/cigarseurope.eu/` and `facebook.com/Cigarseurope.eu19`, the other uses `instagram.com/cigarseurope/`, `facebook.com/cigarseurope` and `linkedin.com/company/cigarseurope`. Which accounts are real? The theme's pending schema also has the phone `+32466901888` (a Belgian number). Should it be published?
4. **Shipping area:** the hero says "worldwide", while the meta, schema and FAQ say EU, UK and Switzerland, with no shipping to the USA. Confirm the exact list of shipping countries.
5. **HK headquarters page:** the "Our H.K. HQ" footer link uses the handle `/pages/belgium-corporate-office`. Should a new handle be created, with a 301 redirect?

## 5. Handed to other agents
- **ceu-seo-technical:** the live theme "Debut" (77661274205) has committed changes that are **not yet published**. In them, `layout/theme.liquid` contains the whole document twice (two `<html>` and `<head>` blocks, lines 1–253 and 273–525), and FAQPage and CollectionPage JSON-LD blocks are hardcoded in the layout. **Do not publish** that state without review: it would duplicate the head and body on every page. The same pending changes include the header H1 fix and the new Organization schema (HOME-002, HOME-006).
- **ceu-seo-technical:** flatten the `/collections/curated-*` and `/collections/members-privilege-editions-*` redirect chains (up to 9 hops) so every old URL points straight to `/collections/members-privilege-editions`.
- **ceu-seo-technical:** the second WebSite JSON-LD in `<body>` (publisher "E-Tailfulfillments Ltd", logo on cdn.shopify.com) is not in the theme files. Find its source (an app or the theme editor's custom liquid).
- **ceu-seo-info-pages:** the footer links to `/pages/belgium-corporate-office` (titled "OUR HONG KONG HEADQUARTERS"), and the myshopify.com About Us URL redirects to `/pages/about-cigars-europe`.
- **ceu-seo-collections:** the title of `members-privilege-editions` ("Member’s Privilege Editions – December 2026 | Winter Cuban Cigars") will need a monthly update.
