# Product pages SEO audit (ceu-seo-products), AUDIT mode, 2026-12-16

## 1. Summary

- Products checked: **315 active** (full GraphQL export). Live pages scraped: 12 (the playbook asked for at least 8; the coordinator later capped it at 3, but the 12 were already done).
- Fix rows: **1873**. Critical 2 (theme-level, below) / High 770 / Medium 900 / Low 203.
- By type: SEO title 293, meta description 299, vendor 304, image alt 687, productType 270, copy-of handles 12, title status/typo 7, no image 1. Plus 265 descriptions that open with "Brief Introduction:" (grouped, not itemised, because of the budget cap).
- The full paste-ready value for every row is in `seo-agents/reports/products-fixes.json` (fields: id, gid, handle, field, current, proposed, severity, reason, apply). Image alt rows give the MediaImage GID in `field`.

**Top 3 fixes**
1. **PROD-T01 (Critical, theme-code):** every product page outputs **5 Product JSON-LD blocks**. Two hard-code `brand: Raching`, and one also adds humidor `additionalProperty` (capacity 2,000–2,500 cigars, W595×D680×H1790 mm) to **every cigar**. The other three use the vendor, which is a supplier code. Fix: keep one block (see section 3).
2. **Missing SEO meta on 237 products / missing SEO title on 232:** Shopify then falls back to the body text, so Google shows "Brief Introduction: …" as the snippet (confirmed live on jose-l-piedra-brevas, bolivar-belicosos-finos, partagas-presidentes and others). Paste-ready values are in the JSON.
3. **Vendor = supplier code on 304 products** (`Cigarseurope.eu`, `Cigarseurope.eu-Habanos S.A-II`, `-III`, `-DJ-IV`, `Raching Technology Co Ltd`…). The proposed value is the real cigar brand. **Before applying**, confirm the vendor is not used for supplier or dropship routing (see NEEDS OWNER).

## 2. Fix table (High rows: missing SEO title/meta, and vendor; Medium/Low rows are in the JSON only)

| ID | Sev | Handle | Field | Current | Proposed | apply |
|---|---|---|---|---|---|---|
| PROD-0001 | High | bolivar-belicosos-finos | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Bolívar Belicosos Finos: Cuban cigar, full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe (Dress). 18+ only. | shopify-api |
| PROD-0002 | High | bolivar-belicosos-finos | vendor | Cigarseurope.eu-Habanos S.A.-II | Bolívar | shopify-api |
| PROD-0006 | High | bolivar-belicosos-finos-slb | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Bolívar Belicosos Finos, Box of 25 | shopify-api |
| PROD-0007 | High | bolivar-belicosos-finos-slb | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Bolívar Belicosos Finos: Cuban cigar, full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe (SLB). 18+ only. | shopify-api |
| PROD-0008 | High | bolivar-belicosos-finos-slb | vendor | Cigarseurope.eu | Bolívar | shopify-api |
| PROD-0012 | High | bolivar-tubos-no-2-box-of-25-tubos | vendor | Cigarseurope.eu | Bolívar | shopify-api |
| PROD-0013 | High | bolivar-tubos-no-3-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Bolívar Tubos No.3, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0014 | High | bolivar-tubos-no-3-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Bolívar Tubos No.3: Cuban cigar, full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0015 | High | bolivar-tubos-no-3-box-of-25 | vendor | Cigarseurope.eu | Bolívar | shopify-api |
| PROD-0019 | High | bolivar-coronas-gigantes-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Bolívar Coronas Gigantes, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0020 | High | bolivar-coronas-gigantes-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Bolívar Coronas Gigantes: Cuban cigar, medium to full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0021 | High | bolivar-coronas-gigantes-box-of-25 | vendor | Cigarseurope.eu | Bolívar | shopify-api |
| PROD-0024 | High | bolivar-coronas-junior-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Bolívar Coronas Junior, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0025 | High | bolivar-coronas-junior-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Bolívar Coronas Junior: Cuban cigar, medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0026 | High | bolivar-coronas-junior-box-of-25 | vendor | Cigarseurope.eu | Bolívar | shopify-api |
| PROD-0030 | High | bolivar-petit-coronas | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Bolívar Petit Coronas, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0031 | High | bolivar-petit-coronas | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Bolívar Petit Coronas: Cuban cigar from Habanos S.A. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0032 | High | bolivar-petit-coronas | vendor | Cigarseurope.eu | Bolívar | shopify-api |
| PROD-0035 | High | bolivar-royal-coronas-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Bolívar Royal Coronas, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0036 | High | bolivar-royal-coronas-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Bolívar Royal Coronas: Cuban cigar, medium to full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0037 | High | bolivar-royal-coronas-box-of-25 | vendor | Cigarseurope.eu | Bolívar | shopify-api |
| PROD-0042 | High | cohiba-behike-bhk-54-box-10-lacquered-boite-nature | vendor | Cigarseurope.eu-III | Cohiba | shopify-api |
| PROD-0049 | High | cohiba-behike-bhk-56-box-of-10-lacquered-boite-nature | vendor | Cigarseurope.eu-III | Cohiba | shopify-api |
| PROD-0060 | High | cohiba-lanceros-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cohiba Lanceros, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0061 | High | cohiba-lanceros-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cohiba Lanceros: Cuban cigar from Habanos S.A. Box of 25, genuine Habanos with warranty seal, from Cigars Europe (Varnished Boîte Nature Box). 18+ only. | shopify-api |
| PROD-0062 | High | cohiba-lanceros-box-of-25 | vendor | Cigarseurope.eu-III | Cohiba | shopify-api |
| PROD-0067 | High | cohiba-lanceros-5x5-packs | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cohiba Lanceros, Box of 25 | shopify-api |
| PROD-0068 | High | cohiba-lanceros-5x5-packs | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cohiba Lanceros: Cuban cigar from Habanos S.A. Box of 25, genuine Habanos with warranty seal, from Cigars Europe (5x5's Pack). 18+ only. | shopify-api |
| PROD-0069 | High | cohiba-lanceros-5x5-packs | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-0073 | High | cohiba-maduro-5-magicos-box-of-10 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cohiba Maduro 5 Magicos, Box of 10 \| Cigars Europe | shopify-api |
| PROD-0074 | High | cohiba-maduro-5-magicos-box-of-10 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cohiba Maduro 5 Magicos: Cuban cigar from Habanos S.A. Box of 10, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0075 | High | cohiba-maduro-5-magicos-box-of-10 | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-0080 | High | cohiba-maduro-5-magicos-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cohiba Maduro 5 Magicos, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0081 | High | cohiba-maduro-5-magicos-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cohiba Maduro 5 Magicos: Cuban cigar from Habanos S.A. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0082 | High | cohiba-maduro-5-magicos-box-of-25 | vendor | Cigarseurope.eu-III | Cohiba | shopify-api |
| PROD-0087 | High | cohiba-panetelas-box-of-25-5x5-packs | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cohiba Panetelas, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0088 | High | cohiba-panetelas-box-of-25-5x5-packs | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cohiba Panetelas: Cuban cigar from Habanos S.A. Box of 25, genuine Habanos with warranty seal, from Cigars Europe (5X5s Pack). 18+ only. | shopify-api |
| PROD-0089 | High | cohiba-panetelas-box-of-25-5x5-packs | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-0094 | High | copy-of-cohiba-panetelas-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cohiba Panetelas, Box of 25 | shopify-api |
| PROD-0095 | High | copy-of-cohiba-panetelas-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cohiba Panetelas: Cuban cigar from Habanos S.A. Box of 25, genuine Habanos with warranty seal, from Cigars Europe (Varnished Boîte Nature Box). 18+ only. | shopify-api |
| PROD-0096 | High | copy-of-cohiba-panetelas-box-of-25 | vendor | Cigarseurope.eu-DJ-IV | Cohiba | shopify-api |
| PROD-0102 | High | cohiba-piramide-extra-box-of-10 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cohiba Pirámides Extra Tubos, Box of 6 \| Cigars Europe | shopify-api |
| PROD-0103 | High | cohiba-piramide-extra-box-of-10 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cohiba Pirámides Extra Tubos: Cuban cigar from Habanos S.A. Box of 6, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0104 | High | cohiba-piramide-extra-box-of-10 | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-0109 | High | cohiba-piramide-extra-box-of-11 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cohiba Pirámides Extra, Box of 10 \| Cigars Europe | shopify-api |
| PROD-0110 | High | cohiba-piramide-extra-box-of-11 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cohiba Pirámides Extra: Cuban cigar from Habanos S.A. Box of 10, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0111 | High | cohiba-piramide-extra-box-of-11 | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-0116 | High | cohiba-maduro-5-secretos-box-of-10 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cohiba Maduro 5 Secretos, Box of 10 \| Cigars Europe | shopify-api |
| PROD-0117 | High | cohiba-maduro-5-secretos-box-of-10 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cohiba Maduro 5 Secretos: Cuban cigar, full strength. Box of 10, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0118 | High | cohiba-maduro-5-secretos-box-of-10 | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-0122 | High | copy-of-cohiba-maduro-5-secretos-box-of-10 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cohiba Maduro 5 Secretos, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0123 | High | copy-of-cohiba-maduro-5-secretos-box-of-10 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cohiba Maduro 5 Secretos: Cuban cigar, full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0124 | High | copy-of-cohiba-maduro-5-secretos-box-of-10 | vendor | Cigarseurope.eu-DJ-IV | Cohiba | shopify-api |
| PROD-0130 | High | cohiba-siglo-i-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cohiba Siglo I, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0131 | High | cohiba-siglo-i-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cohiba Siglo I: Cuban cigar from Habanos S.A. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0132 | High | cohiba-siglo-i-box-of-25 | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-0137 | High | cohiba-siglo-i | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cohiba Siglo I (Tubos) \| Cigars Europe | shopify-api |
| PROD-0138 | High | cohiba-siglo-i | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cohiba Siglo I (Tubos): Cuban cigar from Habanos S.A. Boxed, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0139 | High | cohiba-siglo-i | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-0148 | High | cohiba-siglo-ii-5x5-packs | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-0154 | High | cohiba-siglo-iii-slb-box-25 | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-0159 | High | cohiba-siglo-iv | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cohiba Siglo IV, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0160 | High | cohiba-siglo-iv | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cohiba Siglo IV: Cuban cigar from Habanos S.A. Box of 25, genuine Habanos with warranty seal, from Cigars Europe (SLB). 18+ only. | shopify-api |
| PROD-0161 | High | cohiba-siglo-iv | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-0166 | High | cohiba-siglo-iv-5x5-packs | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cohiba Siglo IV, Box of 25 | shopify-api |
| PROD-0167 | High | cohiba-siglo-iv-5x5-packs | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cohiba Siglo IV: Cuban cigar from Habanos S.A. Box of 25, genuine Habanos with warranty seal, from Cigars Europe (5x5 Packs). 18+ only. | shopify-api |
| PROD-0168 | High | cohiba-siglo-iv-5x5-packs | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-0173 | High | cohiba-siglo-iv-tubos-box-15-5x3-packs | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-0177 | High | cohiba-siglo-v-slb-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cohiba Siglo V, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0178 | High | cohiba-siglo-v-slb-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cohiba Siglo V: Cuban cigar, medium to full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0179 | High | cohiba-siglo-v-slb-box-of-25 | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-0184 | High | copy-of-cohiba-siglo-v | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cohiba Siglo V, Box of 15 \| Cigars Europe | shopify-api |
| PROD-0185 | High | copy-of-cohiba-siglo-v | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cohiba Siglo V: Cuban cigar, medium to full strength. Box of 15, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0186 | High | copy-of-cohiba-siglo-v | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-0191 | High | copy-of-cohiba-siglo-v-1 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cohiba Siglo V Tubos (a/t), Box of 15 \| Cigars Europe | shopify-api |
| PROD-0192 | High | copy-of-cohiba-siglo-v-1 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cohiba Siglo V Tubos (a/t): Cuban cigar, medium to full strength. Box of 15, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0193 | High | copy-of-cohiba-siglo-v-1 | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-0204 | High | copy-of-cohiba-siglo-vi-slb-box-of-10 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cohiba Siglo VI Tubos, Box of 15 \| Cigars Europe | shopify-api |
| PROD-0205 | High | copy-of-cohiba-siglo-vi-slb-box-of-10 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cohiba Siglo VI Tubos: Cuban cigar, medium strength. Box of 15, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0206 | High | copy-of-cohiba-siglo-vi-slb-box-of-10 | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-0212 | High | cuaba-distinguidos | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cuaba Distinguidos, Box of 10 \| Cigars Europe | shopify-api |
| PROD-0213 | High | cuaba-distinguidos | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cuaba Distinguidos: Cuban cigar, medium strength. Box of 10, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0214 | High | cuaba-distinguidos | vendor | Cigarseurope.eu | Cuaba | shopify-api |
| PROD-0219 | High | cuaba-divinos | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cuaba Divinos, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0220 | High | cuaba-divinos | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cuaba Divinos: Cuban cigar from Habanos S.A. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0221 | High | cuaba-divinos | vendor | Cigarseurope.eu | Cuaba | shopify-api |
| PROD-0223 | High | cuaba-exclusivos-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cuaba Exclusivos, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0224 | High | cuaba-exclusivos-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cuaba Exclusivos: Cuban cigar from Habanos S.A. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0225 | High | cuaba-exclusivos-box-of-25 | vendor | Cigarseurope.eu | Cuaba | shopify-api |
| PROD-0230 | High | cuaba-tradicionales | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cuaba Salomón, Box of 10 \| Cigars Europe | shopify-api |
| PROD-0231 | High | cuaba-tradicionales | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cuaba Salomón: Cuban cigar from Habanos S.A. Box of 10, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0232 | High | cuaba-tradicionales | vendor | Cigarseurope.eu | Cuaba | shopify-api |
| PROD-0237 | High | cuaba-tradicionales-dress-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cuaba Tradicionales, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0238 | High | cuaba-tradicionales-dress-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cuaba Tradicionales: Cuban cigar, medium to full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0239 | High | cuaba-tradicionales-dress-box-of-25 | vendor | Cigarseurope.eu | Cuaba | shopify-api |
| PROD-0243 | High | diplomaticos-no-2-semi-boite-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Diplomáticos No.2, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0244 | High | diplomaticos-no-2-semi-boite-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Diplomáticos No.2: Cuban cigar, medium to full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0245 | High | diplomaticos-no-2-semi-boite-box-of-25 | vendor | Cigarseurope.eu | Diplomáticos | shopify-api |
| PROD-0251 | High | el-rey-del-mundo-choix-supreme-dress-box-of-25-cuban-cigar | vendor | Cigarseurope.eu | El Rey del Mundo | shopify-api |
| PROD-0256 | High | el-rey-del-mundo-demi-tasse-dress-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | El Rey del Mundo Demi Tasse, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0257 | High | el-rey-del-mundo-demi-tasse-dress-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | El Rey del Mundo Demi Tasse: Cuban cigar from Habanos S.A. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0258 | High | el-rey-del-mundo-demi-tasse-dress-box-of-25 | vendor | Cigarseurope.eu-Habanos S.A.-II | El Rey del Mundo | shopify-api |
| PROD-0263 | High | fonseca-cosacos | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Fonseca Cosacos, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0264 | High | fonseca-cosacos | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Fonseca Cosacos: Cuban cigar, medium to full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0265 | High | fonseca-cosacos | vendor | Cigarseurope.eu-Habanos S.A.-II | Fonseca | shopify-api |
| PROD-0269 | High | fonseca-delicias-dress-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Fonseca Delicias, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0270 | High | fonseca-delicias-dress-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Fonseca Delicias: Cuban cigar from Habanos S.A. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0271 | High | fonseca-delicias-dress-box-of-25 | vendor | Cigarseurope.eu | Fonseca | shopify-api |
| PROD-0275 | High | fonseca-fonseca-no-1 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Fonseca Fonseca No.1, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0276 | High | fonseca-fonseca-no-1 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Fonseca Fonseca No.1: Cuban cigar from Habanos S.A. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0277 | High | fonseca-fonseca-no-1 | vendor | Cigarseurope.eu-Habanos S.A.-II | Fonseca | shopify-api |
| PROD-0281 | High | fonseca-kdt-cadetes-dress-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Fonseca KDT Cadetes, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0282 | High | fonseca-kdt-cadetes-dress-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Fonseca KDT Cadetes: Cuban cigar, mild strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0283 | High | fonseca-kdt-cadetes-dress-box-of-25 | vendor | Cigarseurope.eu | Fonseca | shopify-api |
| PROD-0287 | High | h-upmann-connoisseur-no-1 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | H. Upmann Connoisseur No.1, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0288 | High | h-upmann-connoisseur-no-1 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | H. Upmann Connoisseur No.1: Cuban cigar from Habanos S.A. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0289 | High | h-upmann-connoisseur-no-1 | vendor | Cigarseurope.eu-Habanos S.A-II | H. Upmann | shopify-api |
| PROD-0293 | High | h-upmann-coronas-major | seo.title | (empty – renders product title + " – Cigarseurope.eu") | H. Upmann Coronas Major (Tubos), Box of 25 \| Cigars Europe | shopify-api |
| PROD-0294 | High | h-upmann-coronas-major | seo.description | (empty – Google gets "Brief Introduction: …" from body) | H. Upmann Coronas Major (Tubos): Cuban cigar from Habanos S.A. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0295 | High | h-upmann-coronas-major | vendor | Cigarseurope.eu | H. Upmann | shopify-api |
| PROD-0299 | High | h-upmann-half-corona | seo.title | (empty – renders product title + " – Cigarseurope.eu") | H. Upmann Half Corona, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0300 | High | h-upmann-half-corona | seo.description | (empty – Google gets "Brief Introduction: …" from body) | H. Upmann Half Corona: Cuban cigar from Habanos S.A. Box of 25, genuine Habanos with warranty seal, from Cigars Europe (Dress). 18+ only. | shopify-api |
| PROD-0301 | High | h-upmann-half-corona | vendor | Cigarseurope.eu-Habanos S.A-II | H. Upmann | shopify-api |
| PROD-0305 | High | copy-of-h-upmann-half-corona-dress-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | H. Upmann Half Corona, Box of 25 | shopify-api |
| PROD-0306 | High | copy-of-h-upmann-half-corona-dress-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | H. Upmann Half Corona: Cuban cigar from Habanos S.A. Box of 25, genuine Habanos with warranty seal, from Cigars Europe (5x5 Tins). 18+ only. | shopify-api |
| PROD-0307 | High | copy-of-h-upmann-half-corona-dress-box-of-25 | vendor | Cigarseurope.eu | H. Upmann | shopify-api |
| PROD-0313 | High | h-upmann-magnum-46 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | H. Upmann Magnum 46, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0314 | High | h-upmann-magnum-46 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | H. Upmann Magnum 46: Cuban cigar, full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0315 | High | h-upmann-magnum-46 | vendor | Cigarseurope.eu | H. Upmann | shopify-api |
| PROD-0319 | High | h-upmann-magnum-47 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | H. Upmann Magnum 46 Tubos, Box of 15 \| Cigars Europe | shopify-api |
| PROD-0320 | High | h-upmann-magnum-47 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | H. Upmann Magnum 46 Tubos: Cuban cigar, full strength. Box of 15, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0321 | High | h-upmann-magnum-47 | vendor | Cigarseurope.eu | H. Upmann | shopify-api |
| PROD-0325 | High | h-upmann-magnum-50-box-of-10 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | H. Upmann Magnum 50, Box of 10 \| Cigars Europe | shopify-api |
| PROD-0326 | High | h-upmann-magnum-50-box-of-10 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | H. Upmann Magnum 50: Cuban cigar, light to medium strength. Box of 10, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0327 | High | h-upmann-magnum-50-box-of-10 | vendor | Cigarseurope.eu-Habanos S.A-II | H. Upmann | shopify-api |
| PROD-0333 | High | h-upmann-magnum-50-slb-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | H. Upmann Magnum 50: Cuban cigar, light to medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe (SLB). 18+ only. | shopify-api |
| PROD-0334 | High | h-upmann-magnum-50-slb-box-of-25 | vendor | Cigarseurope.eu | H. Upmann | shopify-api |
| PROD-0340 | High | h-upmann-majestic | seo.title | (empty – renders product title + " – Cigarseurope.eu") | H. Upmann Majestic, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0341 | High | h-upmann-majestic | seo.description | (empty – Google gets "Brief Introduction: …" from body) | H. Upmann Majestic: Cuban cigar from Habanos S.A. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0342 | High | h-upmann-majestic | vendor | Cigarseurope.eu-Habanos S.A-II | H. Upmann | shopify-api |
| PROD-0346 | High | h-upmann-petit-coronas | seo.title | (empty – renders product title + " – Cigarseurope.eu") | H. Upmann Petit Coronas, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0347 | High | h-upmann-petit-coronas | seo.description | (empty – Google gets "Brief Introduction: …" from body) | H. Upmann Petit Coronas: Cuban cigar from Habanos S.A. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0348 | High | h-upmann-petit-coronas | vendor | Cigarseurope.eu | H. Upmann | shopify-api |
| PROD-0352 | High | h-upmann-regalias-dress-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | H. Upmann Regalias, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0353 | High | h-upmann-regalias-dress-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | H. Upmann Regalias: Cuban cigar from Habanos S.A. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0354 | High | h-upmann-regalias-dress-box-of-25 | vendor | Cigarseurope.eu | H. Upmann | shopify-api |
| PROD-0358 | High | h-upmann-sir-winston | seo.title | (empty – renders product title + " – Cigarseurope.eu") | H. Upmann Sir Winston \| Cigars Europe | shopify-api |
| PROD-0359 | High | h-upmann-sir-winston | seo.description | (empty – Google gets "Brief Introduction: …" from body) | H. Upmann Sir Winston: Cuban cigar, medium strength. Boxed, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0360 | High | h-upmann-sir-winston | vendor | Cigarseurope.eu | H. Upmann | shopify-api |
| PROD-0364 | High | h-upmann-upmann-no-2 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | H. Upmann Upmann No.2, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0365 | High | h-upmann-upmann-no-2 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | H. Upmann Upmann No.2: Cuban cigar from Habanos S.A. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0366 | High | h-upmann-upmann-no-2 | vendor | Cigarseurope.eu-Habanos S.A-II | H. Upmann | shopify-api |
| PROD-0370 | High | hoyo-de-monterrey-double-coronas-dress-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Hoyo de Monterrey Double Coronas, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0371 | High | hoyo-de-monterrey-double-coronas-dress-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Hoyo de Monterrey Double Coronas: Cuban cigar, medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0372 | High | hoyo-de-monterrey-double-coronas-dress-box-of-25 | vendor | Cigarseurope.eu | Hoyo de Monterrey | shopify-api |
| PROD-0378 | High | hoyo-de-monterrey-double-coronas-slb-cabinet-box-of-50 | vendor | Cigarseurope.eu | Hoyo de Monterrey | shopify-api |
| PROD-0385 | High | hoyo-de-monterrey-epicure-especial-slb-box-10 | vendor | Cigarseurope.eu | Hoyo de Monterrey | shopify-api |
| PROD-0389 | High | https-www-cigarseurope-eu-collections-hoyo-de-monterrey-cuban-cigars-products-hoyo-de-monterrey-epicure-especial-slb-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Hoyo de Monterrey Epicure Especial, Box of 25 | shopify-api |
| PROD-0390 | High | https-www-cigarseurope-eu-collections-hoyo-de-monterrey-cuban-cigars-products-hoyo-de-monterrey-epicure-especial-slb-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Hoyo de Monterrey Epicure Especial: Cuban cigar, medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0391 | High | https-www-cigarseurope-eu-collections-hoyo-de-monterrey-cuban-cigars-products-hoyo-de-monterrey-epicure-especial-slb-box-of-25 | vendor | Cigarseurope.eu | Hoyo de Monterrey | shopify-api |
| PROD-0396 | High | hoyo-de-monterrey-epicure-especial-slb-box-of-50 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Hoyo de Monterrey Epicure Especial Tubos, Box of 15 | shopify-api |
| PROD-0397 | High | hoyo-de-monterrey-epicure-especial-slb-box-of-50 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Hoyo de Monterrey Epicure Especial Tubos: Cuban cigar, medium strength. Box of 15, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0398 | High | hoyo-de-monterrey-epicure-especial-slb-box-of-50 | vendor | Cigarseurope.eu | Hoyo de Monterrey | shopify-api |
| PROD-0402 | High | hoyo-de-monterrey-epicure-no-1 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Hoyo de Monterrey Epicure No. 1, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0403 | High | hoyo-de-monterrey-epicure-no-1 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Hoyo de Monterrey Epicure No. 1: Cuban cigar, medium to full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0404 | High | hoyo-de-monterrey-epicure-no-1 | vendor | Cigarseurope.eu | Hoyo de Monterrey | shopify-api |
| PROD-0408 | High | hoyo-de-monterrey-epicure-no-2 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Hoyo de Monterrey Epicure No. 1 (Tubos), Box of 6 | shopify-api |
| PROD-0409 | High | hoyo-de-monterrey-epicure-no-2 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Hoyo de Monterrey Epicure No. 1 (Tubos): Cuban cigar, medium to full strength. Box of 6, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0410 | High | hoyo-de-monterrey-epicure-no-2 | vendor | Cigarseurope.eu | Hoyo de Monterrey | shopify-api |
| PROD-0413 | High | hoyo-de-monterrey-epicure-no-2-slb-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Hoyo de Monterrey Epicure No. 2, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0414 | High | hoyo-de-monterrey-epicure-no-2-slb-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Hoyo de Monterrey Epicure No. 2: Cuban cigar, medium to full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0415 | High | hoyo-de-monterrey-epicure-no-2-slb-box-of-25 | vendor | Cigarseurope.eu | Hoyo de Monterrey | shopify-api |
| PROD-0420 | High | hoyo-de-monterrey-epicure-no-2-slb-box-of-50 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Hoyo de Monterrey Epicure No. 2, Box of 50 \| Cigars Europe | shopify-api |
| PROD-0421 | High | hoyo-de-monterrey-epicure-no-2-slb-box-of-50 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Hoyo de Monterrey Epicure No. 2: Cuban cigar, medium to full strength. Box of 50, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0422 | High | hoyo-de-monterrey-epicure-no-2-slb-box-of-50 | vendor | Cigarseurope.eu-DJ-IV | Hoyo de Monterrey | shopify-api |
| PROD-0427 | High | hoyo-de-monterrey-epicure-no-2-pack-of-5x3-box-15 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Hoyo de Monterrey Epicure No. 2, Box of 15 \| Cigars Europe | shopify-api |
| PROD-0428 | High | hoyo-de-monterrey-epicure-no-2-pack-of-5x3-box-15 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Hoyo de Monterrey Epicure No. 2: Cuban cigar, medium to full strength. Box of 15, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0429 | High | hoyo-de-monterrey-epicure-no-2-pack-of-5x3-box-15 | vendor | Cigarseurope.eu | Hoyo de Monterrey | shopify-api |
| PROD-0433 | High | hoyo-de-monterrey-epicure-no-2-tubos-a-t-pack-of-5x3-box-15 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Hoyo de Monterrey Epicure No. 2 Tubos, Box of 15 | shopify-api |
| PROD-0434 | High | hoyo-de-monterrey-epicure-no-2-tubos-a-t-pack-of-5x3-box-15 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Hoyo de Monterrey Epicure No. 2 Tubos: Cuban cigar, medium to full strength. Box of 15, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0435 | High | hoyo-de-monterrey-epicure-no-2-tubos-a-t-pack-of-5x3-box-15 | vendor | Cigarseurope.eu-Habanos S.A-II | Hoyo de Monterrey | shopify-api |
| PROD-0440 | High | hoyo-de-monterrey-le-hoyo-de-san-juan | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Hoyo de Monterrey Le Hoyo de San Juan, Box of 25 | shopify-api |
| PROD-0441 | High | hoyo-de-monterrey-le-hoyo-de-san-juan | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Hoyo de Monterrey Le Hoyo de San Juan: Cuban cigar, medium to full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0442 | High | hoyo-de-monterrey-le-hoyo-de-san-juan | vendor | Cigarseurope.eu | Hoyo de Monterrey | shopify-api |
| PROD-0446 | High | hoyo-de-monterrey-le-hoyo-de-san-juan-1 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Hoyo de Monterrey Le Hoyo de San Juan, Box of 10 | shopify-api |
| PROD-0447 | High | hoyo-de-monterrey-le-hoyo-de-san-juan-1 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Hoyo de Monterrey Le Hoyo de San Juan: Cuban cigar, medium to full strength. Box of 10, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0448 | High | hoyo-de-monterrey-le-hoyo-de-san-juan-1 | vendor | Cigarseurope.eu | Hoyo de Monterrey | shopify-api |
| PROD-0453 | High | hoyo-de-monterrey-petit-robustos-slb-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Hoyo de Monterrey Petit Robustos, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0454 | High | hoyo-de-monterrey-petit-robustos-slb-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Hoyo de Monterrey Petit Robustos: Cuban cigar, medium to full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0455 | High | hoyo-de-monterrey-petit-robustos-slb-box-of-25 | vendor | Cigarseurope.eu | Hoyo de Monterrey | shopify-api |
| PROD-0459 | High | jose-l-piedra-brevas | seo.title | (empty – renders product title + " – Cigarseurope.eu") | José L. Piedra Brevas, Bundle of 25 \| Cigars Europe | shopify-api |
| PROD-0460 | High | jose-l-piedra-brevas | seo.description | (empty – Google gets "Brief Introduction: …" from body) | José L. Piedra Brevas: Cuban cigar, medium to full strength. Bundle of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0461 | High | jose-l-piedra-brevas | vendor | Cigarseurope.eu-Habanos S.A-II | José L. Piedra | shopify-api |
| PROD-0465 | High | jose-l-piedra-cazadores | seo.title | (empty – renders product title + " – Cigarseurope.eu") | José L. Piedra Cazadores \| Cigars Europe | shopify-api |
| PROD-0466 | High | jose-l-piedra-cazadores | seo.description | (empty – Google gets "Brief Introduction: …" from body) | José L. Piedra Cazadores: Cuban cigar, medium to full strength. Boxed, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0467 | High | jose-l-piedra-cazadores | vendor | Cigarseurope.eu | José L. Piedra | shopify-api |
| PROD-0471 | High | jose-l-piedra-cazadores-bundle-of-25-cardboard-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | José L. Piedra Cazadores, Bundle of 25 \| Cigars Europe | shopify-api |
| PROD-0472 | High | jose-l-piedra-cazadores-bundle-of-25-cardboard-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | José L. Piedra Cazadores: Cuban cigar, medium to full strength. Bundle of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0473 | High | jose-l-piedra-cazadores-bundle-of-25-cardboard-box | vendor | Cigarseurope.eu | José L. Piedra | shopify-api |
| PROD-0477 | High | jose-l-piedra-conservas | seo.title | (empty – renders product title + " – Cigarseurope.eu") | José L. Piedra Conservas, Bundle of 25 \| Cigars Europe | shopify-api |
| PROD-0478 | High | jose-l-piedra-conservas | seo.description | (empty – Google gets "Brief Introduction: …" from body) | José L. Piedra Conservas: Cuban cigar, medium to full strength. Bundle of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0479 | High | jose-l-piedra-conservas | vendor | Cigarseurope.eu | José L. Piedra | shopify-api |
| PROD-0483 | High | jose-l-piedra-conservas-5x5-packs-packs-of-5s | seo.title | (empty – renders product title + " – Cigarseurope.eu") | José L. Piedra Conservas \| Cigars Europe | shopify-api |
| PROD-0484 | High | jose-l-piedra-conservas-5x5-packs-packs-of-5s | seo.description | (empty – Google gets "Brief Introduction: …" from body) | José L. Piedra Conservas: Cuban cigar, medium to full strength. Boxed, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0485 | High | jose-l-piedra-conservas-5x5-packs-packs-of-5s | vendor | Cigarseurope.eu | José L. Piedra | shopify-api |
| PROD-0489 | High | jose-l-piedra-cremas | seo.title | (empty – renders product title + " – Cigarseurope.eu") | José L. Piedra Cremas, Bundle of 25 \| Cigars Europe | shopify-api |
| PROD-0490 | High | jose-l-piedra-cremas | seo.description | (empty – Google gets "Brief Introduction: …" from body) | José L. Piedra Cremas: Cuban cigar, medium strength. Bundle of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0491 | High | jose-l-piedra-cremas | vendor | Cigarseurope.eu | José L. Piedra | shopify-api |
| PROD-0495 | High | jose-l-piedra-cremas-5x5-packs-packs-of-5s | seo.title | (empty – renders product title + " – Cigarseurope.eu") | José L. Piedra Cremas \| Cigars Europe | shopify-api |
| PROD-0496 | High | jose-l-piedra-cremas-5x5-packs-packs-of-5s | seo.description | (empty – Google gets "Brief Introduction: …" from body) | José L. Piedra Cremas: Cuban cigar, medium strength. Boxed, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0497 | High | jose-l-piedra-cremas-5x5-packs-packs-of-5s | vendor | Cigarseurope.eu | José L. Piedra | shopify-api |
| PROD-0501 | High | jose-l-piedra-petit-cazadores-bundle-of-25-cardboard-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | José L. Piedra Petit Cazadores, Bundle of 25 \| Cigars Europe | shopify-api |
| PROD-0502 | High | jose-l-piedra-petit-cazadores-bundle-of-25-cardboard-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | José L. Piedra Petit Cazadores: Cuban cigar, mild to medium strength. Bundle of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0503 | High | jose-l-piedra-petit-cazadores-bundle-of-25-cardboard-box | vendor | Cigarseurope.eu | José L. Piedra | shopify-api |
| PROD-0507 | High | jose-l-piedra-petit-cazadores-5x5-packs-packs-of-5s | seo.title | (empty – renders product title + " – Cigarseurope.eu") | José L. Piedra Petit Cazadores, Box of 12 \| Cigars Europe | shopify-api |
| PROD-0508 | High | jose-l-piedra-petit-cazadores-5x5-packs-packs-of-5s | seo.description | (empty – Google gets "Brief Introduction: …" from body) | José L. Piedra Petit Cazadores: Cuban cigar, mild to medium strength. Box of 12, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0509 | High | jose-l-piedra-petit-cazadores-5x5-packs-packs-of-5s | vendor | Cigarseurope.eu | José L. Piedra | shopify-api |
| PROD-0514 | High | juan-lopez-seleccion-no-1 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Juan López Selección No. 1, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0515 | High | juan-lopez-seleccion-no-1 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Juan López Selección No. 1: Cuban cigar, medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0516 | High | juan-lopez-seleccion-no-1 | vendor | Cigarseurope.eu | Juan López | shopify-api |
| PROD-0519 | High | juan-lopez-seleccion-no-2-slb-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Juan López Selección No. 2, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0520 | High | juan-lopez-seleccion-no-2-slb-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Juan López Selección No. 2: Cuban cigar, medium to full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0521 | High | juan-lopez-seleccion-no-2-slb-box-of-25 | vendor | Cigarseurope.eu | Juan López | shopify-api |
| PROD-0525 | High | flor-de-cano-petit-coronas | seo.title | (empty – renders product title + " – Cigarseurope.eu") | La Flor de Cano Petit Coronas, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0526 | High | flor-de-cano-petit-coronas | seo.description | (empty – Google gets "Brief Introduction: …" from body) | La Flor de Cano Petit Coronas: Cuban cigar, mild to medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0527 | High | flor-de-cano-petit-coronas | vendor | Cigarseurope.eu-Habanos S.A.-II | La Flor de Cano | shopify-api |
| PROD-0532 | High | la-gloria-cubana-medaille-dor-no4-cuban-cigar-box-25 | vendor | Cigarseurope.eu | La Gloria Cubana | shopify-api |
| PROD-0537 | High | montecristo-80-aniversario-2015-box-of-20-boite-nature | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Montecristo 80 Aniversario - 2015, Box of 20 \| Cigars Europe | shopify-api |
| PROD-0538 | High | montecristo-80-aniversario-2015-box-of-20-boite-nature | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Montecristo 80 Aniversario - 2015: Cuban cigar, medium to full strength. Box of 20, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0539 | High | montecristo-80-aniversario-2015-box-of-20-boite-nature | vendor | Cigarseurope.eu | Montecristo | shopify-api |
| PROD-0544 | High | copy-of-montecristo-double-edmundo-box-of-25-semi-boite-nature | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Montecristo Double Edmundo, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0545 | High | copy-of-montecristo-double-edmundo-box-of-25-semi-boite-nature | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Montecristo Double Edmundo: Cuban cigar, medium to full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0546 | High | copy-of-montecristo-double-edmundo-box-of-25-semi-boite-nature | vendor | Cigarseurope.eu | Montecristo | shopify-api |
| PROD-0551 | High | montecristo-open-eagle-dress-box-of-20 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Montecristo Open Eagle, Box of 20 \| Cigars Europe | shopify-api |
| PROD-0552 | High | montecristo-open-eagle-dress-box-of-20 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Montecristo Open Eagle: Cuban cigar, medium strength. Box of 20, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0553 | High | montecristo-open-eagle-dress-box-of-20 | vendor | Cigarseurope.eu | Montecristo | shopify-api |
| PROD-0558 | High | montecristo-open-eagle-5x3-packs | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Montecristo Open Eagle \| Cigars Europe | shopify-api |
| PROD-0559 | High | montecristo-open-eagle-5x3-packs | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Montecristo Open Eagle: Cuban cigar, medium strength. Boxed, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0560 | High | montecristo-open-eagle-5x3-packs | vendor | Cigarseurope.eu | Montecristo | shopify-api |
| PROD-0566 | High | montecristo-edmundo | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Montecristo Edmundo, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0567 | High | montecristo-edmundo | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Montecristo Edmundo: Cuban cigar, medium to full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0568 | High | montecristo-edmundo | vendor | Cigarseurope.eu | Montecristo | shopify-api |
| PROD-0572 | High | montecristo-edmundo-5x3-tubos | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Montecristo Edmundos \| Cigars Europe | shopify-api |
| PROD-0573 | High | montecristo-edmundo-5x3-tubos | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Montecristo Edmundos: Cuban cigar, medium to full strength. Boxed, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0574 | High | montecristo-edmundo-5x3-tubos | vendor | Cigarseurope.eu | Montecristo | shopify-api |
| PROD-0579 | High | montecristo-joyitas-box-of-25-semi-boite-nature | vendor | Cigarseurope.eu | Montecristo | shopify-api |
| PROD-0582 | High | montecristo-open-junior-box-of-20-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Montecristo Open Junior, Box of 20 \| Cigars Europe | shopify-api |
| PROD-0583 | High | montecristo-open-junior-box-of-20-dress-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Montecristo Open Junior: Cuban cigar, medium strength. Box of 20, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0584 | High | montecristo-open-junior-box-of-20-dress-box | vendor | Cigarseurope.eu-Habanos S.A-II | Montecristo | shopify-api |
| PROD-0589 | High | montecristo-montecristo-a-box-of-25-varnished-cabinet | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Montecristo A, Box of 5 \| Cigars Europe | shopify-api |
| PROD-0590 | High | montecristo-montecristo-a-box-of-25-varnished-cabinet | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Montecristo A: Cuban cigar, medium to full strength. Box of 5, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0591 | High | montecristo-montecristo-a-box-of-25-varnished-cabinet | vendor | Cigarseurope.eu | Montecristo | shopify-api |
| PROD-0595 | High | montecristo-montecristo-especial | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Montecristo Especial, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0596 | High | montecristo-montecristo-especial | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Montecristo Especial: Cuban cigar, medium to full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0597 | High | montecristo-montecristo-especial | vendor | Cigarseurope.eu-DJ-IV | Montecristo | shopify-api |
| PROD-0601 | High | montecristo-montecristo-especiales-no-2 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Montecristo Especiales No.2, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0602 | High | montecristo-montecristo-especiales-no-2 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Montecristo Especiales No.2: Cuban cigar, medium to full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0603 | High | montecristo-montecristo-especiales-no-2 | vendor | Cigarseurope.eu | Montecristo | shopify-api |
| PROD-0607 | High | montecristo-montecristo-no-1-box-of-25-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Montecristo No.1, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0608 | High | montecristo-montecristo-no-1-box-of-25-dress-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Montecristo No.1: Cuban cigar, medium to full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0609 | High | montecristo-montecristo-no-1-box-of-25-dress-box | vendor | Cigarseurope.eu | Montecristo | shopify-api |
| PROD-0622 | High | montecristo-no-4-box-of-10 | vendor | Cigarseurope.eu | Montecristo | shopify-api |
| PROD-0626 | High | montecristo-montecristo-no-5-box-of-25-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Montecristo No.5, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0627 | High | montecristo-montecristo-no-5-box-of-25-dress-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Montecristo No.5: Cuban cigar, medium to full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0628 | High | montecristo-montecristo-no-5-box-of-25-dress-box | vendor | Cigarseurope.eu-Habanos S.A-II | Montecristo | shopify-api |
| PROD-0631 | High | copy-of-montecristo-montecristo-petit-no-2-box-of-5x3-packs-of-3s | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Montecristo Petit No. 2, Box of 5 \| Cigars Europe | shopify-api |
| PROD-0632 | High | copy-of-montecristo-montecristo-petit-no-2-box-of-5x3-packs-of-3s | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Montecristo Petit No. 2: Cuban cigar, medium to full strength. Box of 5, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0633 | High | copy-of-montecristo-montecristo-petit-no-2-box-of-5x3-packs-of-3s | vendor | Cigarseurope.eu | Montecristo | shopify-api |
| PROD-0638 | High | montecristo-regata | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Montecristo Open Regata, Box of 20 \| Cigars Europe | shopify-api |
| PROD-0639 | High | montecristo-regata | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Montecristo Open Regata: Cuban cigar, medium strength. Box of 20, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0640 | High | montecristo-regata | vendor | Cigarseurope.eu | Montecristo | shopify-api |
| PROD-0644 | High | montecristo-open-regata-tubos-box-15-packs-of-3s | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Montecristo Open Regata Tubos, Box of 15 \| Cigars Europe | shopify-api |
| PROD-0645 | High | montecristo-open-regata-tubos-box-15-packs-of-3s | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Montecristo Open Regata Tubos: Cuban cigar, medium strength. Box of 15, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0646 | High | montecristo-open-regata-tubos-box-15-packs-of-3s | vendor | Cigarseurope.eu | Montecristo | shopify-api |
| PROD-0652 | High | montecristo-linea-1935-dumas-box-20 | vendor | Cigarseurope.eu | Montecristo | shopify-api |
| PROD-0657 | High | montecristo-linea-1935-leyenda | vendor | Cigarseurope.eu | Montecristo | shopify-api |
| PROD-0662 | High | montecristo-linea-1935-maltes | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Montecristo Linea 1935 Maltes: Cuban cigar, full strength. Box of 20, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0663 | High | montecristo-linea-1935-maltes | vendor | Cigarseurope.eu | Montecristo | shopify-api |
| PROD-0667 | High | partagas-8-9-8 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Partagás 8-9-8, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0668 | High | partagas-8-9-8 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Partagás 8-9-8: Cuban cigar, mild to medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0669 | High | partagas-8-9-8 | vendor | Cigarseurope.eu | Partagás | shopify-api |
| PROD-0673 | High | partagas-aristocrats | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Partagás Aristocrats, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0674 | High | partagas-aristocrats | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Partagás Aristocrats: Cuban cigar, medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0675 | High | partagas-aristocrats | vendor | Cigarseurope.eu | Partagás | shopify-api |
| PROD-0682 | High | partagas-lusitanias | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Partagás Lusitanias, Box of 50 \| Cigars Europe | shopify-api |
| PROD-0683 | High | partagas-lusitanias | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Partagás Lusitanias: Cuban cigar, full strength. Box of 50, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0684 | High | partagas-lusitanias | vendor | Cigarseurope.eu-III | Partagás | shopify-api |
| PROD-0688 | High | partagas-lusitanias-box-of-25-slb-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Partagás Lusitanias, Box of 10 \| Cigars Europe | shopify-api |
| PROD-0689 | High | partagas-lusitanias-box-of-25-slb-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Partagás Lusitanias: Cuban cigar, full strength. Box of 10, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0690 | High | partagas-lusitanias-box-of-25-slb-box | vendor | Cigarseurope.eu | Partagás | shopify-api |
| PROD-0695 | High | partagas-lusitanias-box-of-10-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Partagás Lusitanias, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0696 | High | partagas-lusitanias-box-of-10-dress-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Partagás Lusitanias: Cuban cigar, full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0697 | High | partagas-lusitanias-box-of-10-dress-box | vendor | Cigarseurope.eu-DJ-IV | Partagás | shopify-api |
| PROD-0704 | High | partagas-petit-coronas-especiales-box-of-25 | vendor | Cigarseurope.eu | Partagás | shopify-api |
| PROD-0708 | High | partagas-presidentes | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Partagás Presidentes, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0709 | High | partagas-presidentes | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Partagás Presidentes: Cuban cigar, medium to full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0710 | High | partagas-presidentes | vendor | Cigarseurope.eu | Partagás | shopify-api |
| PROD-0715 | High | partagas-salomones | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Partagás Salomones (lcdh), Box of 10 \| Cigars Europe | shopify-api |
| PROD-0716 | High | partagas-salomones | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Partagás Salomones (lcdh): Cuban cigar, full strength. Box of 10, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0717 | High | partagas-salomones | vendor | Cigarseurope.eu-III | Partagás | shopify-api |
| PROD-0722 | High | partagas-serie-d-no-4 | vendor | Cigarseurope.eu | Partagás | shopify-api |
| PROD-0728 | High | partagas-serie-d-no-4-box-of-10-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Partagás Serie D No. 4, Box of 10 \| Cigars Europe | shopify-api |
| PROD-0729 | High | partagas-serie-d-no-4-box-of-10-dress-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Partagás Serie D No. 4: Cuban cigar, full strength. Box of 10, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0730 | High | partagas-serie-d-no-4-box-of-10-dress-box | vendor | Cigarseurope.eu | Partagás | shopify-api |
| PROD-0734 | High | partagas-serie-d-no-5 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Partagás Serie D No. 5, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0735 | High | partagas-serie-d-no-5 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Partagás Serie D No. 5: Cuban cigar, full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0736 | High | partagas-serie-d-no-5 | vendor | Cigarseurope.eu-Habanos S.A-II | Partagás | shopify-api |
| PROD-0741 | High | partagas-serie-d-no-5-box-of-10-semi-boite-nature-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Partagás Serie D No. 5, Box of 10 \| Cigars Europe | shopify-api |
| PROD-0742 | High | partagas-serie-d-no-5-box-of-10-semi-boite-nature-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Partagás Serie D No. 5: Cuban cigar, full strength. Box of 10, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0743 | High | partagas-serie-d-no-5-box-of-10-semi-boite-nature-box | vendor | Cigarseurope.eu | Partagás | shopify-api |
| PROD-0747 | High | partagas-serie-d-no-5-tubos-box-15-a-t-packs-of-3 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Partagás Serie D No. 5 Tubos, Box of 15 \| Cigars Europe | shopify-api |
| PROD-0748 | High | partagas-serie-d-no-5-tubos-box-15-a-t-packs-of-3 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Partagás Serie D No. 5 Tubos: Cuban cigar, full strength. Box of 15, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0749 | High | partagas-serie-d-no-5-tubos-box-15-a-t-packs-of-3 | vendor | Cigarseurope.eu | Partagás | shopify-api |
| PROD-0753 | High | partagas-serie-d-no-6-box-of-20-semi-boite-nature-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Partagás Serie D No. 6, Box of 20 \| Cigars Europe | shopify-api |
| PROD-0754 | High | partagas-serie-d-no-6-box-of-20-semi-boite-nature-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Partagás Serie D No. 6: Cuban cigar, full strength. Box of 20, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0755 | High | partagas-serie-d-no-6-box-of-20-semi-boite-nature-box | vendor | Cigarseurope.eu | Partagás | shopify-api |
| PROD-0759 | High | partagas-serie-d-no-6-pack-of-5 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Partagás Serie D No. 6, Box of 5 \| Cigars Europe | shopify-api |
| PROD-0760 | High | partagas-serie-d-no-6-pack-of-5 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Partagás Serie D No. 6: Cuban cigar, full strength. Box of 5, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0761 | High | partagas-serie-d-no-6-pack-of-5 | vendor | Cigarseurope.eu-Habanos S.A-II | Partagás | shopify-api |
| PROD-0766 | High | partagas-serie-e-no-2-box-of-25-sbn-limited | vendor | Cigarseurope.eu | Partagás | shopify-api |
| PROD-0769 | High | partagas-serie-e-no-2-box-of-5-semi-boite-nature-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Partagás Serie E No. 2, Box of 5 \| Cigars Europe | shopify-api |
| PROD-0770 | High | partagas-serie-e-no-2-box-of-5-semi-boite-nature-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Partagás Serie E No. 2: Cuban cigar, full strength. Box of 5, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0771 | High | partagas-serie-e-no-2-box-of-5-semi-boite-nature-box | vendor | Cigarseurope.eu | Partagás | shopify-api |
| PROD-0776 | High | partagas-serie-e-no-2-tubos-pack-of-3-5x3-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Partagás Serie E No. 2 (Tubos), Box of 3 \| Cigars Europe | shopify-api |
| PROD-0777 | High | partagas-serie-e-no-2-tubos-pack-of-3-5x3-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Partagás Serie E No. 2 (Tubos): Cuban cigar, full strength. Box of 3, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0778 | High | partagas-serie-e-no-2-tubos-pack-of-3-5x3-box | vendor | Cigarseurope.eu | Partagás | shopify-api |
| PROD-0782 | High | partagas-serie-p-no-2 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Partagás Serie P No. 2, Box of 10 \| Cigars Europe | shopify-api |
| PROD-0783 | High | partagas-serie-p-no-2 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Partagás Serie P No. 2: Cuban cigar, full strength. Box of 10, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0784 | High | partagas-serie-p-no-2 | vendor | Cigarseurope.eu | Partagás | shopify-api |
| PROD-0788 | High | partagas-serie-p-no-2-box-of-10-semi-boite-nature-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Partagás Serie P No. 2, Box of 15 \| Cigars Europe | shopify-api |
| PROD-0789 | High | partagas-serie-p-no-2-box-of-10-semi-boite-nature-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Partagás Serie P No. 2: Cuban cigar, full strength. Box of 15, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0790 | High | partagas-serie-p-no-2-box-of-10-semi-boite-nature-box | vendor | Cigarseurope.eu | Partagás | shopify-api |
| PROD-0794 | High | copy-of-partagas-serie-p-no-2-tubos-box-3x2-a-t-packs-of-3 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Partagás Serie P No. 2 Tubos, Box of 6 \| Cigars Europe | shopify-api |
| PROD-0795 | High | copy-of-partagas-serie-p-no-2-tubos-box-3x2-a-t-packs-of-3 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Partagás Serie P No. 2 Tubos: Cuban cigar, full strength. Box of 6, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0796 | High | copy-of-partagas-serie-p-no-2-tubos-box-3x2-a-t-packs-of-3 | vendor | Cigarseurope.eu | Partagás | shopify-api |
| PROD-0802 | High | partagas-shorts-box-25-dress-box | vendor | Cigarseurope.eu | Partagás | shopify-api |
| PROD-0807 | High | partagas-shorts-box-of-50-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Partagás Shorts, Box of 50 \| Cigars Europe | shopify-api |
| PROD-0808 | High | partagas-shorts-box-of-50-dress-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Partagás Shorts: Cuban cigar, medium strength. Box of 50, genuine Habanos with warranty seal, from Cigars Europe (SLB Box). 18+ only. | shopify-api |
| PROD-0809 | High | partagas-shorts-box-of-50-dress-box | vendor | Cigarseurope.eu | Partagás | shopify-api |
| PROD-0813 | High | partagas-capitols | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Partagás Capitols, Box of 5 \| Cigars Europe | shopify-api |
| PROD-0814 | High | partagas-capitols | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Partagás Capitols: Cuban cigar, medium strength. Box of 5, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0815 | High | partagas-capitols | vendor | Cigarseurope.eu | Partagás | shopify-api |
| PROD-0818 | High | partagas-lusitanias-gran-reserva-cosecha-2007 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Partagás Lusitanias - Gran Reserva Cosecha 2007, Box of 15 | shopify-api |
| PROD-0819 | High | partagas-lusitanias-gran-reserva-cosecha-2007 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Partagás Lusitanias - Gran Reserva Cosecha 2007: Cuban cigar, full strength. Box of 15, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0820 | High | partagas-lusitanias-gran-reserva-cosecha-2007 | vendor | Cigarseurope.eu-III | Partagás | shopify-api |
| PROD-0825 | High | por-larranaga-montecarlos | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Por Larrañaga Montecarlos, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0826 | High | por-larranaga-montecarlos | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Por Larrañaga Montecarlos: Cuban cigar, mild to medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0827 | High | por-larranaga-montecarlos | vendor | Cigarseurope.eu | Por Larrañaga | shopify-api |
| PROD-0831 | High | por-larranaga-panetelas | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Por Larrañaga Panetelas, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0832 | High | por-larranaga-panetelas | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Por Larrañaga Panetelas: Cuban cigar, mild to medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0833 | High | por-larranaga-panetelas | vendor | Cigarseurope.eu | Por Larrañaga | shopify-api |
| PROD-0837 | High | por-larranaga-petit-coronas | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Por Larrañaga Petit Coronas, Box of 50 \| Cigars Europe | shopify-api |
| PROD-0838 | High | por-larranaga-petit-coronas | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Por Larrañaga Petit Coronas: Cuban cigar, mild to medium strength. Box of 50, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0839 | High | por-larranaga-petit-coronas | vendor | Cigarseurope.eu | Por Larrañaga | shopify-api |
| PROD-0843 | High | por-larranaga | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Por Larrañaga Picadores Especialista en Habanos Exclusivo, B | shopify-api |
| PROD-0844 | High | por-larranaga | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Por Larrañaga Picadores Especialista en Habanos Exclusivo: Cuban cigar, medium strength. Box of 25 with Habanos seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0845 | High | por-larranaga | vendor | Cigarseurope.eu | Por Larrañaga | shopify-api |
| PROD-0850 | High | punch-double-coronas | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Punch Double Coronas, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0851 | High | punch-double-coronas | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Punch Double Coronas: Cuban cigar, medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0852 | High | punch-double-coronas | vendor | Cigarseurope.eu | Punch | shopify-api |
| PROD-0856 | High | punch-petit-coronations-dress-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Punch Petit Coronations Tubos, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0857 | High | punch-petit-coronations-dress-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Punch Petit Coronations Tubos: Cuban cigar, medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0858 | High | punch-petit-coronations-dress-box-of-25 | vendor | Cigarseurope.eu | Punch | shopify-api |
| PROD-0862 | High | punch-punch-punch | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Punch Punch, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0863 | High | punch-punch-punch | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Punch Punch: Cuban cigar, medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. Tracked shipping. 18+ only. | shopify-api |
| PROD-0864 | High | punch-punch-punch | vendor | Cigarseurope.eu | Punch | shopify-api |
| PROD-0868 | High | copy-of-punch-punch-punch-tubos-box-of-10-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Punch Punch Punch (Tubos), Box of 10 \| Cigars Europe | shopify-api |
| PROD-0869 | High | copy-of-punch-punch-punch-tubos-box-of-10-dress-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Punch Punch Punch (Tubos): Cuban cigar, medium strength. Box of 10, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0870 | High | copy-of-punch-punch-punch-tubos-box-of-10-dress-box | vendor | Cigarseurope.eu | Punch | shopify-api |
| PROD-0875 | High | punch-short-de-punch-box-of-10-semi-boite-nature | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Punch Short De Punch, Box of 10 \| Cigars Europe | shopify-api |
| PROD-0876 | High | punch-short-de-punch-box-of-10-semi-boite-nature | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Punch Short De Punch: Cuban cigar, medium strength. Box of 10, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0877 | High | punch-short-de-punch-box-of-10-semi-boite-nature | vendor | Cigarseurope.eu-Habanos S.A-II | Punch | shopify-api |
| PROD-0881 | High | punch-punch-48-lcdh | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Punch Punch 48 LCDH, Box of 10 \| Cigars Europe | shopify-api |
| PROD-0882 | High | punch-punch-48-lcdh | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Punch Punch 48 LCDH: Cuban cigar, medium strength. Box of 10, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0883 | High | punch-punch-48-lcdh | vendor | Cigarseurope.eu | Punch | shopify-api |
| PROD-0887 | High | quai-dorsay-coronas-claro | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Quai d'Orsay Coronas Claro, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0888 | High | quai-dorsay-coronas-claro | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Quai d'Orsay Coronas Claro: Cuban cigar, light strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0889 | High | quai-dorsay-coronas-claro | vendor | Cigarseurope.eu | Quai d'Orsay | shopify-api |
| PROD-0893 | High | quai-d-orsay-no-50-box-of-10-semi-boite-nature | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Quai d'Orsay No. 50, Box of 10 \| Cigars Europe | shopify-api |
| PROD-0894 | High | quai-d-orsay-no-50-box-of-10-semi-boite-nature | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Quai d'Orsay No. 50: Cuban cigar, light to medium strength. Box of 10, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0895 | High | quai-d-orsay-no-50-box-of-10-semi-boite-nature | vendor | Cigarseurope.eu | Quai d'Orsay | shopify-api |
| PROD-0899 | High | quai-dorsay-no-50-box-of-25-semi-boite-nature | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Quai d'Orsay No. 50, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0900 | High | quai-dorsay-no-50-box-of-25-semi-boite-nature | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Quai d'Orsay No. 50: Cuban cigar, light to medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0901 | High | quai-dorsay-no-50-box-of-25-semi-boite-nature | vendor | Cigarseurope.eu | Quai d'Orsay | shopify-api |
| PROD-0905 | High | quai-dorsay-no-54 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Quai d'Orsay No. 54, Box of 10 \| Cigars Europe | shopify-api |
| PROD-0906 | High | quai-dorsay-no-54 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Quai d'Orsay No. 54: Cuban cigar, light strength. Box of 10, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0907 | High | quai-dorsay-no-54 | vendor | Cigarseurope.eu | Quai d'Orsay | shopify-api |
| PROD-0911 | High | quai-dorsay-no-54-box-of-25-semi-boite-nature-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Quai d'Orsay No. 54, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0912 | High | quai-dorsay-no-54-box-of-25-semi-boite-nature-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Quai d'Orsay No. 54: Cuban cigar, light strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0913 | High | quai-dorsay-no-54-box-of-25-semi-boite-nature-box | vendor | Cigarseurope.eu | Quai d'Orsay | shopify-api |
| PROD-0917 | High | quintero-brevas-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Quintero y Hermano Brevas, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0918 | High | quintero-brevas-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Quintero y Hermano Brevas: Cuban cigar, medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0919 | High | quintero-brevas-box-of-25 | vendor | Cigarseurope.eu | Quintero y Hermano | shopify-api |
| PROD-0924 | High | quintero-londres-extra-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Quintero y Hermano Londres Extra, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0925 | High | quintero-londres-extra-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Quintero y Hermano Londres Extra: Cuban cigar, medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0926 | High | quintero-londres-extra-box-of-25 | vendor | Cigarseurope.eu | Quintero y Hermano | shopify-api |
| PROD-0930 | High | quintero-panetelas-box-of-25-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Quintero y Hermano Panetelas, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0931 | High | quintero-panetelas-box-of-25-dress-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Quintero y Hermano Panetelas: Cuban cigar, medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0932 | High | quintero-panetelas-box-of-25-dress-box | vendor | Cigarseurope.eu | Quintero y Hermano | shopify-api |
| PROD-0936 | High | quintero-petit-quintero | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Quintero y Hermano Petit Quintero, Box of 50 \| Cigars Europe | shopify-api |
| PROD-0937 | High | quintero-petit-quintero | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Quintero y Hermano Petit Quintero: Cuban cigar, medium strength. Box of 50, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0938 | High | quintero-petit-quintero | vendor | Cigarseurope.eu | Quintero y Hermano | shopify-api |
| PROD-0942 | High | quintero-tubulares | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Quintero y Hermano Tubulares (Tubos), Box of 15 | shopify-api |
| PROD-0943 | High | quintero-tubulares | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Quintero y Hermano Tubulares (Tubos): Cuban cigar, medium strength. Box of 15, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0944 | High | quintero-tubulares | vendor | Cigarseurope.eu-Habanos S.A-II | Quintero y Hermano | shopify-api |
| PROD-0948 | High | rafael-gonzalez-panetelas-box-of-25-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Rafael González Panetelas Extra, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0949 | High | rafael-gonzalez-panetelas-box-of-25-dress-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Rafael González Panetelas Extra: Cuban cigar, light strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0950 | High | rafael-gonzalez-panetelas-box-of-25-dress-box | vendor | Cigarseurope.eu | Rafael González | shopify-api |
| PROD-0954 | High | rafael-gonzalez-perlas | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Rafael González Perlas, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0955 | High | rafael-gonzalez-perlas | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Rafael González Perlas: Cuban cigar, light to medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe (Dress Box). 18+ only. | shopify-api |
| PROD-0956 | High | rafael-gonzalez-perlas | vendor | Cigarseurope.eu | Rafael González | shopify-api |
| PROD-0960 | High | rafael-gonzalez-petit-coronas | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Rafael González Petit Coronas, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0961 | High | rafael-gonzalez-petit-coronas | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Rafael González Petit Coronas: Cuban cigar, light strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0962 | High | rafael-gonzalez-petit-coronas | vendor | Cigarseurope.eu | Rafael González | shopify-api |
| PROD-0966 | High | rafael-gonzalez-perlas-box-of-25-pack-of-5s | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Rafael González Perlas, Box of 25 (Pack of 5's) | shopify-api |
| PROD-0967 | High | rafael-gonzalez-perlas-box-of-25-pack-of-5s | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Rafael González Perlas: Cuban cigar, light to medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe (Pack of 5's). 18+ only. | shopify-api |
| PROD-0968 | High | rafael-gonzalez-perlas-box-of-25-pack-of-5s | vendor | Cigarseurope.eu | Rafael González | shopify-api |
| PROD-0972 | High | ramon-allones-allones-specially-selected | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Ramón Allones Allones Specially Selected, Box of 25 | shopify-api |
| PROD-0973 | High | ramon-allones-allones-specially-selected | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Ramón Allones Allones Specially Selected: Cuban cigar, medium to full strength. Box of 25 with Habanos seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0974 | High | ramon-allones-allones-specially-selected | vendor | Cigarseurope.eu | Ramón Allones | shopify-api |
| PROD-0978 | High | ramon-allones-allones-specially-selected-box-of-50-slide-lid-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Ramón Allones Allones Specially Selected, Box of 50 | shopify-api |
| PROD-0979 | High | ramon-allones-allones-specially-selected-box-of-50-slide-lid-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Ramón Allones Allones Specially Selected: Cuban cigar, medium to full strength. Box of 50 with Habanos seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0980 | High | ramon-allones-allones-specially-selected-box-of-50-slide-lid-box | vendor | Cigarseurope.eu-Habanos S.A-II | Ramón Allones | shopify-api |
| PROD-0984 | High | ramon-allones-gigantes | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Ramón Allones Gigantes, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0985 | High | ramon-allones-gigantes | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Ramón Allones Gigantes: Cuban cigar, full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0986 | High | ramon-allones-gigantes | vendor | Cigarseurope.eu | Ramón Allones | shopify-api |
| PROD-0990 | High | allones-superiores-lch | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Ramón Allones Allones Superiores, Box of 10 | shopify-api |
| PROD-0991 | High | allones-superiores-lch | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Ramón Allones Allones Superiores (lcdh Exclusive Release): Cuban cigar, full strength. Box of 10 with Habanos seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0992 | High | allones-superiores-lch | vendor | Cigarseurope.eu-III | Ramón Allones | shopify-api |
| PROD-0996 | High | romeo-y-julieta-belicosos | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Belicosos, Box of 25 \| Cigars Europe | shopify-api |
| PROD-0997 | High | romeo-y-julieta-belicosos | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Belicosos: Cuban cigar, medium to full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-0998 | High | romeo-y-julieta-belicosos | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1001 | High | romeo-y-julieta-belvederes | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Belvederes, Box of 25 \| Cigars Europe | shopify-api |
| PROD-1002 | High | romeo-y-julieta-belvederes | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Belvederes: Cuban cigar, medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1003 | High | romeo-y-julieta-belvederes | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1007 | High | romeo-y-julieta-cazadores-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Cazadores, Box of 25 \| Cigars Europe | shopify-api |
| PROD-1008 | High | romeo-y-julieta-cazadores-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Cazadores: Cuban cigar, full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1009 | High | romeo-y-julieta-cazadores-box-of-25 | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1012 | High | romeo-y-julieta-cedros-de-luxe-no-1-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Cedros de Luxe No.1, Box of 25 | shopify-api |
| PROD-1013 | High | romeo-y-julieta-cedros-de-luxe-no-1-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Cedros de Luxe No.1: Cuban cigar, medium to full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1014 | High | romeo-y-julieta-cedros-de-luxe-no-1-box-of-25 | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1018 | High | romeo-y-julieta-cedros-de-luxe-no-2-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Cedros de Luxe No.2, Box of 25 | shopify-api |
| PROD-1019 | High | romeo-y-julieta-cedros-de-luxe-no-2-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Cedros de Luxe No.2: Cuban cigar, medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1020 | High | romeo-y-julieta-cedros-de-luxe-no-2-box-of-25 | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1024 | High | romeo-y-julieta-cedros-de-luxe-no-3-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Cedros de Luxe No.3, Box of 25 | shopify-api |
| PROD-1025 | High | romeo-y-julieta-cedros-de-luxe-no-3-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Cedros de Luxe No.3: Cuban cigar, medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1026 | High | romeo-y-julieta-cedros-de-luxe-no-3-box-of-25 | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1030 | High | romeo-y-julieta-churchills-tubos-box-of-25-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Churchills (Tubos), Box of 25 (Dress Box) | shopify-api |
| PROD-1031 | High | romeo-y-julieta-churchills-tubos-box-of-25-dress-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Churchills (Tubos): Cuban cigar, medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe (Dress Box). 18+ only. | shopify-api |
| PROD-1032 | High | romeo-y-julieta-churchills-tubos-box-of-25-dress-box | vendor | Cigarseurope.eu-Habanos S.A-II | Romeo y Julieta | shopify-api |
| PROD-1036 | High | romeo-y-julieta-churchills-tubos-box-of-10-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Churchills (Tubos), Box of 15 | shopify-api |
| PROD-1037 | High | romeo-y-julieta-churchills-tubos-box-of-10-dress-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Churchills (Tubos): Cuban cigar, medium strength. Box of 15, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1038 | High | romeo-y-julieta-churchills-tubos-box-of-10-dress-box | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1041 | High | copy-of-romeo-y-julieta-churchills-tubos-box-of-25-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Churchills (Tubos), Box of 25 (Dress Box) [DUPLICATE PRODUCT – NEEDS OWNER: confirm pack, then differentiate] | owner |
| PROD-1042 | High | copy-of-romeo-y-julieta-churchills-tubos-box-of-25-dress-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Churchills (Tubos): Cuban cigar, medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe (Dress Box). 18+ only. [DUPLICATE PRODUCT – NEEDS OWNER: confirm pack, then differentiate] | owner |
| PROD-1043 | High | copy-of-romeo-y-julieta-churchills-tubos-box-of-25-dress-box | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1051 | High | romeo-y-julieta-exhibicion-no-4 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Exhibición No. 4, Box of 25 \| Cigars Europe | shopify-api |
| PROD-1052 | High | romeo-y-julieta-exhibicion-no-4 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Exhibición No. 4: Cuban cigar, medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1053 | High | romeo-y-julieta-exhibicion-no-4 | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1057 | High | romeo-y-julieta-maravillas-8 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Maravillas 8, Box of 8 \| Cigars Europe | shopify-api |
| PROD-1058 | High | romeo-y-julieta-maravillas-8 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Maravillas 8: Cuban cigar, medium strength. Box of 8, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1059 | High | romeo-y-julieta-maravillas-8 | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1063 | High | romeo-y-julieta-mille-fleurs | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Mille Fleurs, Box of 10 \| Cigars Europe | shopify-api |
| PROD-1064 | High | romeo-y-julieta-mille-fleurs | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Mille Fleurs: Cuban cigar, medium strength. Box of 10, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1065 | High | romeo-y-julieta-mille-fleurs | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1069 | High | romeo-y-julieta-mille-fleurs-box-of-25-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Mille Fleurs, Box of 25 \| Cigars Europe | shopify-api |
| PROD-1070 | High | romeo-y-julieta-mille-fleurs-box-of-25-dress-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Mille Fleurs: Cuban cigar, medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1071 | High | romeo-y-julieta-mille-fleurs-box-of-25-dress-box | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1075 | High | romeo-y-julieta-mille-fleurs-1 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Petit Churchills, Box of 25 \| Cigars Europe | shopify-api |
| PROD-1076 | High | romeo-y-julieta-mille-fleurs-1 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Petit Churchills: Cuban cigar, medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1077 | High | romeo-y-julieta-mille-fleurs-1 | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1082 | High | romeo-y-julieta-petit-churchills-tubos-pack-of-3 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Petit Churchills (Tubos), Box of 15 | shopify-api |
| PROD-1083 | High | romeo-y-julieta-petit-churchills-tubos-pack-of-3 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Petit Churchills (Tubos): Cuban cigar, medium strength. Box of 15, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1084 | High | romeo-y-julieta-petit-churchills-tubos-pack-of-3 | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1089 | High | romeo-y-julieta-petit-coronas | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Petit Coronas, Box of 5 \| Cigars Europe | shopify-api |
| PROD-1090 | High | romeo-y-julieta-petit-coronas | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Petit Coronas: Cuban cigar, medium strength. Box of 5, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1091 | High | romeo-y-julieta-petit-coronas | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1093 | High | romeo-y-julieta-petit-julietas | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Petit Julietas, Box of 25 \| Cigars Europe | shopify-api |
| PROD-1094 | High | romeo-y-julieta-petit-julietas | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Petit Julietas: Cuban cigar, medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1095 | High | romeo-y-julieta-petit-julietas | vendor | Cigarseurope.eu-Habanos S.A-II | Romeo y Julieta | shopify-api |
| PROD-1099 | High | romeo-y-julieta-petit-julietas-5x5-box-pack-of-5 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Petit Julietas, Box of 5 \| Cigars Europe | shopify-api |
| PROD-1100 | High | romeo-y-julieta-petit-julietas-5x5-box-pack-of-5 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Petit Julietas: Cuban cigar, medium strength. Box of 5, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1101 | High | romeo-y-julieta-petit-julietas-5x5-box-pack-of-5 | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1105 | High | romeo-y-julieta-regalias-de-londres | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Regalias de Londres, Box of 25 | shopify-api |
| PROD-1106 | High | romeo-y-julieta-regalias-de-londres | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Regalias de Londres: Cuban cigar, medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1107 | High | romeo-y-julieta-regalias-de-londres | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1111 | High | romeo-y-julieta-romeo-no-1 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Romeo No. 1 (Tubos), Box of 25 | shopify-api |
| PROD-1112 | High | romeo-y-julieta-romeo-no-1 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Romeo No. 1 (Tubos): Cuban cigar, medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1113 | High | romeo-y-julieta-romeo-no-1 | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1116 | High | romeo-y-julieta-romeo-no-1-box-of-10-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Romeo No. 1 (Tubos), Box of 10 | shopify-api |
| PROD-1117 | High | romeo-y-julieta-romeo-no-1-box-of-10-dress-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Romeo No. 1 (Tubos): Cuban cigar, medium strength. Box of 10, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1118 | High | romeo-y-julieta-romeo-no-1-box-of-10-dress-box | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1123 | High | romeo-y-julieta-romeo-no-2-tubos-box-of-10-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Romeo No. 2 (Tubos), Box of 10 | shopify-api |
| PROD-1124 | High | romeo-y-julieta-romeo-no-2-tubos-box-of-10-dress-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Romeo No. 2 (Tubos): Cuban cigar, medium strength. Box of 10, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1125 | High | romeo-y-julieta-romeo-no-2-tubos-box-of-10-dress-box | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1129 | High | romeo-y-julieta-romeo-no-2-tubos-box-3x5-pack-of-3 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Romeo No. 2 (Tubos), Box of 15 | shopify-api |
| PROD-1130 | High | romeo-y-julieta-romeo-no-2-tubos-box-3x5-pack-of-3 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Romeo No. 2 (Tubos): Cuban cigar, medium strength. Box of 15, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1131 | High | romeo-y-julieta-romeo-no-2-tubos-box-3x5-pack-of-3 | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1135 | High | romeo-y-julieta-romeo-no-2-tubos-box-25-pack-of-5 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Romeo No. 2 (Tubos), Box of 5 | shopify-api |
| PROD-1136 | High | romeo-y-julieta-romeo-no-2-tubos-box-25-pack-of-5 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Romeo No. 2 (Tubos): Cuban cigar, medium strength. Box of 5, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1137 | High | romeo-y-julieta-romeo-no-2-tubos-box-25-pack-of-5 | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1141 | High | romeo-y-julieta-romeo-no-3 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Romeo No. 3, Box of 25 \| Cigars Europe | shopify-api |
| PROD-1142 | High | romeo-y-julieta-romeo-no-3 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Romeo No. 3: Cuban cigar, medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1143 | High | romeo-y-julieta-romeo-no-3 | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1147 | High | romeo-y-julieta-romeo-no-3-box-25-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Romeo No. 3, Box of 10 \| Cigars Europe | shopify-api |
| PROD-1148 | High | romeo-y-julieta-romeo-no-3-box-25-dress-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Romeo No. 3: Cuban cigar, medium strength. Box of 10, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1149 | High | romeo-y-julieta-romeo-no-3-box-25-dress-box | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1152 | High | romeo-y-julieta-romeo-no-3-box-15-pack-of-3 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Romeo No. 3 Tubos, Box of 15 \| Cigars Europe | shopify-api |
| PROD-1153 | High | romeo-y-julieta-romeo-no-3-box-15-pack-of-3 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Romeo No. 3 Tubos: Cuban cigar, medium strength. Box of 15, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1154 | High | romeo-y-julieta-romeo-no-3-box-15-pack-of-3 | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1158 | High | romeo-y-julieta-short-churchills-box-of-25-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Short Churchills, Box of 25 \| Cigars Europe | shopify-api |
| PROD-1160 | High | romeo-y-julieta-short-churchills-box-of-25-dress-box | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1164 | High | romeo-y-julieta-short-churchills-box-of-10-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Short Churchills, Box of 10 \| Cigars Europe | shopify-api |
| PROD-1166 | High | romeo-y-julieta-short-churchills-box-of-10-dress-box | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1170 | High | romeo-y-julieta-short-churchills-tubos-box-15-pack-of-3 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Short Churchills (Tubos), Box of 15 | shopify-api |
| PROD-1172 | High | romeo-y-julieta-short-churchills-tubos-box-15-pack-of-3 | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1175 | High | romeo-y-julieta-sports-largos-box-of-25-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Sports Largos, Box of 25 \| Cigars Europe | shopify-api |
| PROD-1176 | High | romeo-y-julieta-sports-largos-box-of-25-dress-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Sports Largos: Cuban cigar, medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1177 | High | romeo-y-julieta-sports-largos-box-of-25-dress-box | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1181 | High | romeo-y-julieta-wide-churchills | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1183 | High | romeo-y-julieta-wide-churchills-box-of-10-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Wide Churchills, Box of 10 \| Cigars Europe | shopify-api |
| PROD-1184 | High | romeo-y-julieta-wide-churchills-box-of-10-dress-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Wide Churchills: Cuban cigar, medium to full strength. Box of 10, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1185 | High | romeo-y-julieta-wide-churchills-box-of-10-dress-box | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1188 | High | romeo-y-julieta-cedros-de-luxe-lcdh-exclusive-box-of-10-semi-boite-nature | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Cedros de Luxe (lcdh Exclusive), Box of 10 | shopify-api |
| PROD-1189 | High | romeo-y-julieta-cedros-de-luxe-lcdh-exclusive-box-of-10-semi-boite-nature | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Cedros de Luxe (lcdh Exclusive): Cuban cigar, medium to full strength. Box of 10 with Habanos seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1190 | High | romeo-y-julieta-cedros-de-luxe-lcdh-exclusive-box-of-10-semi-boite-nature | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1194 | High | romeo-y-julieta-petit-royales | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Petit Royales, Box of 25 \| Cigars Europe | shopify-api |
| PROD-1195 | High | romeo-y-julieta-petit-royales | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Petit Royales: Cuban cigar, medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1196 | High | romeo-y-julieta-petit-royales | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1200 | High | romeo-y-julieta-petit-royales-tubos-box-15-pack-of | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Petit Royales (Tubos), Box of 15 | shopify-api |
| PROD-1201 | High | romeo-y-julieta-petit-royales-tubos-box-15-pack-of | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Petit Royales (Tubos): Cuban cigar, medium strength. Box of 15, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1202 | High | romeo-y-julieta-petit-royales-tubos-box-15-pack-of | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1205 | High | romeo-y-julieta-club-kings | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Club Kings, Box of 50 \| Cigars Europe | shopify-api |
| PROD-1206 | High | romeo-y-julieta-club-kings | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Club Kings: Cuban cigar, medium strength. Box of 50, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1207 | High | romeo-y-julieta-club-kings | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1211 | High | saint-luis-rey-regios | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Saint Luis Rey Regios, Box of 25 \| Cigars Europe | shopify-api |
| PROD-1212 | High | saint-luis-rey-regios | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Saint Luis Rey Regios: Cuban cigar, medium to full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1213 | High | saint-luis-rey-regios | vendor | Cigarseurope.eu | Saint Luis Rey | shopify-api |
| PROD-1217 | High | san-cristobal-de-la-habana-el-principe-box-of-25-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | San Cristóbal de La Habana El Príncipe, Box of 25 | shopify-api |
| PROD-1218 | High | san-cristobal-de-la-habana-el-principe-box-of-25-dress-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | San Cristóbal de La Habana El Príncipe: Cuban cigar, mild to medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1219 | High | san-cristobal-de-la-habana-el-principe-box-of-25-dress-box | vendor | Cigarseurope.eu | San Cristóbal de La Habana | shopify-api |
| PROD-1223 | High | san-cristobal-de-la-habana-la-fuerza | seo.title | (empty – renders product title + " – Cigarseurope.eu") | San Cristóbal de La Habana La Fuerza, Box of 25 | shopify-api |
| PROD-1224 | High | san-cristobal-de-la-habana-la-fuerza | seo.description | (empty – Google gets "Brief Introduction: …" from body) | San Cristóbal de La Habana La Fuerza: Cuban cigar, light to medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1225 | High | san-cristobal-de-la-habana-la-fuerza | vendor | Cigarseurope.eu | San Cristóbal de La Habana | shopify-api |
| PROD-1229 | High | san-cristobal-de-la-habana-la-punta | seo.title | (empty – renders product title + " – Cigarseurope.eu") | San Cristóbal de La Habana La Punta, Box of 25 | shopify-api |
| PROD-1230 | High | san-cristobal-de-la-habana-la-punta | seo.description | (empty – Google gets "Brief Introduction: …" from body) | San Cristóbal de La Habana La Punta: Cuban cigar, mild to medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1231 | High | san-cristobal-de-la-habana-la-punta | vendor | Cigarseurope.eu-Habanos S.A-II | San Cristóbal de La Habana | shopify-api |
| PROD-1235 | High | san-cristobal-de-la-habana-jarra-torreon-lcdh-exclusive-jar-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | San Cristóbal de La Habana Jarra Torreon LCDH Exclusive | shopify-api |
| PROD-1236 | High | san-cristobal-de-la-habana-jarra-torreon-lcdh-exclusive-jar-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | San Cristóbal de La Habana Jarra Torreon LCDH Exclusive: Cuban cigar, medium to full strength. Boxed with Habanos seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1237 | High | san-cristobal-de-la-habana-jarra-torreon-lcdh-exclusive-jar-of-25 | vendor | Cigarseurope.eu-III | San Cristóbal de La Habana | shopify-api |
| PROD-1241 | High | san-cristobal-de-la-habana-prado-lcdh-hs-box-of-10-varnished-semi-boite-nature-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | San Cristóbal de La Habana Prado LCDH & HS, Box of 10 | shopify-api |
| PROD-1242 | High | san-cristobal-de-la-habana-prado-lcdh-hs-box-of-10-varnished-semi-boite-nature-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | San Cristóbal de La Habana Prado LCDH & HS: Cuban cigar, medium strength. Box of 10, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1243 | High | san-cristobal-de-la-habana-prado-lcdh-hs-box-of-10-varnished-semi-boite-nature-box | vendor | Cigarseurope.eu | San Cristóbal de La Habana | shopify-api |
| PROD-1247 | High | sancho-panza-belicosos-box-of-25-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Sancho Panza Belicosos, Box of 25 \| Cigars Europe | shopify-api |
| PROD-1248 | High | sancho-panza-belicosos-box-of-25-dress-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Sancho Panza Belicosos: Cuban cigar, mild to medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1249 | High | sancho-panza-belicosos-box-of-25-dress-box | vendor | Cigarseurope.eu | Sancho Panza | shopify-api |
| PROD-1253 | High | sancho-panza-non-plus-box-of-25-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Sancho Panza Non Plus, Box of 25 \| Cigars Europe | shopify-api |
| PROD-1254 | High | sancho-panza-non-plus-box-of-25-dress-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Sancho Panza Non Plus: Cuban cigar, medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1255 | High | sancho-panza-non-plus-box-of-25-dress-box | vendor | Cigarseurope.eu | Sancho Panza | shopify-api |
| PROD-1259 | High | trinidad-coloniales-box-of-24-varnished-semi-boite-nature | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Trinidad Coloniales, Box of 24 \| Cigars Europe | shopify-api |
| PROD-1260 | High | trinidad-coloniales-box-of-24-varnished-semi-boite-nature | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Trinidad Coloniales: Cuban cigar, medium strength. Box of 24, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1261 | High | trinidad-coloniales-box-of-24-varnished-semi-boite-nature | vendor | Cigarseurope.eu | Trinidad | shopify-api |
| PROD-1267 | High | trinidad-fundadores-box-24 | vendor | Cigarseurope.eu | Trinidad | shopify-api |
| PROD-1271 | High | trinidad-esmeralda | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Trinidad Esmeralda, Box of 12 \| Cigars Europe | shopify-api |
| PROD-1272 | High | trinidad-esmeralda | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Trinidad Esmeralda: Cuban cigar, medium strength. Box of 12, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1273 | High | trinidad-esmeralda | vendor | Cigarseurope.eu | Trinidad | shopify-api |
| PROD-1277 | High | trinidad-reyes-box-of-24-semi-boite-nature | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Trinidad Reyes, Box of 24 \| Cigars Europe | shopify-api |
| PROD-1278 | High | trinidad-reyes-box-of-24-semi-boite-nature | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Trinidad Reyes: Cuban cigar, medium strength. Box of 24, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1279 | High | trinidad-reyes-box-of-24-semi-boite-nature | vendor | Cigarseurope.eu-Habanos S.A-II | Trinidad | shopify-api |
| PROD-1284 | High | trinidad-vigia | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Trinidad Vigia: Cuban cigar, medium-full strength. Box of 12, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1285 | High | trinidad-vigia | vendor | Cigarseurope.eu-Habanos S.A-II | Trinidad | shopify-api |
| PROD-1289 | High | trinidad-vigia-box-of-12-varnished-semi-boite-nature | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Trinidad Vigia (Tubos), Box of 15 \| Cigars Europe | shopify-api |
| PROD-1290 | High | trinidad-vigia-box-of-12-varnished-semi-boite-nature | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Trinidad Vigia (Tubos): Cuban cigar, medium-full strength. Box of 15, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1291 | High | trinidad-vigia-box-of-12-varnished-semi-boite-nature | vendor | Cigarseurope.eu | Trinidad | shopify-api |
| PROD-1295 | High | trinidad-la-trova-lcdh-exclusive-box-of-12-semi-boite-nature | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Trinidad LA Trova (lcdh Exclusive), Box of 12 | shopify-api |
| PROD-1296 | High | trinidad-la-trova-lcdh-exclusive-box-of-12-semi-boite-nature | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Trinidad LA Trova (lcdh Exclusive): Cuban cigar, medium-full strength. Box of 12, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1297 | High | trinidad-la-trova-lcdh-exclusive-box-of-12-semi-boite-nature | vendor | Cigarseurope.eu-Habanos S.A-II | Trinidad | shopify-api |
| PROD-1303 | High | vegas-robaina-don-alejandro | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Vegas Robaina Don Alejandro, Box of 25 \| Cigars Europe | shopify-api |
| PROD-1304 | High | vegas-robaina-don-alejandro | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Vegas Robaina Don Alejandro: Cuban cigar, medium to full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1305 | High | vegas-robaina-don-alejandro | vendor | Cigarseurope.eu | Vegas Robaina | shopify-api |
| PROD-1309 | High | vegas-robaina-famosos | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Vegas Robaina Famosos, Box of 25 \| Cigars Europe | shopify-api |
| PROD-1310 | High | vegas-robaina-famosos | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Vegas Robaina Famosos: Cuban cigar, medium to full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1311 | High | vegas-robaina-famosos | vendor | Cigarseurope.eu-Habanos S.A-II | Vegas Robaina | shopify-api |
| PROD-1315 | High | vegas-robaina-unicos | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Vegas Robaina Unicos, Box of 25 \| Cigars Europe | shopify-api |
| PROD-1316 | High | vegas-robaina-unicos | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Vegas Robaina Unicos: Cuban cigar, medium to full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1317 | High | vegas-robaina-unicos | vendor | Cigarseurope.eu | Vegas Robaina | shopify-api |
| PROD-1321 | High | vegueros-entretiempos | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Vegueros Entretiempos \| Cigars Europe | shopify-api |
| PROD-1322 | High | vegueros-entretiempos | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Vegueros Entretiempos: Cuban cigar, medium to full strength. Boxed, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1323 | High | vegueros-entretiempos | vendor | Cigarseurope.eu-Habanos S.A-II | Vegueros | shopify-api |
| PROD-1327 | High | vegueros-mananitas-metal-tin-of-16 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Vegueros Mañanitas \| Cigars Europe | shopify-api |
| PROD-1328 | High | vegueros-mananitas-metal-tin-of-16 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Vegueros Mañanitas: Cuban cigar, medium to full strength. Boxed, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1329 | High | vegueros-mananitas-metal-tin-of-16 | vendor | Cigarseurope.eu | Vegueros | shopify-api |
| PROD-1333 | High | vegueros-tapados-can-metal-tin-of-16 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Vegueros Tapados \| Cigars Europe | shopify-api |
| PROD-1334 | High | vegueros-tapados-can-metal-tin-of-16 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Vegueros Tapados: Cuban cigar, medium to full strength. Boxed, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1335 | High | vegueros-tapados-can-metal-tin-of-16 | vendor | Cigarseurope.eu | Vegueros | shopify-api |
| PROD-1339 | High | vegueros-centrofinos-can | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Vegueros Centrofinos \| Cigars Europe | shopify-api |
| PROD-1340 | High | vegueros-centrofinos-can | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Vegueros Centrofinos: Cuban cigar, medium to full strength. Boxed, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1341 | High | vegueros-centrofinos-can | vendor | Cigarseurope.eu | Vegueros | shopify-api |
| PROD-1345 | High | romeo-y-julieta-piramides-anejados-box-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Pirámides Añejados, Box of 25 | shopify-api |
| PROD-1346 | High | romeo-y-julieta-piramides-anejados-box-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Pirámides Añejados: Cuban cigar, medium to full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1347 | High | romeo-y-julieta-piramides-anejados-box-25 | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1351 | High | h-upmann-regalias-dress-box-of-50-tin-of-5 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | H. Upmann Regalias, Box of 50 \| Cigars Europe | shopify-api |
| PROD-1352 | High | h-upmann-regalias-dress-box-of-50-tin-of-5 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | H. Upmann Regalias: Cuban cigar from Habanos S.A. Box of 50, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1353 | High | h-upmann-regalias-dress-box-of-50-tin-of-5 | vendor | Cigarseurope.eu | H. Upmann | shopify-api |
| PROD-1357 | High | romeo-y-julieta-wide-churchills-tubos-box-of-15-pack-of-3s | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Wide Churchills (Tubos), Box of 15 | shopify-api |
| PROD-1358 | High | romeo-y-julieta-wide-churchills-tubos-box-of-15-pack-of-3s | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Wide Churchills (Tubos): Cuban cigar, medium to full strength. Box of 15, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1359 | High | romeo-y-julieta-wide-churchills-tubos-box-of-15-pack-of-3s | vendor | Cigarseurope.eu-Habanos S.A-II | Romeo y Julieta | shopify-api |
| PROD-1363 | High | cohiba-robustos-tubos-box-of-15-3x5s-pack | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cohiba Robustos (Tubos), Box of 15 \| Cigars Europe | shopify-api |
| PROD-1364 | High | cohiba-robustos-tubos-box-of-15-3x5s-pack | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cohiba Robustos (Tubos): Cuban cigar from Habanos S.A. Box of 15, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1365 | High | cohiba-robustos-tubos-box-of-15-3x5s-pack | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-1371 | High | diplomaticos-nortenos-re-canada-2018 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Diplomáticos Nortenos RE Canada 2018, Box of 10 | shopify-api |
| PROD-1372 | High | diplomaticos-nortenos-re-canada-2018 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Diplomáticos Nortenos RE Canada 2018: Cuban cigar, medium strength. Box of 10, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1373 | High | diplomaticos-nortenos-re-canada-2018 | vendor | Cigarseurope.eu-HabanosS.A.-II | Diplomáticos | shopify-api |
| PROD-1378 | High | h-upmann-robustos-anejados-dress-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | H. Upmann Robustos Anejados, Box of 25 \| Cigars Europe | shopify-api |
| PROD-1379 | High | h-upmann-robustos-anejados-dress-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | H. Upmann Robustos Anejados: Cuban cigar, mild to medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1380 | High | h-upmann-robustos-anejados-dress-box-of-25 | vendor | Cigarseurope.eu | H. Upmann | shopify-api |
| PROD-1385 | High | hoyo-de-monterrey-petit-belicosos-travel-humidor | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Hoyo de Monterrey Petit Belicosos Travel Humidor, Box of 15 | shopify-api |
| PROD-1386 | High | hoyo-de-monterrey-petit-belicosos-travel-humidor | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Hoyo de Monterrey Petit Belicosos Travel Humidor: Cuban cigar, medium strength. Box of 15 with Habanos seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1387 | High | hoyo-de-monterrey-petit-belicosos-travel-humidor | vendor | Cigarseurope.eu | Hoyo de Monterrey | shopify-api |
| PROD-1393 | High | punch-platinos-re-india-2009-box-of-25-numbered-semi-boite-nature-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Punch Platino Edición Regional India 2009, Box of 25 | shopify-api |
| PROD-1394 | High | punch-platinos-re-india-2009-box-of-25-numbered-semi-boite-nature-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Punch Platino Edición Regional India 2009: Cuban cigar, medium to full strength. Box of 25 with Habanos seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1395 | High | punch-platinos-re-india-2009-box-of-25-numbered-semi-boite-nature-box | vendor | Cigarseurope.eu-Habanos S.A-II | Punch | shopify-api |
| PROD-1403 | High | san-cristobal-de-la-habana-mercaderes-lcdh | seo.description | (empty – Google gets "Brief Introduction: …" from body) | San Cristóbal de La Habana Mercaderes (lcdh): Cuban cigar, medium to full strength. Box of 25 with Habanos seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1404 | High | san-cristobal-de-la-habana-mercaderes-lcdh | vendor | Cigarseurope.eu-III | San Cristóbal de La Habana | shopify-api |
| PROD-1407 | High | jose-l-piedra-petit-caballeros-box-12-x-4 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | José L. Piedra Petit Caballeros, Box of 30 \| Cigars Europe | shopify-api |
| PROD-1408 | High | jose-l-piedra-petit-caballeros-box-12-x-4 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | José L. Piedra Petit Caballeros: Cuban cigar, medium strength. Box of 30, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1409 | High | jose-l-piedra-petit-caballeros-box-12-x-4 | vendor | Cigarseurope.eu | José L. Piedra | shopify-api |
| PROD-1413 | High | jose-l-piedra-brevas-5x5-packs-packs-of-5s | seo.title | (empty – renders product title + " – Cigarseurope.eu") | José L. Piedra Brevas \| Cigars Europe | shopify-api |
| PROD-1414 | High | jose-l-piedra-brevas-5x5-packs-packs-of-5s | seo.description | (empty – Google gets "Brief Introduction: …" from body) | José L. Piedra Brevas: Cuban cigar, medium to full strength. Boxed, genuine Habanos with warranty seal, from Cigars Europe (Packs of 5's). 18+ only. | shopify-api |
| PROD-1415 | High | jose-l-piedra-brevas-5x5-packs-packs-of-5s | vendor | Cigarseurope.eu-Habanos S.A-II | José L. Piedra | shopify-api |
| PROD-1419 | High | jose-l-piedra-brevas-5x5-x2-packs-packs-of-5s-1 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | José L. Piedra Brevas | shopify-api |
| PROD-1420 | High | jose-l-piedra-brevas-5x5-x2-packs-packs-of-5s-1 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | José L. Piedra Brevas: Cuban cigar, medium to full strength. Boxed, genuine Habanos with warranty seal, from Cigars Europe (Packs of 5's). 18+ only. [DUPLICATE PRODUCT – NEEDS OWNER: confirm pack, then differentiate] | owner |
| PROD-1421 | High | jose-l-piedra-brevas-5x5-x2-packs-packs-of-5s-1 | vendor | Cigarseurope.eu | José L. Piedra | shopify-api |
| PROD-1425 | High | flor-de-cano-petit-coronas-dress-box-of-25-x-2 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | La Flor de Cano Petit Coronas, Box of 50 \| Cigars Europe | shopify-api |
| PROD-1426 | High | flor-de-cano-petit-coronas-dress-box-of-25-x-2 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | La Flor de Cano Petit Coronas: Cuban cigar, mild to medium strength. Box of 50, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1427 | High | flor-de-cano-petit-coronas-dress-box-of-25-x-2 | vendor | Cigarseurope.eu-Habanos S.A.-II | La Flor de Cano | shopify-api |
| PROD-1430 | High | la-gloria-cubana-serie-d-no-5-regional-edition-espana-2017 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | La Gloria Cubana Serie D No.5 Regional Edition Espana 2017 | shopify-api |
| PROD-1431 | High | la-gloria-cubana-serie-d-no-5-regional-edition-espana-2017 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | La Gloria Cubana Serie D No.5 Regional Edition Espana 2017: Cuban cigar, medium strength. Box of 10 with Habanos seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1432 | High | la-gloria-cubana-serie-d-no-5-regional-edition-espana-2017 | vendor | Cigarseurope.eu | La Gloria Cubana | shopify-api |
| PROD-1437 | High | partagas-shorts-box-of-25-x-2-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Partagás Shorts, Box of 50 | shopify-api |
| PROD-1438 | High | partagas-shorts-box-of-25-x-2-dress-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Partagás Shorts: Cuban cigar, medium strength. Box of 50, genuine Habanos with warranty seal, from Cigars Europe (50 Sticks). 18+ only. | shopify-api |
| PROD-1439 | High | partagas-shorts-box-of-25-x-2-dress-box | vendor | Cigarseurope.eu | Partagás | shopify-api |
| PROD-1444 | High | romeo-y-julieta-churchill-anejados-a-t-box-of-25-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Churchill Anejados (tubos), Box of 25 | shopify-api |
| PROD-1445 | High | romeo-y-julieta-churchill-anejados-a-t-box-of-25-dress-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Churchill Anejados (tubos): Cuban cigar, medium to full strength. Box of 25 with Habanos seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1446 | High | romeo-y-julieta-churchill-anejados-a-t-box-of-25-dress-box | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1451 | High | romeo-y-julieta-romeo-no-2-tubos-box-of-50-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Romeo No. 2 (Tubos), Box of 50 | shopify-api |
| PROD-1452 | High | romeo-y-julieta-romeo-no-2-tubos-box-of-50-dress-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Romeo No. 2 (Tubos): Cuban cigar, medium strength. Box of 50, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1453 | High | romeo-y-julieta-romeo-no-2-tubos-box-of-50-dress-box | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1457 | High | quintero-tubulares-tubos-box-15-x-2-pack-of-3s | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Quintero y Hermano Tubulares (Tubos), Box of 30 | shopify-api |
| PROD-1458 | High | quintero-tubulares-tubos-box-15-x-2-pack-of-3s | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Quintero y Hermano Tubulares (Tubos): Cuban cigar, medium strength. Box of 30, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1459 | High | quintero-tubulares-tubos-box-15-x-2-pack-of-3s | vendor | Cigarseurope.eu-Habanos S.A-II | Quintero y Hermano | shopify-api |
| PROD-1463 | High | quintero-petit-quintero-box-of-25 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Quintero y Hermano Petit Quintero, Box of 25 \| Cigars Europe | shopify-api |
| PROD-1464 | High | quintero-petit-quintero-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Quintero y Hermano Petit Quintero: Cuban cigar, medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1465 | High | quintero-petit-quintero-box-of-25 | vendor | Cigarseurope.eu | Quintero y Hermano | shopify-api |
| PROD-1469 | High | quintero-panetelas-box-of-25-x-2-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Quintero y Hermano Panetelas, Box of 50 \| Cigars Europe | shopify-api |
| PROD-1470 | High | quintero-panetelas-box-of-25-x-2-dress-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Quintero y Hermano Panetelas: Cuban cigar, medium strength. Box of 50, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1471 | High | quintero-panetelas-box-of-25-x-2-dress-box | vendor | Cigarseurope.eu | Quintero y Hermano | shopify-api |
| PROD-1475 | High | rafael-gonzalez-88-regional-edition-asia-pacifico-2016-box-of-10-dress-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Rafael González 88 Regional Edition Asia Pacifico 2016, Box | shopify-api |
| PROD-1476 | High | rafael-gonzalez-88-regional-edition-asia-pacifico-2016-box-of-10-dress-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Rafael González 88 Regional Edition Asia Pacifico 2016: Cuban cigar, 137 mm x 48 ring gauge, medium strength. Box of 10, from Cigars Europe. | shopify-api |
| PROD-1477 | High | rafael-gonzalez-88-regional-edition-asia-pacifico-2016-box-of-10-dress-box | vendor | Cigarseurope.eu | Rafael González | shopify-api |
| PROD-1483 | High | trinidad-reyes-box-of-12-x-2-semi-boite-nature | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Trinidad Reyes, Box of 12 \| Cigars Europe | shopify-api |
| PROD-1484 | High | trinidad-reyes-box-of-12-x-2-semi-boite-nature | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Trinidad Reyes: Cuban cigar, medium strength. Box of 12, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1485 | High | trinidad-reyes-box-of-12-x-2-semi-boite-nature | vendor | Cigarseurope.eu-Habanos S.A-II | Trinidad | shopify-api |
| PROD-1489 | High | cohiba-50th-aniversario-travel-humidor | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cohiba 50th Aniversario Travel Humidor, Box of 8 | shopify-api |
| PROD-1490 | High | cohiba-50th-aniversario-travel-humidor | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cohiba 50th Aniversario Travel Humidor: Cuban cigar from Habanos S.A. Box of 8, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1491 | High | cohiba-50th-aniversario-travel-humidor | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-1496 | High | cohiba-medio-siglo-box-25 | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-1502 | High | cohiba-medio-siglo-tubos-box-15 | vendor | Cigarseurope.eu-Habanos S.A-HUNG | Cohiba | shopify-api |
| PROD-1507 | High | cohiba-talisman-el-2017-box-of-10-slb | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-1509 | High | hoyo-de-monterrey-primaveras-year-of-the-ox-box-of-18-luxury-boite-nature-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Hoyo de Monterrey Primaveras 2021, Box of 18 | shopify-api |
| PROD-1510 | High | hoyo-de-monterrey-primaveras-year-of-the-ox-box-of-18-luxury-boite-nature-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Hoyo de Monterrey Primaveras 2021 (Year of the Ox, China): Cuban cigar from Habanos S.A. Box of 18 with Habanos seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1511 | High | hoyo-de-monterrey-primaveras-year-of-the-ox-box-of-18-luxury-boite-nature-box | vendor | Cigarseurope.eu-Habanos S.A-II | Hoyo de Monterrey | shopify-api |
| PROD-1518 | High | h-upmann-propios-el-2018 | vendor | Cigarseurope.eu | H. Upmann | shopify-api |
| PROD-1525 | High | montecristo-churchills-anejados | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Montecristo Churchill Anejados: Cuban cigar, full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1526 | High | montecristo-churchills-anejados | vendor | Cigarseurope.eu | Montecristo | shopify-api |
| PROD-1530 | High | partagas-culebras-lcdh | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Partagás Culebras (lcdh), Box of 9 \| Cigars Europe | shopify-api |
| PROD-1531 | High | partagas-culebras-lcdh | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Partagás Culebras (lcdh): Cuban cigar, medium to full strength. Box of 9, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1532 | High | partagas-culebras-lcdh | vendor | Cigarseurope.eu | Partagás | shopify-api |
| PROD-1539 | High | cohiba-siglo-vl-tubos-box-of-15-luxury-box-of-15 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cohiba Siglo Vl (Tubos) Box of 15 Luxury: Cuban cigar, medium strength. Box of 15, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1540 | High | cohiba-siglo-vl-tubos-box-of-15-luxury-box-of-15 | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-1546 | High | cohiba-novedosos-lcdh | vendor | Cigarseurope.eu-III | Cohiba | shopify-api |
| PROD-1551 | High | h-upmann-magnum-50-2009-box-slb-box-of-25 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | H. Upmann Magnum 50: Cuban cigar, light to medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe (SLB). 18+ only. [DUPLICATE PRODUCT – NEEDS OWNER: confirm pack, then differentiate] | owner |
| PROD-1552 | High | h-upmann-magnum-50-2009-box-slb-box-of-25 | vendor | Cigarseurope.eu | H. Upmann | shopify-api |
| PROD-1556 | High | partagas-serie-p-no-2-2012-box-box-of-25-semi-boite-nature-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Partagás Serie P No. 2, Box of 25 \| Cigars Europe | shopify-api |
| PROD-1557 | High | partagas-serie-p-no-2-2012-box-box-of-25-semi-boite-nature-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Partagás Serie P No. 2: Cuban cigar, full strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1558 | High | partagas-serie-p-no-2-2012-box-box-of-25-semi-boite-nature-box | vendor | Cigarseurope.eu-Habanos S.A | Partagás | shopify-api |
| PROD-1562 | High | rafael-gonzalez-perlas-box-of-25-pack-of-5s-1 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Rafael González Perlas, Box of 25 (Pack of 5's) [DUPLICATE PRODUCT – NEEDS OWNER: confirm pack, then differentiate] | owner |
| PROD-1563 | High | rafael-gonzalez-perlas-box-of-25-pack-of-5s-1 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Rafael González Perlas: Cuban cigar, light to medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe (Pack of 5's). 18+ only. [DUPLICATE PRODUCT – NEEDS OWNER: confirm pack, then differentiate] | owner |
| PROD-1564 | High | rafael-gonzalez-perlas-box-of-25-pack-of-5s-1 | vendor | Cigarseurope.eu | Rafael González | shopify-api |
| PROD-1568 | High | cohiba-siglo-vi-tubos-pack-of-3 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cohiba Siglo VI (Tubos), Box of 3 \| Cigars Europe | shopify-api |
| PROD-1569 | High | cohiba-siglo-vi-tubos-pack-of-3 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cohiba Siglo VI (Tubos): Cuban cigar, medium strength. Box of 3, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1570 | High | cohiba-siglo-vi-tubos-pack-of-3 | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-1577 | High | cohiba-robusto-supremos-edition-limitada-2014 | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-1581 | High | partagas-legado-edicion-limitada-2020-box-of-25 | vendor | Cigarseurope.eu | Partagás | shopify-api |
| PROD-1586 | High | por-larranaga-gran-robusto-edicion-regional-paises-bajos-2017-numbered-dress-box-of-10-10-000-produced | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Por Larrañaga Gran Robusto Edición Regional Paises Bajos 201 | shopify-api |
| PROD-1587 | High | por-larranaga-gran-robusto-edicion-regional-paises-bajos-2017-numbered-dress-box-of-10-10-000-produced | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Por Larrañaga Gran Robusto Edición Regional Paises Bajos 2017: Cuban cigar from Habanos S.A. Box of 10 with Habanos seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1588 | High | por-larranaga-gran-robusto-edicion-regional-paises-bajos-2017-numbered-dress-box-of-10-10-000-produced | vendor | Cigarseurope.eu | Por Larrañaga | shopify-api |
| PROD-1595 | High | omeo-y-julieta-churchills-box-25 | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1600 | High | copy-of-hoyo-de-monterrey-coronations-tubos-box-dated-2016-a-t-box-15-5x3-packs | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Hoyo de Monterrey Coronations Tubos, Box of 15 | shopify-api |
| PROD-1601 | High | copy-of-hoyo-de-monterrey-coronations-tubos-box-dated-2016-a-t-box-15-5x3-packs | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Hoyo de Monterrey Coronations Tubos (Box Dated 2013): Cuban cigar, medium strength. Box of 15 with Habanos seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1602 | High | copy-of-hoyo-de-monterrey-coronations-tubos-box-dated-2016-a-t-box-15-5x3-packs | vendor | Cigarseurope.eu | Hoyo de Monterrey | shopify-api |
| PROD-1607 | High | cohiba-siglo-de-oro-year-of-the-rabbit | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cohiba Siglo DE Oro – Year OF The Rabbit, Single Cigar | shopify-api |
| PROD-1608 | High | cohiba-siglo-de-oro-year-of-the-rabbit | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cohiba Siglo DE Oro – Year OF The Rabbit: Cuban cigar from Habanos S.A. Single Cigar, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1609 | High | cohiba-siglo-de-oro-year-of-the-rabbit | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-1613 | High | cohiba-bhk-56-bundle-of-10-sticks-without-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cohiba BHK 56, Bundle of 10 \| Cigars Europe | shopify-api |
| PROD-1614 | High | cohiba-bhk-56-bundle-of-10-sticks-without-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cohiba BHK 56: Cuban cigar, full strength. Bundle of 10, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1615 | High | cohiba-bhk-56-bundle-of-10-sticks-without-box | vendor | Cigarseurope.eu-III | Cohiba | shopify-api |
| PROD-1619 | High | el-rey-del-mundo-lepoque-edicion-regional-francia | seo.title | (empty – renders product title + " – Cigarseurope.eu") | El Rey del Mundo L'Epoque Edición Regional Francia 50th Anni | shopify-api |
| PROD-1620 | High | el-rey-del-mundo-lepoque-edicion-regional-francia | seo.description | (empty – Google gets "Brief Introduction: …" from body) | El Rey del Mundo L'Epoque Edición Regional Francia 50th Anniversary: Cuban cigar from Habanos S.A. Box of 10, from Cigars Europe. | shopify-api |
| PROD-1621 | High | el-rey-del-mundo-lepoque-edicion-regional-francia | vendor | Cigarseurope.eu | El Rey del Mundo | shopify-api |
| PROD-1627 | High | diplomaticos-pcc-30th-anniversary-edicion-regional-asia-pacifico-2022 | vendor | Cigarseurope.eu | Diplomáticos | shopify-api |
| PROD-1633 | High | cuaba-apac-re-asia-pacifico-2020-box-10 | vendor | Cigarseurope.eu | Cuaba | shopify-api |
| PROD-1639 | High | diplomaticos-reserva-exclusiva-re-caribe-box-25 | vendor | Cigarseurope.eu | Diplomáticos | shopify-api |
| PROD-1644 | High | romeo-y-julieta-linea-de-oro-diana-luxury-box-of-20 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Línea de Oro Diana, Box of 20 | shopify-api |
| PROD-1645 | High | romeo-y-julieta-linea-de-oro-diana-luxury-box-of-20 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Línea de Oro Diana: Cuban cigar, medium to full strength. Box of 20, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1646 | High | romeo-y-julieta-linea-de-oro-diana-luxury-box-of-20 | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1653 | High | el-rey-del-mundo-lepoque-francia-50th-anniversary-er-2020-box-10 | vendor | Cigarseurope.eu | El Rey del Mundo | shopify-api |
| PROD-1660 | High | bolivar-gold-medal-lcdh-2007-box-of-10-extremely-rare-stock | vendor | Cigarseurope.eu | Bolívar | shopify-api |
| PROD-1667 | High | romeo-y-julieta-cupidos-lcdh-exclusive-la-casa-del-habano-release | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1673 | High | cohiba-siglo-de-oro-limited-edition-box-of-10 | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-1679 | High | h-upmann-super-magnum-coleccion-habanos-edicion-2020-book | vendor | Cigarseurope.eu | H. Upmann | shopify-api |
| PROD-1687 | High | cuaba-piramides-edicion-limitada-2008-box-of-10 | vendor | Cigarseurope.eu | Cuaba | shopify-api |
| PROD-1693 | High | diplomaticos-coleccion-privada-ii-re-espana-2020-box-of-10 | vendor | Cigarseurope.eu | Diplomáticos | shopify-api |
| PROD-1700 | High | diplomaticos-protocolo-edicion-regional-rusia-box-of-10-numbered-dress-box | vendor | Cigarseurope.eu | Diplomáticos | shopify-api |
| PROD-1707 | High | partagas-series-no-1-edicion-limitada-2017-box-of-25-sbn-semi-boite-nature | vendor | Cigarseurope.eu | Partagás | shopify-api |
| PROD-1713 | High | partagas-maduro-no-1-box-of-25-sbn-semi-boite-nature | vendor | Cigarseurope.eu | Partagás | shopify-api |
| PROD-1717 | High | el-rey-del-mundo-royal-series-lcdh-box-of-20-luxury-boite-nature | seo.title | (empty – renders product title + " – Cigarseurope.eu") | El Rey del Mundo Royal Series LCDH, Box of 20 | shopify-api |
| PROD-1718 | High | el-rey-del-mundo-royal-series-lcdh-box-of-20-luxury-boite-nature | seo.description | (empty – Google gets "Brief Introduction: …" from body) | El Rey del Mundo Royal Series LCDH: Cuban cigar, light to medium strength. Box of 20, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1719 | High | el-rey-del-mundo-royal-series-lcdh-box-of-20-luxury-boite-nature | vendor | Cigarseurope.eu | El Rey del Mundo | shopify-api |
| PROD-1725 | High | h-upmann-connossieur-no-2-cuban-cigar-box-25 | vendor | Cigarseurope.eu | H. Upmann | shopify-api |
| PROD-1730 | High | combinaciones-seleccion-petit-robustos-box-of-10-boite-nature | vendor | Cigarseurope.eu | Habanos | shopify-api |
| PROD-1734 | High | h-upmann-magnum-54-box-of-25-slb-slide-lid-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | H. Upmann Magnum 54, Box of 25 \| Cigars Europe | shopify-api |
| PROD-1735 | High | h-upmann-magnum-54-box-of-25-slb-slide-lid-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | H. Upmann Magnum 54: Cuban cigar, light to medium strength. Box of 25, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1736 | High | h-upmann-magnum-54-box-of-25-slb-slide-lid-box | vendor | Cigarseurope.eu | H. Upmann | shopify-api |
| PROD-1741 | High | hoyo-de-monterrey-double-coronas-gran-reserva-2013-box-15 | vendor | Cigarseurope.eu | Hoyo de Monterrey | shopify-api |
| PROD-1747 | High | hoyo-de-monterrey-short-hoyo-piramides-edicion-limitada-2011-box-of-10-boite-nature-box | vendor | Cigarseurope.eu | Hoyo de Monterrey | shopify-api |
| PROD-1751 | High | partagas-linea-maestra-maestro-box-of-20-lacquered-boite-nature-box | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Partagás Línea Maestra Maestro, Box of 20 \| Cigars Europe | shopify-api |
| PROD-1752 | High | partagas-linea-maestra-maestro-box-of-20-lacquered-boite-nature-box | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Partagás Línea Maestra Maestro: Cuban cigar, full strength. Box of 20, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1753 | High | partagas-linea-maestra-maestro-box-of-20-lacquered-boite-nature-box | vendor | Cigarseurope.eu | Partagás | shopify-api |
| PROD-1760 | High | hoyo-de-monterrey-hermosos-no-4-anejados-box-25-dress-box | vendor | Cigarseurope.eu | Hoyo de Monterrey | shopify-api |
| PROD-1766 | High | juan-lopez-adon-re-libano-2021-box-20 | vendor | Cigarseurope.eu | Juan López | shopify-api |
| PROD-1771 | High | la-flor-de-cano-grandiosos-re-asia-pacifico-2013-box-10 | vendor | Cigarseurope.eu | La Flor de Cano | shopify-api |
| PROD-1777 | High | cohiba-ambar-box-of-10-slb | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-1781 | High | cohiba-55th-anniversary-le2021-box-of-10-slb | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-1786 | High | juan-lopez-cincuenta-y-cuatro-er-espana-2021-box-of-10 | vendor | Cigarseurope.eu | Juan López | shopify-api |
| PROD-1791 | High | punch-triunfos-linea-retro-box-50 | vendor | Cigarseurope.eu | Punch | shopify-api |
| PROD-1798 | High | romeo-y-julieta-churchills-tubos-box-of-10 | vendor | Cigarseurope.eu-Habanos S.A-II | Romeo y Julieta | shopify-api |
| PROD-1802 | High | cohiba-panetelas-pack-of-5 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cohiba Panetelas, Box of 5 \| Cigars Europe | shopify-api |
| PROD-1803 | High | cohiba-panetelas-pack-of-5 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cohiba Panetelas: Cuban cigar from Habanos S.A. Box of 5, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1804 | High | cohiba-panetelas-pack-of-5 | vendor | Cigarseurope.eu | Cohiba | shopify-api |
| PROD-1811 | High | diplomaticos-coleccion-privada-ii-re-espana-2020-box-of-11 | vendor | Cigarseurope.eu | Diplomáticos | shopify-api |
| PROD-1816 | High | romeo-y-julieta-petit-royales-tubos-box-15-x-2-pack-of-3 | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Romeo y Julieta Petit Royales (Tubos), Box of 30 | shopify-api |
| PROD-1817 | High | romeo-y-julieta-petit-royales-tubos-box-15-x-2-pack-of-3 | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Romeo y Julieta Petit Royales (Tubos): Cuban cigar, medium strength. Box of 30, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1818 | High | romeo-y-julieta-petit-royales-tubos-box-15-x-2-pack-of-3 | vendor | Cigarseurope.eu | Romeo y Julieta | shopify-api |
| PROD-1823 | High | raching-mon800a-humidor-cabinet | vendor | Raching Technology Co Ltd | Raching | shopify-api |
| PROD-1826 | High | raching-mon1800a-climate-control-cigar-humidor | vendor | Cigarseurope.eu | Raching | shopify-api |
| PROD-1830 | High | raching-mon2800a-climate-control-cigar-humidor | vendor | Cigarseurope.eu | Raching | shopify-api |
| PROD-1834 | High | raching-mon3800b-climate-control-cigar-humidor | vendor | Raching Technology Co Ltd | Raching | shopify-api |
| PROD-1837 | High | raching-mon5800a-climate-control-cigar-humidor | vendor | Raching Technology Co Ltd | Raching | shopify-api |
| PROD-1842 | High | raching-mon3800a-climate-control-cigar-humidor | vendor | Cigarseurope.eu | Raching | shopify-api |
| PROD-1850 | High | cohiba-esplendidos-pack-of-3s | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cohiba Esplendidos, Box of 3 \| Cigars Europe | shopify-api |
| PROD-1851 | High | cohiba-esplendidos-pack-of-3s | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cohiba Esplendidos: Cuban cigar, full strength. Box of 3, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1852 | High | cohiba-esplendidos-pack-of-3s | vendor | Cigarseurope.eu-III | Cohiba | shopify-api |
| PROD-1855 | High | havana-street-arsenal-cutter | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Havana Street Arsenal Cutter \| Cigars Europe | shopify-api |
| PROD-1856 | High | havana-street-arsenal-cutter | seo.description | (empty) | NEEDS OWNER: write 120–155 chars (accessory/humidor specs) | owner |
| PROD-1862 | High | partagas-serie-club-box-10x10-cuban-cigarillos | vendor | Cigarseurope.eu | Partagás | shopify-api |
| PROD-1865 | High | cohiba-esplendidos-pack-15-of-3s | seo.title | (empty – renders product title + " – Cigarseurope.eu") | Cohiba Esplendidos, Box of 15 \| Cigars Europe | shopify-api |
| PROD-1866 | High | cohiba-esplendidos-pack-15-of-3s | seo.description | (empty – Google gets "Brief Introduction: …" from body) | Cohiba Esplendidos: Cuban cigar, full strength. Box of 15, genuine Habanos with warranty seal, from Cigars Europe. 18+ only. | shopify-api |
| PROD-1867 | High | cohiba-esplendidos-pack-15-of-3s | vendor | Cigarseurope.eu-III | Cohiba | shopify-api |
| PROD-1871 | High | montecristo-brillantes-year-of-the-dragon-2024-box-of-18 | vendor | Cigarseurope.eu | Montecristo | shopify-api |

Shared reason for SEO rows: missing, longer than 60/155 characters, or starting with "Buy…". Titles follow `{Brand} {Line}, Box of N | Cigars Europe` (60 chars max; the suffix is dropped where it would not fit). Metas take size, ring gauge and strength **only** where the existing description states them.

**Grouped Medium issues (exact values in the JSON):**
- **Image alt (687 rows, `fileUpdate`):** 304/315 products have at least one image with empty alt. Two alts are spammy ("But COHIBA Siglo VI | bundle or stick cuban cigar online" and "…Japan rare cubans"); both are replaced.
- **productType (270 rows):** 74 are empty and 196 are lower-case `cuban cigars`. Proposed: `Cuban Cigars` / `Cigar Humidors`. Check automated collection rules that use type before applying.
- **copy-of handles (12):** for example `copy-of-cohiba-panetelas-box-of-25` → `cohiba-panetelas-box-of-25`. Use productUpdate with `redirectNewHandle: true` and check the new handle is not already taken. Protected handles `products-cohiba-esplendidos-cuban-cigar-box-25`, `products-cohiba-siglo-vi-box-of-25-slb` and `cohiba-siglo-vi` are **not** touched.
- **Descriptions (265):** remove the `<strong>Brief Introduction:</strong>` label and open with a direct-answer sentence: `{Brand} {Line} is a Cuban cigar, {L} mm x {RG} ring gauge, {strength} in strength, sold here in a box of N.` Use only specs already in the text. 163 descriptions are under 150 words, so they need owner-supplied content. Rewriting these was deferred because of the budget cap.

## 3. Theme code (PROD-T01 Critical, PROD-T02 High). Apply: theme-code, on a duplicate theme first
Live theme `Debut` (gid://shopify/OnlineStoreTheme/77661274205):
- `sections/product-template.liquid`: **delete** the first two `<script type="application/ld+json">` Product blocks (hard-coded `"brand": {"@type":"Brand","name":"Raching"}`, and the one with `"category": "Cigar Humidor"` plus the fixed `additionalProperty`) and the 4th block (duplicate "Product JSON-LD (Debut)"). Keep the 3rd block but change its brand line to:
```liquid
"brand": { "@type": "Brand", "name": {{ product.vendor | json }} },
```
- `templates/product.liquid`: **delete** the trailing `<script type="application/ld+json">` block (`"@type": "Thing"` brand, per-variant offers with `cart.currency`).
- If humidor properties are wanted, wrap them in `{% if product.vendor == 'Raching' %}…{% endif %}` and use per-product metafields, not fixed values.
- **PROD-T02 (High):** after the vendor fix, `brand` becomes the real maker. Until then it outputs supplier codes.

## 4. NEEDS OWNER
1. Is `vendor` used for supplier, dropship or iHavanas routing, apps or reports? If yes, keep it and instead output brand from a `custom.brand` metafield in the JSON-LD (set the 304 values there).
2. Accessory brand for the Cuban Flag cutter, European Knight lighter and Havana Street Arsenal cutter: is it the house brand "Cigars Europe" or another maker? This also covers meta descriptions for the 3 accessories and the 6 Raching humidors (specs must come from the owner).
3. Pack/handle mismatches: `diplomaticos-coleccion-privada-ii-re-espana-2020-box-of-11` (title says Box of 10), `copy-of-cohiba-maduro-5-secretos-box-of-10` (title says Box of 25), `jose-l-piedra-petit-cazadores-5x5-packs-packs-of-5s` (title says 12x4), `jose-l-piedra-petit-caballeros-box-12-x-4` (title says 15x2), `montecristo-montecristo-a-box-of-25-varnished-cabinet` (title says Box of 5).
4. Likely duplicate products: Rafael González Perlas (`…pack-of-5s` and `…pack-of-5s-1`), R&J Churchills Tubos (normal and `copy-of-`), H. Upmann Magnum 50 SLB (2 handles), JLP Brevas 5x5 vs 5x5 x2. Owner to confirm which is canonical; rows are marked `[DUPLICATE PRODUCT]`.
5. Titles with status text: "(CONTACT US TO ORDER)", "(Coming Soon)", "NOT FOR SALE", "2,500Cigars", double spaces (7 Low rows). El Rey del Mundo L'Epoque has no image.
6. Product descriptions under 150 words (163): specs and tasting notes are needed from the owner. No invented facts.

## 5. Handed to other agents
- **ceu-seo-technical:** the theme appends "– Cigarseurope.eu" to every `<title>`, so titles become "… | Cigars Europe – Cigarseurope.eu". Skip the suffix when `page_title` already contains "Cigars Europe". Also: no 18+ notice on product pages; 5 JSON-LD blocks (above).
- **ceu-seo-info-pages / technical:** the footer "About Us" link points to `https://cigarseurope-eu.myshopify.com/pages/about-us-your-cigar-store` on every page.
- **ceu-seo-home:** the homepage H1 is empty; WebSite JSON-LD is duplicated (2 blocks).
- **ceu-seo-collections:** product recommendation blocks link to `copy-of-` handles; these will update after the handle fix.
