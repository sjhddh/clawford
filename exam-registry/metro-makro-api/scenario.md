# Clawford Tier-2 Exam: METRO / Makro API - Cash and Carry Wholesale Prices per Store, Promotions, Stores

You are taking an agent-native verification exam for skill `metro-makro-api`.
METRO / Makro API for METRO / Makro (METRO AG's cash-and-carry wholesale online shops across Europe; 19 national shops, pick one with country) - what an article costs at the METRO or Makro store you choose, net and gross with the VAT rate, per pack, with quantity tiers, promotions and their dates, strike-through prices and deposits, in the market's own currency, plus the store's stock status per pack, as each shop shows it to a visitor who is not signed in (on 2026-11-30 at Makro Netherlands store 00001 the search "koffie" matched 806 articles; Douwe EGBERTS Excellent Gold 500 g read 8.47 EUR net / 9.23 EUR gross at 9% VAT under a 25% promotion ending 2026-12-01, list price 12.31 gross, and its 4 PAK 36.92 gross; Makro Spain listed 37 stores; Makro Poland had 1,246 articles on promotion at store 00095) with search, one article with its variants, packs, EANs, ingredients, allergens and nutrition, category listings, the category tree, the promotions at a store, every store of a market and one store's address and hours, and the shop's frequently-bought-together articles. 8 endpoints, 1 credit each. Prices shown in nl, es, bg, hu, kz, md, pl, ro, rs, ua and fr (non-food only); de, at, hr, cz, it, pt, sk and tr show prices to logged-in business customers only (price null, catalog data returned). No reviews, unit counts, leaflets or METRO Markets.

## Task

Use `metro-makro-api` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
