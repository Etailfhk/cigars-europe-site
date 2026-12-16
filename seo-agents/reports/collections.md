# Collections SEO audit (`ceu-seo-collections`), MODE: AUDIT

Date: 2026-12-16. Read only: nothing was changed on the store or any theme.
Sources: Admin GraphQL (all 52 collections, menus, 147 URL redirects, every product handle linked from a collection description) and live HTML of 9 URLs (`/collections`, `/collections/all`, Cohiba, Montecristo, Partagás `?page=2`, Romeo y Julieta with sort and filter, Selección, Añejados, Farm Rolled).
Kept compact because the budget was cut: full intro copy is written for the top 3 collections only (Cohiba, Montecristo, Partagás).

## 1. Summary

- **Collections checked:** 52 (51 published to the Online Store, 1 unpublished). All 52 are manual; none uses rules. None has a collection image.
- **Issues:** Critical 4 · High 9 · Medium 8 · Low 4 (25 fix rows; several rows cover many collections).
- **Top 3 fixes**
  1. **COLL-001 / COLL-002:** dead and wrong internal links in 13 collection descriptions. About 30 product links and 9 collection links return 404, and "Partagás Serie D No. 4" sends visitors through a redirect to Partagás Legado EL 2020.
  2. **COLL-010 / COLL-011:** 26 brand SEO titles run 66 to 89 characters, and the theme then adds "– Cigarseurope.eu" (live Montecristo title is 89 characters). 15 collections have no SEO title or meta at all.
  3. **COLL-005:** "since 2004" sits in 10 brand descriptions, 10 SEO metas and the `/collections` meta, but it is an unconfirmed founding claim (see NEEDS OWNER).

### What the live pages show
| Check | Result |
|---|---|
| Rendered `<title>` | `{seo.title}` + "– Cigarseurope.eu", unless the title already contains "Cigarseurope.eu". Titles ending "\| Cigars Europe" get both brands (Montecristo: 89 characters). |
| H1 | One per page: `Collection: {TITLE}` (the prefix is visually hidden). Titles are ALL CAPS ("COHIBA"). Selección renders **two H1s**, because its description has its own `<h1>`. |
| Pagination | `?page=2` has a self-referencing canonical, plus `rel=prev` and `rel=next`. OK. |
| Sort/filter URLs | Canonical points to the clean collection URL. OK. |
| JSON-LD | Only Cohiba has `CollectionPage`, from a custom section. Every other collection has only `Organization`. No `BreadcrumbList` anywhere. |
| og:title | Uses `collection.title` ("COHIBA"), not the SEO title. |
| `/collections/all` | Title "Products", no meta description, H1 "Collection: Products". |
| `/collections` | 48 of 50 images have empty alt text, because no collection image is set. |

## 2. Fix table

Apply column: `shopify-api` = `collectionUpdate` (seo / descriptionHtml / title / image), or `collectionUpdate` with `selectionsToAdd` for product adds. Never change a handle.

### Critical
| ID | Sev | URL | GID | Field | Current | Proposed | Reason | Apply |
|---|---|---|---|---|---|---|---|---|
| COLL-001 | Critical | 11 brand collections plus Prestige (see link map in 3a) | see 3a | descriptionHtml `href`s | Dead links, e.g. `/products/cohiba-siglo-vi-box-of-25`, `/collections/authentic-habanos` | Replace each href with the live target in **3a**. Remove the links marked "remove" and keep their text as plain text. | Internal 404s waste crawl budget and break the user journey. | shopify-api |
| COLL-002 | Critical | /collections/seleccion-de-clasicos-de-cuba-habanos-cigars | gid://shopify/Collection/458204840156 | descriptionHtml | `Partagás Serie D No. 4` → `/products/partagas-serie-d-no-4-box-of-25`, which redirects to **Partagás Legado EL 2020**. Also `/products/montecristo-no-4-box-of-25` (404), `/products/cohiba-robusto-box-of-25` (404) and `/products/jose-l-piedra-brevas-bundle-of-25` (404) | `/products/partagas-serie-d-no-4` · `/products/montecristo-no-4-box-25` · `/products/cohiba-robustos-box-of-25-slb-slide-lid-box` · `/products/jose-l-piedra-brevas` | One link points to the wrong product; the other three are 404s. | shopify-api |
| COLL-003 | Critical | 15 brand collections (La Flor de Cano … Vegas Robaina) | — | descriptionHtml | `<a>Flagship Cuban Cigars</a>` with **no href** | Change it to `<a href="/collections/seleccion-de-clasicos-de-cuba-habanos-cigars">Selección de Clásicos de Cuba</a>` | The anchor has no destination. | shopify-api |
| COLL-004 | Critical | Collection redirects | UrlRedirect | target | `/collections/cigar-humidors` → `/collections/temperature-controlled-cigar-humidors` (404) · `/collections/deals-of-the-month` → `/collections/cigar-deals-of-the-month` (404) · `/collections/san-cristobal-de-la-habana` → **rafael-gonzalez** (wrong brand) · the 2025 monthly-deals chain dead-ends at `/collections/curated-winter-deals-december-2025` (404) | Targets: `/collections/climate-controlled-raching-cigar-humidors` · `/collections/members-privilege-editions` · `/collections/san-cristobal-de-la-habana-cuban-cigars-collection` · point every `deals-*`, `curated-*`, `members-privilege-editions-*`, `*-2026-autumn-fall-*` path straight to `/collections/members-privilege-editions` (one hop instead of up to 17) | Broken and wrong redirects lose old link equity. | handed to technical (urlRedirectUpdate) |

### High
| ID | Sev | URL | Field | Current | Proposed | Reason | Apply |
|---|---|---|---|---|---|---|---|
| COLL-005 | High | Bolívar, Cohiba, Cuaba, Diplomáticos, El Rey del Mundo, Fonseca, H. Upmann, Hoyo, José L. Piedra, Juan López | seo.description and descriptionHtml | "Europe's trusted Habanos retailer since 2004" | Remove the year. Use the metas in COLL-010 and COLL-020, and in the body write "CigarsEurope.eu — a specialist retailer of authentic Habanos S.A. cigars — delivers …" | Unverified founding claim; must agree with About page. NEEDS OWNER-1. | shopify-api |
| COLL-006 | High | 2 descriptions | img alt | Cuaba: `Cuaba [Cigar Name] — authentic Cuban figurado cigar from CigarsEurope.eu` · H. Upmann: `H. Upmann [Cigar Name] — authentic medium-bodied Cuban cigar from CigarsEurope.eu` | `Cuaba Cuban cigars brand logo` · `H. Upmann Cuban cigars brand logo` | Template placeholder left in live alt text. | shopify-api |
| COLL-007 | High | 22 descriptions (all with logo images) | img alt="" | Empty alt on brand logos (e.g. `Montecristo_logo_480x480.jpg`) | `alt="{Brand} Cuban cigars brand logo"`, e.g. `alt="Montecristo Cuban cigars brand logo"`, `alt="Partagás Cuban cigars brand logo"` | Meaningful images with no alt text. | shopify-api |
| COLL-008 | High | All 26 brand collections plus specials | title (drives the H1) | ALL CAPS: `COHIBA`, `PARTAGÁS`, `HOYO DE MONTERREY` … | Title case plus category: `Cohiba Cuban Cigars`, `Montecristo Cuban Cigars`, `Partagás Cuban Cigars`, `Hoyo de Monterrey Cuban Cigars` (same pattern for every brand; specials: `Añejados Aged Cuban Cigars`, `Regional Edition Cuban Cigars`, `Limited Edition Cuban Cigars`) | The H1 becomes keyword-bearing and readable. Menu labels are separate and stay as they are. | shopify-api |
| COLL-009 | High | Theme | `<title>` suffix | " – Cigarseurope.eu" added to every title not containing "Cigarseurope.eu" | See theme code **T1** | Double branding; pushes titles over 60 characters. | theme-code (technical) |
| COLL-010 | High | Top 3 | seo.title / seo.description / descriptionHtml | Cohiba T 77 / D 171 · Montecristo T 71 / D 195 · Partagás T 71 / D 185 | Titles in COLL-011. Metas: **Cohiba:** `Shop authentic Cohiba Cuban cigars, from Siglo and Behike to Maduro 5 and Robustos, in factory-sealed Habanos boxes delivered across Europe.` **Montecristo:** `Shop authentic Montecristo Cuban cigars, from the No. 2 and No. 4 to Edmundo and Línea 1935, in factory-sealed Habanos boxes delivered across Europe.` **Partagás:** `Shop authentic Partagás Cuban cigars, from Serie D No. 4 and Lusitanias to Serie E No. 2, in factory-sealed Habanos boxes delivered across Europe.` Intro: replace the descriptionHtml with **3b** | Over-length; unverified claim; broken links; weak structure. | shopify-api |
| COLL-011 | High | 26 brand collections plus Prestige, Selección, Raching, Cutters, Limited | seo.title | 66–89 characters (e.g. `Partagás Cuban Cigars – Bold, Powerful & Iconic Habanos \| Cigars Europe`) | Bolívar `Bolívar Cuban Cigars, Full-Bodied Habanos \| Cigars Europe` · Cohiba `Cohiba Cuban Cigars, Authentic Habanos \| Cigars Europe` · Cuaba `Cuaba Cuban Cigars, Figurado Habanos \| Cigars Europe` · Diplomáticos `Diplomáticos Cuban Cigars \| Cigars Europe` · El Rey del Mundo `El Rey del Mundo Cuban Cigars \| Cigars Europe` · Fonseca `Fonseca Cuban Cigars, Mild Habanos \| Cigars Europe` · H. Upmann `H. Upmann Cuban Cigars, Balanced Habanos \| Cigars Europe` · Hoyo `Hoyo de Monterrey Cuban Cigars \| Cigars Europe` · José L. Piedra `José L. Piedra Cuban Cigars \| Cigars Europe` · Juan López `Juan López Cuban Cigars \| Cigars Europe` · La Flor de Cano `La Flor de Cano Cuban Cigars \| Cigars Europe` · La Gloria Cubana `La Gloria Cubana Cuban Cigars \| Cigars Europe` · Montecristo `Montecristo Cuban Cigars, Authentic Habanos \| Cigars Europe` · Partagás `Partagás Cuban Cigars, Full-Bodied Habanos \| Cigars Europe` · Por Larrañaga `Por Larrañaga Cuban Cigars \| Cigars Europe` · Punch `Punch Cuban Cigars, Classic Habanos \| Cigars Europe` · Quai d'Orsay `Quai d'Orsay Cuban Cigars \| Cigars Europe` · Quintero `Quintero y Hermano Cuban Cigars \| Cigars Europe` · Rafael González `Rafael González Cuban Cigars \| Cigars Europe` · Ramón Allones `Ramón Allones Cuban Cigars \| Cigars Europe` · Romeo y Julieta `Romeo y Julieta Cuban Cigars \| Cigars Europe` · Saint Luis Rey `Saint Luis Rey Cuban Cigars \| Cigars Europe` · San Cristóbal `San Cristóbal de La Habana Cigars \| Cigars Europe` · Sancho Panza `Sancho Panza Cuban Cigars \| Cigars Europe` · Trinidad `Trinidad Cuban Cigars, Authentic Habanos \| Cigars Europe` · Vegas Robaina `Vegas Robaina Cuban Cigars \| Cigars Europe` · Vegueros `Vegueros Cuban Cigars \| Cigars Europe` · Prestige `Prestige Cuban Cigars, Ultra-Premium \| Cigars Europe` · Selección `Selección de Clásicos de Cuba \| Cigars Europe` · Selección samplers (`habanos-selection-releases`) `Selección Cuban Cigar Samplers \| Cigars Europe` · Raching `Raching Climate-Controlled Humidors \| Cigars Europe` · Cutters `Cigar Cutters for Cuban Cigars \| Cigars Europe` · Limited `Limited Edition Cuban Cigars \| Cigars Europe` | All 37–59 characters, keyword first. **Apply only after T1**, otherwise use the suffix "\| Cigarseurope.eu". | shopify-api |
| COLL-012 | High | 12 collections | seo.title / seo.description | empty | **anejados-aged** T `Añejados Aged Cuban Cigars \| Cigars Europe` D `Habanos Añejados are Cuban cigars aged in their boxes for five to eight years before release. Shop Romeo y Julieta, H. Upmann and Hoyo Añejados in Europe.` · **regional-editions** T `Regional Edition Cuban Cigars \| Cigars Europe` D `Regional Edition (Edición Regional) Cuban cigars are made in small runs for one market. Shop rare Diplomáticos, Punch, Juan López and more in Europe.` · **la-casa-del-habanos-editions** T `La Casa del Habano Exclusive Cigars \| Cigars Europe` D `La Casa del Habano exclusives are Cuban cigars sold only through the official Habanos franchise. Shop LCDH releases from Partagás, Trinidad and more.` · **coleccion-habanos** T `Colección Habanos Cuban Cigars \| Cigars Europe` D `Colección Habanos releases are premium Cuban cigars presented in collectable book-style cases. Shop the H. Upmann Super Magnum Colección Habanos 2020.` · **reserve-series** T `Reserva Series Cuban Cigars \| Cigars Europe` D `Habanos Reserva cigars are rolled from tobacco aged at least three years. Shop the Partagás Lusitanias Gran Reserva Cosecha 2007 at Cigars Europe.` · **grand-reserva-series** T `Gran Reserva Cuban Cigars \| Cigars Europe` D `Habanos Gran Reserva cigars use tobacco aged at least five years and are released in numbered boxes. Shop Hoyo de Monterrey Double Coronas Gran Reserva.` · **commemorative-humidors** T `Commemorative Cuban Cigar Humidors \| Cigars Europe` D `Commemorative Cuban cigar humidors and anniversary releases from Habanos, including Montecristo 80 Aniversario and Romeo y Julieta Maravillas 8.` · **discontinued-cuban-cigars** T (current `Buy DISCONTINUED CUBAN CIGARS Online Spain \| France - Europe`) → `Discontinued Cuban Cigars \| Cigars Europe` D `Discontinued Cuban cigars are vitolas Habanos no longer produces. Browse remaining boxes of retired Bolívar, Punch and El Rey del Mundo sizes in Europe.` · **cigar-lighters** T `Cigar Lighters for Cuban Cigars \| Cigars Europe` D `Cigar lighters made for Cuban cigars, with steady torch flames for an even light. Browse the European Knight Gold Shield lighter at Cigars Europe.` · **farm-rolled, combinaciones, duty-free, luxury-hotels, vintage, habanos-specialist-exclusives:** hold until NEEDS OWNER-2 | Missing title and meta. Añejados currently falls back to a 300-character truncated body. | shopify-api |
| COLL-013 | High | 6 published collections with 0 products: farm-rolled-cuban-cigars, combinaciones (in menu), habanos-specialist-exclusives (in menu), luxury-hotels, vintage-cuban-cigars, cuban-cigar-singles | — | Empty pages indexable; three are in the header menu | NEEDS OWNER-2 (fill or unpublish; agents never delete). Quick add: `combinaciones-seleccion-petit-robustos-box-of-10-boite-nature` belongs in **combinaciones**. | Thin and empty pages. | owner |

### Medium
| ID | Sev | URL | Field | Current | Proposed | Apply |
|---|---|---|---|---|---|---|
| COLL-020 | Medium | Vegas Robaina, Vegueros, Selección | seo.description | 243 / 245 / 125 characters; "While we focus on ultra-premium…" | VR `Shop authentic Vegas Robaina Cuban cigars, named after master grower Alejandro Robaina: Don Alejandro, Famosos and Únicos, delivered across Europe.` · Vegueros `Shop authentic Vegueros Cuban cigars from Pinar del Río: Entretiempos, Mañanitas, Tapados and Centrofinos, in factory-sealed boxes delivered across Europe.` · Selección `Selección de Clásicos de Cuba: classic Cuban cigars from Montecristo, Cohiba, Partagás and Romeo y Julieta, chosen by Cigars Europe and shipped in the EU.` | shopify-api |
| COLL-021 | Medium | Remaining brand metas (Bolívar … Trinidad, Prestige) | seo.description | 166–313 characters | Pattern (fill per brand in the apply pass): `Shop authentic {Brand} Cuban cigars, from {Vitola 1} and {Vitola 2} to {Vitola 3}, in factory-sealed Habanos boxes delivered across Europe.` (120–155 characters) | shopify-api |
| COLL-022 | Medium | Selección, cigar-cutters, cigar-lighters | descriptionHtml | `<h1>` inside the description (2 H1s on the page). Lighters: `<h1>Coming Soon To Ignite Your Ritual.</h1>` | Change these `<h1>`s to `<h2>`; Lighters text → `<h2>Cigar lighters for Cuban cigars</h2>` | shopify-api |
| COLL-023 | Medium | Bolívar, Raching | descriptionHtml | Bolívar: an empty `<h2></h2>` first. Raching: `<h5>` intro plus an empty `<h2>` | Delete the empty `<h2></h2>`; Raching: change `<h5>` to `<p>` | shopify-api |
| COLL-024 | Medium | 17 brand descriptions (La Flor de Cano … Vegueros) | link text | Logo image links to `/pages/{brand}-…-brand-history-logo` with no text. Sancho Panza, Trinidad and Vegas Robaina use old `…-logo-symbolism-trivia` URLs (one redirect hop) | Add a text link after the logo: `<a href="/pages/{brand}-cuban-cigars-brand-history-logo">{Brand} history and logo explained</a>`. Sancho Panza → `/pages/sancho-panza-cuban-cigars-brand-history-logo`, Trinidad → `/pages/trinidad-cuban-cigars-brand-history-logo` | shopify-api |
| COLL-025 | Medium | Brands with products missing from their collection | products (add) | Not in any brand collection: `montecristo-regata`, `montecristo-open-regata-tubos-box-15-packs-of-3s`, `por-larranaga-panetelas`, `por-larranaga`, `romeo-y-julieta-cedros-de-luxe-no-1-box-of-25`, `el-rey-del-mundo-lepoque-edicion-regional-francia`, `partagas-maduro-no-1-box-of-25-sbn-semi-boite-nature` (only in Prestige), `jose-l-piedra-brevas` (only in Selección) | Add each to its brand collection (`selectionsToAdd`). `copy-of-*` actives with no collection → products agent. | shopify-api |
| COLL-026 | Medium | All collections | schema | Only Cohiba has `CollectionPage`; no `BreadcrumbList` | Theme code **T2**; then remove Cohiba's custom LD section so there is one block per type | theme-code |
| COLL-027 | Medium | /collections/all | title / meta | `Products – Cigarseurope.eu`; no meta | Theme code **T3** | theme-code |

### Low
| ID | Sev | URL | Field | Current | Proposed | Apply |
|---|---|---|---|---|---|---|
| COLL-030 | Low | Prestige | descriptionHtml | `H. Upmann Connossieur Series` → `/collections/h-upmann-cigars/products/h-upmann-connoisseur-no-2-box-of-25-slb-slide-lid-box`; `Cohiba Maduro 5 series` → `/products/cohiba-genios-box-of-25` (redirect); `Cohiba Behike (BHK) series` → BHK 52 URL that redirects to BHK 56 | `<a href="/products/h-upmann-connossieur-no-2-cuban-cigar-box-25">H. Upmann Connoisseur Series</a>` · `/products/cohiba-maduro-5-genios-cuban-cigar-box-25` · `/products/cohiba-behike-bhk-56-box-of-10-lacquered-boite-nature` | shopify-api |
| COLL-031 | Low | El Rey del Mundo | img alt | `El Rey del Mundo quote of arms logo — …` | `El Rey del Mundo Cuban cigars coat of arms logo` | shopify-api |
| COLL-032 | Low | Hoyo de Monterrey | descriptionHtml | Duplicate link with empty anchor to `/products/hoyo-de-monterrey-epicure-no-2-box-of-25` (404) | Remove the empty `<a>`. Change the absolute `https://www.cigarseurope.eu/collections/hoyo…/products/…` link to the relative `/products/hoyo-de-monterrey-epicure-no-2-slb-box-of-25` | shopify-api |
| COLL-033 | Low | All 52 | image + altText | No collection image → `/collections` grid has 48 images with empty alt text | Set a brand-logo image per collection, with altText `{Brand} Cuban cigars collection` (images already in Files, e.g. `Montecristo_logo_480x480.jpg`) | shopify-api |

## 3. Paste-ready content

### 3a. Link map for COLL-001 (old href → new href)
| Collection | Old | New |
|---|---|---|
| Bolívar | /products/bolivar-belicosos-finos-box-of-25 | /products/bolivar-belicosos-finos |
| Bolívar | /products/bolivar-libertador-lcdh-exclusive | remove link (no product) |
| Cohiba | /products/cohiba-siglo-vi-box-of-25 | /products/products-cohiba-siglo-vi-box-of-25-slb |
| Cohiba | /products/cohiba-robustos-box-of-25 | /products/cohiba-robustos-box-of-25-slb-slide-lid-box |
| Cohiba | /products/cohiba-esplendidos-box-of-25 | /products/products-cohiba-esplendidos-cuban-cigar-box-25 |
| Cohiba | /products/cohiba-behike-bhk-54-box-of-10 | /products/cohiba-behike-bhk-54-box-10-lacquered-boite-nature |
| Cuaba | cuaba-divinos-box-of-25 / cuaba-tradicionales-box-of-25 / cuaba-distinguidos-box-of-10 | /products/cuaba-divinos · /products/cuaba-tradicionales · /products/cuaba-distinguidos |
| Cuaba | /products/cuaba-salomones-box-of-10 | remove link |
| Diplomáticos | diplomaticos-no-2-box-of-25 · diplomaticos-pcc-30th-anniversary-edition-2022 | /products/diplomaticos-no-2-semi-boite-box-of-25 · /products/diplomaticos-pcc-30th-anniversary-edicion-regional-asia-pacifico-2022 |
| Diplomáticos | diplomaticos-no-4-box-of-25 · diplomaticos-exclusivo-asia-pacifico | remove links |
| El Rey del Mundo | choix-supreme-box-of-25 · demis-box-of-10 · asiapacifico-regionals | /products/el-rey-del-mundo-choix-supreme-dress-box-of-25-cuban-cigar · /products/el-rey-del-mundo-demi-tasse-dress-box-of-25 · /products/el-rey-del-mundo-lepoque-francia-50th-anniversary-er-2020-box-10 |
| El Rey del Mundo | lonsdales-box-of-25 · rasos-de-lonsdale-box-of-25 | remove links |
| Fonseca | kdt-cadetes-box-of-25 · delicias-box-of-25 · no-1-box-of-25 · cosacos-box-of-25 | /products/fonseca-kdt-cadetes-dress-box-of-25 · /products/fonseca-delicias-dress-box-of-25 · /products/fonseca-fonseca-no-1 · /products/fonseca-cosacos |
| H. Upmann | magnum-46-box-of-25 · magnum-50-box-of-25 · connoisseur-no1-box-of-25 · half-corona-box-of-25 | /products/h-upmann-magnum-46 · /products/h-upmann-magnum-50-slb-box-of-25 · /products/h-upmann-connoisseur-no-1 · /products/h-upmann-half-corona |
| Hoyo | epicure-special-box-of-25 · double-coronas-box-of-25 · le-hoyo-de-san-juan-box-of-25 · coronas-gorda-epicure-no1-box-of-25 | /products/hoyo-de-monterrey-epicure-especial-slb-box-10 · /products/hoyo-de-monterrey-double-coronas-dress-box-of-25 · /products/hoyo-de-monterrey-le-hoyo-de-san-juan · /products/hoyo-de-monterrey-epicure-no-1 |
| José L. Piedra | cazadores-box-of-25 · cremas-box-of-25 · petit-cazadores-box-of-25 · brevas-box-of-25 | /products/jose-l-piedra-cazadores · /products/jose-l-piedra-cremas · /products/jose-l-piedra-petit-cazadores-bundle-of-25-cardboard-box · /products/jose-l-piedra-brevas |
| José L. Piedra | nacionales-box-of-25 | remove link |
| Juan López | seleccion-no-1-box-of-25 · seleccion-no-2-box-of-25 | /products/juan-lopez-seleccion-no-1 · /products/juan-lopez-seleccion-no-2-slb-box-of-25 |
| Juan López | seleccion-especial-box-of-25 · no-4-box-of-25 | remove links |
| all brands | /collections/authentic-habanos | /collections/seleccion-de-clasicos-de-cuba-habanos-cigars (text "Selección de Clásicos de Cuba") |
| all brands | /collections/medium-bodied-cuban-cigars, /medium-to-full-bodied-…, /light-bodied-…, /light-to-medium-bodied-…, /value-cuban-cigars | remove links (collections don't exist; NEEDS OWNER-3) |
| Diplomáticos | /collections/montecristo-cuban-cigars · /collections/limited-edition-cuban-cigars | /collections/montecristo-cuban-cigars-collection · /collections/limited-editions |

### 3b. Intro copy for the top 3 (full descriptionHtml replacement)

**Cohiba** (`cohiba-cuban-cigars`, 164 words)
```html
<p><strong>Cohiba is the flagship brand of Habanos S.A.</strong>, created in Havana in 1966 and known for tobaccos from the finest Vuelta Abajo vegas. Cigars Europe stocks authentic Cohiba in factory-sealed boxes with original Habanos seals, delivered across Europe.</p>
<h2>Which Cohiba cigar should you choose?</h2>
<p>The Siglo line (Línea 1492) offers medium-bodied smokes from the slim Siglo I to the broad <a href="/products/products-cohiba-siglo-vi-box-of-25-slb">Cohiba Siglo VI</a>. For a classic Laguito size, try the <a href="/products/products-cohiba-esplendidos-cuban-cigar-box-25">Cohiba Espléndidos</a> Churchill or the <a href="/products/cohiba-robustos-box-of-25-slb-slide-lid-box">Cohiba Robustos</a>. Maduro lovers can pick the darker <a href="/products/cohiba-maduro-5-genios-cuban-cigar-box-25">Cohiba Maduro 5 Genios</a>, and collectors look to the <a href="/products/cohiba-behike-bhk-54-box-10-lacquered-boite-nature">Cohiba Behike BHK 54</a>.</p>
<h2>Related collections</h2>
<p>Compare Cohiba with our <a href="/collections/prestige-cuban-cigars-collection">Prestige Cuban cigars</a>, rare <a href="/collections/limited-editions">Limited Edition Cuban cigars</a> and the elegant <a href="/collections/trinidad-cuban-cigars-collection">Trinidad Cuban cigars</a>.</p>
<p><em>For adults aged 18 and over only.</em></p>
```

**Montecristo** (`montecristo-cuban-cigars-collection`, 160 words)
```html
<p><strong>Montecristo is the best-known Cuban cigar brand in the world</strong>, founded in Havana in 1935 and named after Alexandre Dumas' novel. Its Montecristo No. 2 torpedo and No. 4 petit corona are among the most popular Habanos ever made. Cigars Europe ships authentic, factory-sealed Montecristo boxes across Europe.</p>
<h2>Which Montecristo cigar should you choose?</h2>
<p>Start with the classic <a href="/products/montecristo-montecristo-no-2">Montecristo No. 2</a> or the shorter <a href="/products/montecristo-no-4-box-25">Montecristo No. 4</a>. For a modern robusto, try the <a href="/products/montecristo-edmundo">Montecristo Edmundo</a>. The lighter Open line includes the <a href="/products/montecristo-open-eagle-dress-box-of-20">Montecristo Open Eagle</a>, and the premium Línea 1935 includes the <a href="/products/montecristo-linea-1935-dumas-box-20">Montecristo Línea 1935 Dumas</a>.</p>
<h2>Related collections</h2>
<p>Read the <a href="/pages/montecristo-cuban-cigars-brand-history-logo">Montecristo history and logo explained</a>, or explore <a href="/collections/modern-special-releases-cuban-cigars-europe">Modern Special Releases</a> and our <a href="/collections/prestige-cuban-cigars-collection">Prestige Cuban cigars</a>.</p>
<p><em>For adults aged 18 and over only.</em></p>
```

**Partagás** (`partagas-cuban-cigars-collection`, 165 words)
```html
<p><strong>Partagás is one of Cuba's oldest and most full-bodied cigar brands</strong>, founded in Havana in 1845 by Jaime Partagás. Its earthy, spicy blends made the Serie D No. 4 the benchmark Cuban robusto. Cigars Europe ships authentic, factory-sealed Partagás boxes across Europe.</p>
<h2>Which Partagás cigar should you choose?</h2>
<p>The <a href="/products/partagas-serie-d-no-4">Partagás Serie D No. 4</a> is the classic choice. For a longer smoke, try the double corona <a href="/products/partagas-lusitanias">Partagás Lusitanias</a>, or the thicker <a href="/products/partagas-serie-e-no-2-box-of-25-sbn-limited">Partagás Serie E No. 2</a>. Collectors look to the aged <a href="/products/partagas-lusitanias-gran-reserva-cosecha-2007">Partagás Lusitanias Gran Reserva Cosecha 2007</a> and the modern <a href="/products/partagas-linea-maestra-maestro-box-of-20-lacquered-boite-nature-box">Partagás Línea Maestra Maestro</a>.</p>
<h2>Related collections</h2>
<p>Read the <a href="/pages/partagas-cuban-cigars-brand-history-logo">Partagás history and logo explained</a>, or explore the full-bodied <a href="/collections/bolivar-cuban-cigars">Bolívar Cuban cigars</a>, the <a href="/collections/reserve-series">Reserva Series</a> and <a href="/collections/la-casa-del-habanos-editions">La Casa del Habano exclusives</a>.</p>
<p><em>For adults aged 18 and over only.</em></p>
```

### 3c. Theme code (drafts; write to an unpublished theme only when the apply prompt names it)

**T1 (COLL-009), `layout/theme.liquid` `<title>`:** stop adding the shop name to titles that already carry a brand.
```liquid
<title>
  {{- page_title -}}
  {%- if current_tags %} &ndash; tagged "{{ current_tags | join: ', ' }}"{% endif -%}
  {%- if current_page != 1 %} &ndash; Page {{ current_page }}{% endif -%}
  {%- assign t = page_title | downcase -%}
  {%- unless t contains 'cigars europe' or t contains 'cigarseurope' %} | Cigars Europe{% endunless -%}
</title>
```

**T2 (COLL-026), new `snippets/collection-schema.liquid`**, rendered in the collection template (`{% render 'collection-schema' %}`):
```liquid
{%- if template.name == 'collection' and collection.handle != 'all' -%}
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "CollectionPage",
      "@id": {{ canonical_url | append: '#collection' | json }},
      "url": {{ canonical_url | json }},
      "name": {{ collection.title | json }},
      "description": {{ collection.description | strip_html | strip_newlines | truncate: 300 | json }},
      "isPartOf": { "@type": "WebSite", "name": "Cigars Europe", "url": {{ shop.url | json }} },
      "mainEntity": {
        "@type": "ItemList",
        "numberOfItems": {{ collection.products_count }},
        "itemListElement": [
          {%- for product in collection.products limit: 24 -%}
          { "@type": "ListItem", "position": {{ forloop.index }}, "url": {{ shop.url | append: product.url | json }}, "name": {{ product.title | json }} }{% unless forloop.last %},{% endunless %}
          {%- endfor -%}
        ]
      }
    },
    {
      "@type": "BreadcrumbList",
      "itemListElement": [
        { "@type": "ListItem", "position": 1, "name": "Home", "item": {{ shop.url | json }} },
        { "@type": "ListItem", "position": 2, "name": "Collections", "item": {{ shop.url | append: '/collections' | json }} },
        { "@type": "ListItem", "position": 3, "name": {{ collection.title | json }}, "item": {{ shop.url | append: collection.url | json }} }
      ]
    }
  ]
}
</script>
{%- endif -%}
```

**T3 (COLL-027), `/collections/all` title and meta.** Put this in `theme.liquid` before the existing meta logic:
```liquid
{%- if template.name == 'collection' and collection.handle == 'all' -%}
  {%- assign page_title = 'All Cuban Cigars and Accessories' -%}
  {%- assign page_description = 'Browse every authentic Cuban cigar at Cigars Europe, from Cohiba, Montecristo and Partagás to humidors and cutters, delivered across Europe.' -%}
{%- endif -%}
```

## 4. NEEDS OWNER
1. **Founding year:** 20 places say "since 2004"; Habanos Specialist Exclusives says "Since 2016". Which is true? Until confirmed, all proposed copy leaves the year out.
2. **Empty published collections:** farm-rolled-cuban-cigars, combinaciones, habanos-specialist-exclusives, luxury-hotels, vintage-cuban-cigars, cuban-cigar-singles. Stock each one, or unpublish it in Shopify admin? The last three are in the header menu or linked from other pages.
3. **Strength collections:** descriptions link to Light, Light-to-Medium, Medium, Medium-to-Full and Value collections that don't exist. Create them? They would be useful for "medium-bodied Cuban cigars" searches, but they need a strength tag on each product.
4. **Near-duplicates:** Prestige, Modern Special Releases and Limited Editions overlap ("ultra-premium Cuban cigars"). Confirm the primary keyword for each, e.g. Prestige = ultra-premium regular production, Modern = Línea 1935, Maduro 5 and Línea Maestra, Limited = Edición Limitada only.
5. **Collection images:** approve using the existing brand-logo files as collection images (COLL-033).
6. **Hoyo de Monterrey and José L. Piedra** have no brand-history page; `/pages/hoyo-de-monterrey-cuban-cigars-brand-history-logo` redirects to H. Upmann.

## 5. Handed to other agents
- **technical:** COLL-004 redirects (broken targets; the 17-hop monthly-deals chain); T1 title suffix; og:title should use the SEO title; an `<img>` with `src` = page URL and no alt on every page; 11 `cigarseurope-eu.myshopify.com` references in rendered HTML (app scripts, plus a link to `cigarseurope-eu.myshopify.com/pages/about-us-your-cigar-store`).
- **info-pages:** the redirect `/pages/hoyo-de-monterrey-cuban-cigars-brand-history-logo` → H. Upmann page (wrong brand); `/pages/rafael-gonzalez-cuban-cigar-logo-symbolism-trivia` → San Cristóbal page (wrong brand); the `/collections` meta says "since 2004" (theme or shop meta).
- **products:** active `copy-of-*` handles (e.g. `copy-of-cohiba-siglo-v`, `copy-of-punch-punch-punch-tubos-box-of-10-dress-box`), `omeo-y-julieta-churchills-box-25` (typo handle), `https-www-cigarseurope-eu-collections-…-box-of-25` (URL as handle); vendor fields hold supplier codes ("Cigarseurope.eu-III"), not the maker.
