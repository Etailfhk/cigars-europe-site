# Blog SEO audit (ceu-seo-blog) — AUDIT, nothing changed — 2026-12-16

## 1. Summary
Checked 4 pages: blog `/blogs/cigar-guides` (gid://shopify/Blog/111321088220) and its 3 articles. All 3 were published 2026-12-02.
Already good: one correct H1 on each page, clean H2 > H3 order, a direct-answer opening, FAQ-style H3s, correct canonicals, no AI leftovers, British spelling. Size facts and all 8 product links are valid.
**Issues: Critical 0 · High 6 · Medium 5 · Low 2.**
Top 3: BLOG-001–004 (meta descriptions missing), BLOG-009 (Article schema broken), BLOG-011/012/013 (internal links and thin content).

| Article | GID | Words | Image | Product/collection links |
|---|---|---|---|---|
| how-to-tell-if-cuban-cigars-are-genuine | gid://shopify/Article/752457154780 | 410 | none | 0 |
| how-to-store-cigars | gid://shopify/Article/752457187548 | 294 | none | 1 |
| cuban-cigar-sizes-explained | gid://shopify/Article/752457220316 | 334 | none | 8 |

## 2. Fix table
SEO fields are the metafields `global.title_tag` and `global.description_tag` (single_line_text_field). Set them with `metafieldsSet`. All are null today.
Before you apply a body edit, re-read the body and check the anchor is still there.

| ID | Sev | URL | GID | Field | Current | Proposed | Reason | apply |
|---|---|---|---|---|---|---|---|---|
| BLOG-001 | High | /blogs/cigar-guides | Blog/111321088220 | description_tag | null; **no meta description rendered**; og:description falls back to the shop text ("since 2004") | `Practical guides to Cuban cigars from Cigars Europe: how to spot a genuine box, how to store cigars in a humidor and how Cuban cigar sizes compare.` (147) | Missing | shopify-api |
| BLOG-002 | High | …/how-to-tell-if-cuban-cigars-are-genuine | Article/752457154780 | description_tag | null; renders a 320-char body dump cut mid-word ("…1. Check the w") | `Check the Habanos warranty seal, the box code and the factory stamps. A step-by-step guide to spotting fake Cuban cigars before and after you buy.` (146) | Truncated, too long | shopify-api |
| BLOG-003 | High | …/how-to-store-cigars | Article/752457187548 | description_tag | null; body dump that includes table header text | `Store cigars at 65-70% humidity and 16-20 °C in a sealed humidor. How to season a humidor, keep it stable and store cigars without one.` (135) | Same | shopify-api |
| BLOG-004 | High | …/cuban-cigar-sizes-explained | Article/752457220316 | description_tag | null; body dump | `Cuban cigar sizes explained: length, ring gauge and vitola names, with smoking times and examples from Cohiba, Montecristo and Partagás.` (136) | Same | shopify-api |
| BLOG-005 | Med | /blogs/cigar-guides | Blog/111321088220 | title_tag | renders `Cigar Guides – Cigarseurope.eu` | `Cuban Cigar Guides: Buying, Storage, Sizes \| Cigars Europe` (58) | No keyword | shopify-api, only after the TECH title-suffix fix |
| BLOG-006 | Med | genuine | Article/752457154780 | title_tag | `How to Tell if Cuban Cigars Are Genuine – Cigarseurope.eu` | `How to Tell if Cuban Cigars Are Genuine \| Cigars Europe` (55) | Brand format | same |
| BLOG-007 | Med | store | Article/752457187548 | title_tag | renders at 73 chars | `How to Store Cigars: Humidity and Humidors \| Cigars Europe` (58) | Over 60 chars | same |
| BLOG-008 | Med | sizes | Article/752457220316 | title_tag | renders at 77 chars | `Cuban Cigar Sizes and Ring Gauges Explained \| Cigars Europe` (59) | Over 60 chars | same |
| BLOG-009 | High | all articles | theme article section | Article JSON-LD | `mainEntityOfPage` @id = homepage; `datePublished` 16:43Z when the real time is 19:43Z (shop time labelled Z); no `image`, `dateModified` or `url`; author typed Person; no BreadcrumbList | Code in section 3 | Not eligible for Article rich results | theme-code |
| BLOG-010 | High | all articles | 3 articles | image + altText | null; og:image falls back to the logo | Owner supplies 3 photos (at least 1200 px). Alt text: genuine `Base of a Cuban cigar box showing the Habanos warranty seal and Hecho en Cuba stamps`; store `Cuban cigars resting in a cedar humidor with a hygrometer reading 65% humidity`; sizes `Cuban cigars of different vitolas laid side by side to compare length and ring gauge` | Needed for schema and shares | owner → shopify-api |
| BLOG-011 | High | genuine | Article/752457154780 | body | Paragraph `<p>Every box we sell is a Habanos S.A. product made in Cuba and ships sealed by default, with its warranty seal and box code intact. If you want the box code before you order, email info@cigarseurope.eu and we will send it.</p>`; 0 product/collection links | Replace it with: `<p>Every box we sell is a Habanos S.A. product made in Cuba. Boxes ship sealed by default, with the warranty seal and box code intact; our distributor may open some boxes on arrival for a quality check, so if you want a box that has never been opened, say so at checkout. If you want the box code before you order, email info@cigarseurope.eu and we will send it.</p><p>Browse sealed boxes by brand: <a href="/collections/cohiba-cuban-cigars">Cohiba Cuban cigars</a>, <a href="/collections/montecristo-cuban-cigars-collection">Montecristo Cuban cigars</a> and <a href="/collections/partagas-cuban-cigars-collection">Partagás Cuban cigars</a>, or see our <a href="/collections/limited-editions">limited edition Cuban cigars</a>.</p>` | Internal links; matches the FAQ's quality-check caveat | shopify-api |
| BLOG-012 | High | store | Article/752457187548 | body | 294 words, 1 collection link | Insert block A before `<h2>Common questions</h2>` (about 470 words afterwards) | Thin content, few links | shopify-api |
| BLOG-013 | Med | sizes | Article/752457220316 | body | 334 words; table has no robusto | Insert row B1 after the Montecristo No. 3 `</tr>`; insert block B2 before `<h2>Common questions</h2>` (about 450 words afterwards) | Thin; core size missing | shopify-api |
| BLOG-014 | Low | sizes | Article/752457220316 | links | Montecristo No. 4 and Siglo VI links go to products with inventory 0; the Corona example links a 2-box (50-cigar) listing | No change to handles. Owner: is there a single box-of-25 Montecristo No. 3 listing to link instead? | Weak landing pages | owner |
| BLOG-015 | Low | /blogs/cigar-guides | theme main-blog | content | 27 words, no Blog schema | Block C in section 3 | Thin index | theme-code |

### Block A (BLOG-012)
```html
<h2>Which humidor do you need?</h2>
<p><strong>The right humidor depends on how many cigars you keep and for how long.</strong> A cedar desktop humidor suits a few boxes smoked over a few months; a climate-controlled cabinet holds humidity and temperature steady all year, which matters for collectors who age full boxes.</p>
<ul>
<li><strong>Up to about 100 cigars:</strong> a cedar desktop humidor with two-way humidity packs.</li>
<li><strong>Several hundred cigars or more:</strong> an electronic cabinet such as the <a href="/products/raching-mon800a-humidor-cabinet">Raching MON800A climate-controlled humidor cabinet</a>, or a larger model from our <a href="/collections/climate-controlled-raching-cigar-humidors">climate-controlled cigar humidors</a>.</li>
<li><strong>Collectors:</strong> limited-run <a href="/collections/commemorative-humidors">commemorative humidors</a>.</li>
</ul>
<h2>Which cigars are worth ageing?</h2>
<p><strong>Full-bodied Cuban cigars in larger ring gauges usually reward ageing most.</strong> Boxes from Cohiba, Partagás and Bolívar often soften and gain complexity over several years at stable humidity. Habanos also sells cigars aged before release; see our <a href="/collections/anejados-aged">Añejados aged Cuban cigars</a>.</p>
```
### Block B1 (BLOG-013)
```html
<tr>
<td>Robusto</td>
<td>Robustos</td>
<td>124 mm x 50</td>
<td>45-60 min</td>
<td><a href="/products/cohiba-robustos-tubos-box-of-15-3x5s-pack">Cohiba Robustos (Tubos)</a></td>
</tr>
```
### Block B2 (BLOG-013)
```html
<h2>How to choose a size</h2>
<p><strong>Choose a Cuban cigar size by the time you have and the intensity you want.</strong> A petit corona or robusto fits a 45 to 60 minute break; a pirámide or Churchill needs one and a half to two hours. Slim sizes concentrate the wrapper's flavour, while 50+ ring gauges smoke cooler and more slowly.</p>
<ul>
<li><strong>Under an hour:</strong> petit corona (Marevas) or robusto (Robustos).</li>
<li><strong>About an hour and a half:</strong> robusto extra (Genios, Cañonazo) or pirámide.</li>
<li><strong>Two hours:</strong> Churchill (Julieta No. 2), such as the <a href="/products/romeo-y-julieta-churchills-tubos-box-of-10-dress-box">Romeo y Julieta Churchills (Tubos)</a>.</li>
</ul>
<p>To compare every size a brand makes, browse the <a href="/collections/cohiba-cuban-cigars">Cohiba</a>, <a href="/collections/montecristo-cuban-cigars-collection">Montecristo</a> and <a href="/collections/romeo-y-julieta-cuban-cigars-collection">Romeo y Julieta</a> collections.</p>
```

## 3. Theme code (draft only; put it in an unpublished copy of the theme)
**BLOG-009.** Replace the existing `"@type": "Article"` `<script>` block in the article section with:
```liquid
{%- if article.image -%}{%- assign ld_img = article.image | image_url: width: 1200 -%}{%- else -%}{%- assign ld_img = page_image | image_url: width: 1200 -%}{%- endif -%}
<script type="application/ld+json">
{"@context":"https://schema.org","@type":"BlogPosting",
 "mainEntityOfPage":{"@type":"WebPage","@id":{{ request.origin | append: article.url | json }}},
 "url":{{ request.origin | append: article.url | json }},
 "headline":{{ article.title | json }},
 "description":{{ article.excerpt_or_content | strip_html | strip_newlines | truncate: 155 | json }},
 "image":[{{ 'https:' | append: ld_img | replace: 'https:https:', 'https:' | json }}],
 "datePublished":{{ article.published_at | date: '%Y-%m-%dT%H:%M:%S%z' | json }},
 "dateModified":{{ article.updated_at | date: '%Y-%m-%dT%H:%M:%S%z' | json }},
 "author":{"@type":"Organization","name":"Cigars Europe","url":{{ request.origin | append: '/pages/about-cigars-europe' | json }}},
 "publisher":{"@type":"Organization","name":"Cigars Europe","url":{{ request.origin | json }}}}
</script>
<script type="application/ld+json">
{"@context":"https://schema.org","@type":"BreadcrumbList","itemListElement":[
 {"@type":"ListItem","position":1,"name":"Home","item":{{ request.origin | append: '/' | json }}},
 {"@type":"ListItem","position":2,"name":{{ blog.title | json }},"item":{{ request.origin | append: blog.url | json }}},
 {"@type":"ListItem","position":3,"name":{{ article.title | json }},"item":{{ request.origin | append: article.url | json }}}]}
</script>
```
**BLOG-015.** In `main-blog`, under the H1, add:
```liquid
{%- if blog.handle == 'cigar-guides' -%}<p class="blog-intro">Practical guides for Cuban cigar buyers in Europe: how to check that a box is genuine, how to store cigars at the right humidity, and how Cuban cigar sizes and ring gauges compare. Written by the Cigars Europe team for adult smokers and collectors.</p>{%- endif -%}
```

## 4. NEEDS OWNER
1. **Contact email:** the authenticity article and the FAQ say `info@cigarseurope.eu`, but the Contact page says `cs@cigarseurope.eu`. Which one should every page use?
2. **Images:** 3 featured photos are needed (BLOG-010).
3. **Montecristo No. 3:** is there a single box-of-25 listing to link (BLOG-014)?
4. **New article drafts (never auto-publish):**
   - Customs and duty when ordering to the UK, Switzerland and the EU (needs verified allowances for each country)
   - Cohiba vs Montecristo
   - Best Cuban cigars for beginners
   - How to cut and light a cigar (link the cutters and lighters collections)
   - Limited, regional and Añejados editions explained
   - A hub article linking the 26 brand-logo `/pages/*`
   - Should the unpublished page `/pages/cuban-cigars-and-whiskey-pairings` become a blog article?

## 5. Handed to other agents
- **technical:**
  - The theme adds "– Cigarseurope.eu" to every `<title>`. Skip it when the title already has "Cigars Europe" (BLOG-005 to 008 depend on this).
  - The header or footer links to `cigarseurope-eu.myshopify.com/pages/about-us-your-cigar-store`.
  - og:image uses `http://`.
  - Organization `sameAs` has empty strings.
  - Check whether the `/blogs/*/tagged/*` pages are indexable.
- **home / technical:** the shop's fallback description says "since 2004", which implies the online store is that old. The store opened in June 2021.
- **info-pages:**
  - `cs@` vs `info@` email conflict.
  - The Contact page meta description is the raw page body.
  - About says "European cigar house", but the operator is a Hong Kong company, and the handle `belgium-corporate-office` sits on a page titled "Our Hong Kong Headquarters".
  - A published page with handle `page` and title ".".
  - The page `h-upmann-cuban-cigars-brand-history-logo` is titled "Hoyo de Monterrey…".
- **collections:**
  - Six collections have 0 products.
  - The blog now links to `climate-controlled-raching-cigar-humidors`. Don't change that handle without a 301.
- **products:**
  - `copy-of-romeo-y-julieta-churchills-tubos-box-of-25-dress-box` is ACTIVE.
  - The handle `omeo-y-julieta-churchills-box-25` is a typo.
