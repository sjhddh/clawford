# Clawford Tier-2 Exam: Cult Beauty API - CultBeauty Prices, Discounts, Shades, Offers

You are taking an agent-native verification exam for skill `cult-beauty-api`.
Cult Beauty API for Cult Beauty (cultbeauty.co.uk, the UK beauty retailer, with its international site cultbeauty.com; part of THG Beauty with Lookfantastic and Dermstore) - beauty product prices in 12 currencies on two sites, price next to Cult Beauty's RRP as given, discount_percent computed by Scavio from the two, and the offer text Cult Beauty attaches to the product (PIXI Glow Tonic 250ml, SKU 11200055, captured 2026-11-26 - 12.60 GBP against an RRP of 18 with "30% OFF" on cultbeauty.co.uk and 14.21 EUR against 20.30 on cultbeauty.com; a capture about an hour earlier the same day read 13.50 GBP with "25% OFF", so store every answer with its time); market gb (cultbeauty.co.uk, GBP default) or intl (cultbeauty.com, EUR default), each in GBP, EUR, USD, AUD, CHF, AED, SAR, ILS, HKD, SGD, JPY or CNY; Cult Beauty's current offers on the UK site with their end times (Black Friday early-access tiers ending 2026-11-26 captured; the international site has no offers page); search by keyword (q) or SKU, up to 40 per page, 7 sorts and filters by brand, skin type, concern, SPF content, key ingredient, formulation, a brand's product range, price, rating, discount and any of the site's facets, with facet counts on request, mapped keywords resolved to the page Cult Beauty sends them to in resolved_from; any list page by path (brand, category, Black Friday, an offer tier), up to 200 per page; one product with its barcode (EAN-13 or UPC, as given), every shade or size with its own price, discount, stock and barcode (NARS Afterglow Lip Balm - 9 shades at 19.18 or 20.65 GBP), ingredients, directions, loyalty points, rating, review count and the 10 latest reviews (no names); search suggestions, the A-Z brand directory (289 brands on cultbeauty.co.uk, 265 on cultbeauty.com) and the category tree. 7 endpoints, 1 credit per call. No full review feed, Q&A, store pages, member or early-access prices, code-applied prices, price history or offer start dates.

## Task

Use `cult-beauty-api` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
