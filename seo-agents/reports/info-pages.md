# Info & footer pages: SEO audit (ceu-seo-info-pages)

Mode: AUDIT (read-only). Date: 2026-12-16. Nothing on the store was changed.
Sources: Admin GraphQL (43 pages, 5 shop policies, menus, URL redirects, shop address) and the live HTML of 17 URLs (contact, about, FAQ, terms, HQ, GDPR/CCPA hub, GDPR, CCPA, safe-online-shopping, brands, `/pages/page`, H. Upmann logo page, 4 policies, plus the `/pages/data-sharing-opt-out` and `/pages/corporate-office` 404 checks). The budget was cut partway through, so this report is kept short: fact conflicts plus the fix table. The 24 brand-logo pages were checked from admin data only.

## 1. Summary
- **Pages checked:** 43 `/pages/*` (36 published) and 5 policies, plus the theme footer and menus.
- **Issues by severity:** Critical 3 · High 9 · Medium 16 · Low 1 (29 fix rows, plus Low notes).
- **Top 3 fixes:**
  1. INFO-001: the sitewide footer "About Us" link points to `cigarseurope-eu.myshopify.com`.
  2. INFO-003: `/pages/data-sharing-opt-out` (the "Your Privacy Choices" page linked twice from the Privacy policy and from the footer menu) is unpublished and returns 404.
  3. INFO-010/011: company facts conflict across pages: entity, HQ country, email, phone and payment methods (see §2).
- **Sitewide finding (for the technical agent):** no page has FAQPage, AboutPage or ContactPage JSON-LD. Every page has only the theme's Organization block.

## 2. Fact conflicts (each is NEEDS OWNER; no winner picked)
| # | Fact | Where / exact text |
|---|---|---|
| F1 | Company name / entity | Footer (every page): "CIGARS EUROPE, INC." (twice, including the age notice). FAQ: "E-Tailfulfillments Limited, the Hong Kong company that operates Cigars Europe". HQ page and Contact policy: "E-Tailfulfillments Limited". About: "an independent European cigar house". |
| F2 | HQ location | `/pages/belgium-corporate-office`: title_tag "www.cigarseurope.eu U.S. Head Quarters /Office Newark, Delaware"; H1 "OUR HONG KONG HEADQUARTERS"; handle says Belgium. Contact page: "Call us in our support center in Belgium (Europe)". |
| F3 | Postcode | Shop address and Privacy policy: "Hong Kong, HK, 19808" (19808 is a Delaware ZIP code). HQ page: "Hong Kong - 122001". Hong Kong does not use postcodes. |
| F4 | Email | Contact page: "cs@cigarseurope.eu". Footer, FAQ, Terms and policies: "info@cigarseurope.eu". HQ page: "info@e-tailfulfillment.com". |
| F5 | Phone | Shown everywhere as +32 466901888, but the Contact page `tel:` link dials "00 32 460200044". Privacy policy: "please call  or email us" (the number is missing). |
| F6 | Payment methods | FAQ: "SWIFT and EURO-SEPA transfers for EU customers, and GBP or HKD transfers for customers outside the EU". `/pages/safe-online-shopping`: "exclusively accepting payments via EURO-SEPA Bank Transfers" through "EU-regulated banking partners". |
| F7 | Founding year | About and FAQ: founder sourcing "since 2004", store opened "June 2021". Footer: "© 2004 - 2026", which suggests the site dates from 2004. |
| F8 | Refused or returned parcels | FAQ: "If a package is returned because duties were not paid, a $55 restocking fee applies" (implies a refund less $55). Terms 3.3: "Customers who refuse to pay customs duties and abandon shipments will not be refunded." The $55 fee appears in no policy. |
| F9 | Sealed boxes | FAQ: "Boxes ship sealed by default. Our distributor may open some boxes on arrival… If you want a sealed box only, say so at checkout." Refund policy: "If you request a sealed box, we cannot inspect it before dispatch", which implies boxes are not sealed by default. |
| F10 | Lost parcels | FAQ: lost "after 24 business days"; "Packages marked as delivered but later stolen are not refunded." Shipping policy has neither rule. Delivery time "7 to 8 business days" appears only in the FAQ. |
| F11 | Countries served | Contact link title: "Germany, Spain, France, Finland, Switzerland, Montenegro, UK, Portugal, Italy, Hungary". About: "Europe and selected international markets". FAQ: no USA. There is no list in the Shipping policy. |
| F12 | Support hours timezone | Contact: "9:00 AM – 6:00 PM (CET / GMT+2)". CET is GMT+1; CEST is GMT+2. |

**Wording to use once the owner confirms** (fill in the brackets): "Cigars Europe (CigarsEurope.eu) is operated by [ENTITY], [ADDRESS]. Email [EMAIL], WhatsApp and phone [NUMBER]. We accept [PAYMENT METHODS]. Our founder has sourced Cuban cigars since 2004, and the online store opened in June 2021." Use the same sentence in the About, Contact and FAQ pages, the footer and the Contact policy.

## 3. Fix table
| ID | Sev | URL | Object GID | Field | Current value | Proposed value | Reason | apply |
|---|---|---|---|---|---|---|---|---|
| INFO-001 | Critical | all pages (footer "LET US HELP YOU") | theme footer section | link href | `https://cigarseurope-eu.myshopify.com/pages/about-us-your-cigar-store` | `/pages/about-cigars-europe` (see theme code T1) | myshopify link, and a redirect hop on every page | theme-code |
| INFO-002 | High | footer | theme footer section | link hrefs | `/pages/terms-of-use` (1 redirect), `/pages/faq` (2-hop chain) | `/pages/www-cigarseurope-eu-pages-cuban-cigar-terms-of-use`, `/pages/cuban-cigar-faq`; also add the Shipping, Refund and Privacy policy links (T1) | redirect chains; the policies are not linked from the footer | theme-code |
| INFO-003 | Critical | /pages/data-sharing-opt-out | gid://shopify/Page/112238199004 | isPublished | false (404) | true | Privacy policy links to it twice and it is in the footer menu; the opt-out page is legally required for US-state privacy rights | shopify-api |
| INFO-004 | Critical | /pages/contact-us | gid://shopify/Page/81431527576 | body links | `href="https://mail.google.com/"`, `href="https://web.whatsapp.com/"`, `href="tel:00%2032%20460200044"` | `href="mailto:cs@cigarseurope.eu"`, `href="https://wa.me/32466901888"`, `href="tel:+32466901888"` (the number pending owner confirmation, F5) | the contact links do not reach the business | shopify-api |
| INFO-005 | High | /pages/contact-us | gid://shopify/Page/81431527576 | global.title_tag / description_tag | none (the meta description is built from the body text) | `Contact Cigars Europe \| Email, WhatsApp & Phone` / `Contact Cigars Europe about orders, payment or shipping by email, WhatsApp, phone or the contact form. Support Monday to Friday, 9:00 to 18:00 CET.` | missing title and meta | shopify-api |
| INFO-006 | Medium | /pages/contact-us | gid://shopify/Page/81431527576 | title (H1) | `CONTACT US \| Contact Cigars Europe` | `Contact Cigars Europe` | pipe character and caps in the H1 | shopify-api |
| INFO-007 | Medium | /pages/contact-us | gid://shopify/Page/81431527576 | img alt (6 icons) and hours | `alt=""`; `(CET / GMT+2)` | alts `Email`, `WhatsApp`, `Instagram`, `Facebook Messenger`, `X (Twitter)`, `Phone`; `(Central European Time, CET/CEST)` | empty alts; wrong timezone (F12) | shopify-api |
| INFO-008 | High | /pages/cuban-cigar-faq | gid://shopify/Page/80607346840 | title_tag / description_tag | 63 chars / 168 chars | `Cuban Cigar FAQ: Ordering & Shipping \| Cigars Europe` / `Answers on ordering Cuban cigars from Cigars Europe: bank transfer payment, delivery times, customs duties, returns, authenticity and order tracking.` | too long | shopify-api |
| INFO-009 | High | /pages/cuban-cigar-faq | gid://shopify/Page/80607346840 | JSON-LD | none | FAQPage block (T2), word for word from the visible Q&A | rich results and GEO | theme-code |
| INFO-010 | High | sitewide footer, About, HQ, Contact | theme footer; gid://shopify/Page/80909992088; gid://shopify/Page/88398364824 | entity, location and email facts | see F1–F4 | owner decides, then apply the template sentence in §2 | conflicting company facts | owner |
| INFO-011 | High | /pages/safe-online-shopping | gid://shopify/Page/81388011672 | body / payment facts | "exclusively accepting payments via EURO-SEPA Bank Transfers… EU-regulated banking partners" | owner confirms F6; interim neutral wording: `Cigars Europe accepts payment by bank transfer only. After checkout, the bank details for your order are sent to you by email. Once payment is confirmed, your cigars ship with full tracking.` | contradicts the FAQ | owner |
| INFO-012 | Medium | /pages/safe-online-shopping | gid://shopify/Page/81388011672 | title (H1) / title_tag / description_tag | `INSIGHTS INTO OUR SECURE ONLINE PAYMENT SYSTEM AND PRIVACY POLICY` / 59 chars / 184 chars | `Secure Payment by Bank Transfer` / `Secure Payment by Bank Transfer \| Cigars Europe` / `How payment works at Cigars Europe: place your order, receive bank details by email, pay by bank transfer, then your cigars ship with tracking.` | H1 does not match the topic; meta too long; emojis in headings | shopify-api |
| INFO-013 | High | /pages/belgium-corporate-office | gid://shopify/Page/88398364824 | title_tag / description_tag | `www.cigarseurope.eu U.S. Head Quarters /Office Newark, Delaware` / none | `Company Details & Registered Office \| Cigars Europe` / `Company details for Cigars Europe, operated by E-Tailfulfillments Limited (company no. 3128993), with registered office address and an enquiry form.` | wrong country in the title (F2); no meta | shopify-api |
| INFO-014 | Medium | /pages/belgium-corporate-office | gid://shopify/Page/88398364824 | body | `Hong Kong - 122001` … `Email: info@e-tailfulfillment.com` | remove ` - 122001`; email per the owner (F3, F4) | invalid postcode; third email address | owner |
| INFO-015 | Medium | /pages/about-cigars-europe | gid://shopify/Page/80909992088 | description_tag | 184 chars | `Cigars Europe supplies authentic Cuban cigars to collectors, with careful storage and discreet delivery. Online store since June 2021.` | too long | shopify-api |
| INFO-016 | Medium | /pages/about-cigars-europe | gid://shopify/Page/80909992088 | body | 40 ChatGPT `data-start`/`data-end` attributes; H2 "About Cigars Europe" repeats the H1; headings wrapped in `<strong>`; "fulfillment" | strip every ` data-start="\d+"` and ` data-end="\d+"`; delete the first `<h2>…About Cigars Europe…</h2>`; change `<h3><strong>X</strong></h3>` to `<h2>X</h2>`; "fulfillment" → "fulfilment" | AI leftovers, heading levels, British English | shopify-api |
| INFO-017 | Medium | /pages/about-cigars-europe | gid://shopify/Page/80909992088 | title (H1) | `About Us – Cigars Europe` | `About Cigars Europe` | cleaner H1 that matches the title | shopify-api |
| INFO-018 | Medium | /pages/about-cigars-europe, /pages/contact-us | gid://shopify/Page/80909992088, gid://shopify/Page/81431527576 | JSON-LD | Organization only | AboutPage and ContactPage blocks (T2) | schema required by the playbook | theme-code |
| INFO-019 | High | /pages/www-cigarseurope-eu-pages-cuban-cigar-terms-of-use and /policies/terms-of-service | gid://shopify/Page/86744498328; ShopPolicy/41902375132 | email link | `<a href="https://mail.google.com/">info@cigarseurope.eu</a>` | `<a href="mailto:info@cigarseurope.eu">info@cigarseurope.eu</a>` | broken email link | shopify-api (page); owner (policy) |
| INFO-020 | Medium | /pages/www-…-terms-of-use | gid://shopify/Page/86744498328 | title_tag / description_tag | 76 / 226 chars | `Terms of Use \| Cigars Europe` / `Terms of Use for buying Cuban cigars from Cigars Europe: age requirement, customs and import duties, guaranteed delivery, returns and fraud prevention.` | too long | shopify-api |
| INFO-021 | Medium | /policies/terms-of-service | ShopPolicy/41902375132 | body | starts `<div class="section-header text-center"><h1>TERMS OF USE – CIGARS EUROPE</h1></div>` | remove that div | two H1s on the policy page | owner |
| INFO-022 | High | /policies/refund-policy, /policies/terms-of-service | ShopPolicy/41902342364 | legal review | "ALL SALES ARE FINAL" | owner and legal review against the EU 14-day withdrawal right for distance sales; no rewrite proposed | possible legal non-compliance | owner |
| INFO-023 | Medium | /policies/shipping-policy | ShopPolicy/41902407900 | body | no delivery times, countries, couriers, costs or lost-parcel rule | owner adds: `Delivery takes an estimated [7 to 8] business days. We ship to [COUNTRIES] with [DHL, FedEx, Swiss Post or Magyar Posta]. A parcel counts as lost after [24] business days without tracking updates.` | thin policy; FAQ facts missing (F10, F11) | owner |
| INFO-024 | Medium | /pages/all-cuban-cigar-brands | gid://shopify/Page/81266245784 | body, title_tag, description_tag | 27 logos with `alt=""`, links via 2–3-hop redirects (`/collections/san-cristobal-de-la-habana` lands on Rafael González); 0 words; no SEO fields | rewrite each `href` to the live handle (`/collections/bolivar-cuban-cigars`, `cohiba-cuban-cigars`, `cuaba-cuban-cigars`, `diplomaticos-cuban-cigars`, `el-rey-del-mundo-cuban-cigars`, `fonseca-cuban-cigars`, `h-upmann-cuban-cigars`, `hoyo-de-monterrey-cuban-cigars`, `jose-l-piedra-cuban-cigars`, `juan-lopez-cuban-cigars`, and `<brand>-cuban-cigars-collection` for the other 17, as in the header menu); each alt `<Brand> Cuban cigars logo`; add the intro `<p>Browse every Cuban cigar brand we stock. Choose a brand logo to see its cigars.</p>`; title `All Cuban Cigar Brands`; title_tag `All Cuban Cigar Brands A to Z \| Cigars Europe`; description `Browse every Cuban cigar brand at Cigars Europe, from Bolívar, Cohiba and Montecristo to Trinidad and Vegueros. Choose a brand to see its cigars.` | broken or wrong links, empty alts, thin page | shopify-api |
| INFO-025 | Medium | /pages/privacy-policy-gdpr-ccpa-compliance | gid://shopify/Page/94702829788 | body, title_tag, description_tag | 18 words, H3s only | prepend `<p>Cigars Europe respects your privacy rights. Read our <a href="/policies/privacy-policy">Privacy Policy</a>, or use the pages below to exercise your rights.</p>`; add `<p><a href="/pages/data-sharing-opt-out">Your Privacy Choices (opt out of data sharing)</a></p>`; title_tag `GDPR & CCPA Privacy Rights \| Cigars Europe`; description `How to exercise your GDPR (EU) and CCPA (California) privacy rights at Cigars Europe: access, correct, export or delete your personal data.` | thin hub page; no meta | shopify-api |
| INFO-026 | Medium | /pages/page, /pages/order-placed, /pages/order-reject, /pages/order-revise | gid://shopify/Page/103022821596, gid://shopify/Page/86993043608, gid://shopify/Page/86993076376, gid://shopify/Page/86993109144 | metafield `seo.hidden` | none (indexable: "." page; stale PayPal/Laybuy app pages) | `seo.hidden` = `1` (type integer) | thin and junk pages indexed; never unpublish | shopify-api |
| INFO-027 | Medium | /pages/h-upmann-cuban-cigars-brand-history-logo | gid://shopify/Page/118842720476 | title_tag / description_tag / img alt | H. Upmann SEO on a page whose H1 and body are about **Hoyo de Monterrey** | `Hoyo de Monterrey Logo: Meaning & History \| Cigars Europe` / `The Hoyo de Monterrey logo explained: gold and red detailing, the José Gener signature and what the design says about this refined Cuban cigar brand.` / alt `Hoyo de Monterrey Cuban cigar brand logo`. Handle rename: NEEDS OWNER | title mismatch | shopify-api |
| INFO-028 | Medium | /pages/vegas-robaina-cuban-cigar-logo-symbolism-trivia | gid://shopify/Page/118725247196 | body, title_tag, description_tag | placeholder line "Brand Logo Page Description"; no SEO fields | delete the placeholder line; `Vegas Robaina Cigar Logo: Meaning & History \| Cigars Europe` / `The Vegas Robaina logo explained: the gold portrait of grower Alejandro Robaina, ornate script and brown and gold colours of this Cuban cigar brand.` | placeholder text; no meta | shopify-api |
| INFO-029 | Low | 24 brand-logo pages (`*-cuban-cigars-brand-history-logo`, `symbolism-in-the-h-upmann-logo`, `a-closer-look-…`) | see admin list | body, img alt, title_tag | `data-start`/`data-end` attributes in 23 bodies; `alt=""` on every logo; title_tags 63–91 chars; descriptions 154–237 chars; `a-closer-look-…` has 0 words | strip ` data-start="\d+"`/` data-end="\d+"`; alt `<Brand> Cuban cigar brand logo`; title_tag pattern `<Brand> Cigar Logo: Meaning & History \| Cigars Europe` (≤60 chars; for long names drop "Cigar"); trim each description to ≤155 chars by cutting the trailing "Learn … at Cigars Europe." sentence | AI leftovers, alts, length | shopify-api |

Low-severity notes (no separate rows): US spelling on the logo pages and policies ("symbolizing", "flavor", "moldy"); emojis used as bullets in the policies; handle `belgium-corporate-office` does not match the page (renaming needs a 301 redirect, owner's choice); footer label "Our H.K. HQ" → "Company Details"; no age gate (the footer notice and Terms 2.1 give 18+, so the minimum is met).

## 4. Theme code
**T1: footer "LET US HELP YOU" rich-text block** (Theme editor → Footer → text block). Paste:
```html
<p><a href="/pages/about-cigars-europe">About Us</a></p>
<p><a href="/pages/contact-us">Contact Us</a></p>
<p><a href="/pages/belgium-corporate-office">Company Details</a></p>
<p><a href="/pages/cuban-cigar-faq">FAQ</a></p>
<p><a href="/policies/shipping-policy">Shipping Policy</a></p>
<p><a href="/policies/refund-policy">Returns &amp; Refunds</a></p>
<p><a href="/pages/www-cigarseurope-eu-pages-cuban-cigar-terms-of-use">Terms of Use</a></p>
<p><a href="/policies/privacy-policy">Privacy Policy</a></p>
<p><a href="/pages/privacy-policy-gdpr-ccpa-compliance">GDPR &amp; CCPA Compliance</a></p>
```
Entity line "CIGARS EUROPE, INC." stays until the owner answers F1. Age notice wording to use then: `Cigars Europe does not sell tobacco products to anyone under 18 or under the legal smoking age in their country.`

**T2: page JSON-LD** (end of `sections/main-page.liquid`, or `{% if request.page_type == 'page' %}` in `theme.liquid`):
```liquid
{%- if page.handle == 'cuban-cigar-faq' -%}
<script type="application/ld+json">
{
 "@context": "https://schema.org",
 "@type": "FAQPage",
 "mainEntity": [
  {
   "@type": "Question",
   "name": "What payment methods do you accept?",
   "acceptedAnswer": {
    "@type": "Answer",
    "text": "Cigars Europe accepts bank transfers only: SWIFT and EURO-SEPA transfers for EU customers, and GBP or HKD transfers for customers outside the EU. Credit cards are not accepted at the moment; we will tell customers if this changes. After making the transfer, email a screenshot and the remittance reference number to info@cigarseurope.eu together with your order number."
   }
  },
  {
   "@type": "Question",
   "name": "How will the charge appear on my bank statement?",
   "acceptedAnswer": {
    "@type": "Answer",
    "text": "Payments are received by E-Tailfulfillments Limited, the Hong Kong company that operates Cigars Europe."
   }
  },
  {
   "@type": "Question",
   "name": "How long does delivery take?",
   "acceptedAnswer": {
    "@type": "Answer",
    "text": "Delivery takes an estimated 7 to 8 business days. Tracking details are sent as soon as your order ships."
   }
  },
  {
   "@type": "Question",
   "name": "Do you guarantee delivery?",
   "acceptedAnswer": {
    "@type": "Answer",
    "text": "Yes. If a package is lost in transit with no tracking updates, we reship or refund it. A package counts as lost after 24 business days (Monday to Friday). Packages marked as delivered but later stolen are not refunded."
   }
  },
  {
   "@type": "Question",
   "name": "Which couriers do you use?",
   "acceptedAnswer": {
    "@type": "Answer",
    "text": "Orders ship with DHL, FedEx, Swiss Post or Magyar Posta (Hungary Post), depending on the destination."
   }
  },
  {
   "@type": "Question",
   "name": "Do you ship to the USA?",
   "acceptedAnswer": {
    "@type": "Answer",
    "text": "No. Cuban cigars cannot legally be imported into the United States, so Cigars Europe does not ship to the USA."
   }
  },
  {
   "@type": "Question",
   "name": "Who pays customs duties and import taxes?",
   "acceptedAnswer": {
    "@type": "Answer",
    "text": "The buyer pays any customs duties or import taxes. Rules differ by country, so check your local limits before ordering. If a package is returned because duties were not paid, a $55 restocking fee applies."
   }
  },
  {
   "@type": "Question",
   "name": "Do you accept returns?",
   "acceptedAnswer": {
    "@type": "Answer",
    "text": "Returns are accepted only if cigars arrive damaged or mouldy. In that case we offer a partial refund or credit, or a full refund after the box is returned and inspected. We do not refund for taste, draw, construction or aroma. Cuban cigars are a natural product, and some variation between boxes is normal."
   }
  },
  {
   "@type": "Question",
   "name": "Are your cigars authentic Cuban cigars?",
   "acceptedAnswer": {
    "@type": "Answer",
    "text": "Yes. Every cigar is a genuine Habanos S.A. product made in Cuba. Boxes carry the Habanos warranty seal and a box code that you can check on the official Habanos website. Cigars are stored at controlled temperature and humidity until they ship."
   }
  },
  {
   "@type": "Question",
   "name": "Do you open boxes before shipping?",
   "acceptedAnswer": {
    "@type": "Answer",
    "text": "Boxes ship sealed by default. Our distributor may open some boxes on arrival for a quality check. If you want a sealed box only, say so at checkout."
   }
  },
  {
   "@type": "Question",
   "name": "What does Cigars Europe specialise in?",
   "acceptedAnswer": {
    "@type": "Answer",
    "text": "Cigars Europe specialises in limited editions, special and regional releases, vintage and rare Cuban cigars, including boxes priced above $1,000. Our founder has sourced Cuban cigars since 2004, and the CigarsEurope.eu online store opened in June 2021."
   }
  },
  {
   "@type": "Question",
   "name": "Is it safe to buy from Cigars Europe?",
   "acceptedAnswer": {
    "@type": "Answer",
    "text": "Yes. The website uses SSL encryption, and payment is made by bank transfer, so no card details are stored on the site."
   }
  },
  {
   "@type": "Question",
   "name": "Can you cancel an order?",
   "acceptedAnswer": {
    "@type": "Answer",
    "text": "Yes. We cancel orders that appear fraudulent or break our terms of use."
   }
  },
  {
   "@type": "Question",
   "name": "Can I track my order?",
   "acceptedAnswer": {
    "@type": "Answer",
    "text": "Yes. Tracking information is emailed when the order ships."
   }
  },
  {
   "@type": "Question",
   "name": "Why doesn’t Cigars Europe use Google or social media reviews?",
   "acceptedAnswer": {
    "@type": "Answer",
    "text": "Cigars Europe keeps customer feedback direct, voluntary and private. We do not take part in incentivised or algorithm-driven review platforms, because premium cigars are best judged by personal experience rather than public star ratings. If you would like to share feedback, we welcome it at info@cigarseurope.eu."
   }
  }
 ]
}
</script>
{%- elsif page.handle == 'about-cigars-europe' -%}
<script type="application/ld+json">
{"@context":"https://schema.org","@type":"AboutPage","name":"About Cigars Europe","url":"{{ shop.url }}/pages/about-cigars-europe","about":{"@type":"Organization","name":"Cigars Europe","url":"{{ shop.url }}","email":"{{ shop.email }}","foundingDate":"2021-06"}}
</script>
{%- elsif page.handle == 'contact-us' -%}
<script type="application/ld+json">
{"@context":"https://schema.org","@type":"ContactPage","name":"Contact Cigars Europe","url":"{{ shop.url }}/pages/contact-us","mainEntity":{"@type":"Organization","name":"Cigars Europe","url":"{{ shop.url }}","contactPoint":{"@type":"ContactPoint","contactType":"customer service","email":"{{ shop.email }}","telephone":"+32-466-901888","availableLanguage":"en","hoursAvailable":{"@type":"OpeningHoursSpecification","dayOfWeek":["Monday","Tuesday","Wednesday","Thursday","Friday"],"opens":"09:00","closes":"18:00"}}}}
</script>
{%- endif -%}
```
If the owner changes the FAQ answers (F8, F9, F10), regenerate the FAQPage block so it stays word for word. `foundingDate` follows the "store opened June 2021" fact; the owner may prefer to omit it (F7).

## 5. NEEDS OWNER
1. F1: legal entity and trading name ("Cigars Europe, Inc." vs "E-Tailfulfillments Limited"), and whether to keep "independent European cigar house".
2. F2/F3: HQ and support location (Hong Kong / Belgium / USA) and the correct postal address (19808 and 122001 are both wrong for Hong Kong).
3. F4: one customer email (info@ or cs@); whether to keep info@e-tailfulfillment.com.
4. F5: the correct phone/WhatsApp number (+32 466901888 vs +32 460200044).
5. F6: accepted payment methods (SEPA only, or SWIFT/GBP/HKD as well).
6. F8–F10: the $55 restocking fee; sealed or inspected boxes by default; lost-parcel rule and delivery times for the Shipping policy.
7. F11: list of countries served.
8. INFO-022: legal review of "ALL SALES ARE FINAL" for EU consumers; whether to add an EU legal notice (imprint).
9. Handle renames: `h-upmann-cuban-cigars-brand-history-logo` (Hoyo content) and `belgium-corporate-office`.

## 6. Handed to other agents
- **technical:** the theme appends " – Cigarseurope.eu" to every `<title>`, which pushes most titles past 60 characters. "Just added to your cart" and "Hi there" (cart drawer and chat widget) render as H2s on every page. The policy pages have no meta description. Broken redirects: `/pages/corporate-office` → `/pages/cigars-europe-corporate-office` (404); `/pages/rafael-gonzalez-cuban-cigar-logo-symbolism-trivia` → the San Cristóbal page (wrong target); `/pages/faq` is a 2-hop chain.
- **collections:** `/collections/san-cristobal-de-la-habana` redirects to the Rafael González collection; `/collections/romeo-y-julieta` and `/collections/el-rey-del-mundo-cigars` are 3-hop chains; most of the old `*-cigars` handles are 2-hop chains.
- **home:** footer "© 2004 - 2026" plus a second "© 2026"; the footer menu `footer` holds only the opt-out link.
