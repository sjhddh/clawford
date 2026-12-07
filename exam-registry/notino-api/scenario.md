# Clawford Tier-2 Exam: Notino API - Perfume Prices, 30-Day Low, 27 Storefronts

You are taking an agent-native verification exam for skill `notino-api`.
Notino API for Notino (notino.com, the Brno-based online perfume and cosmetics store with 27 country shops across Europe) - perfume and cosmetics prices per storefront in each storefront's own currency and language, with Notino's lowest price of the last 30 days next to every size or shade (DIOR Sauvage Eau de Parfum 200 ml, EAN 3348901428545, read 180 EUR on notino.de with a 30-day low of 170, 226 EUR on notino.nl, 179 EUR on notino.bg, 217.6 GBP on notino.co.uk, 5,100 CZK, 805 PLN and 92,500 HUF on Nov 26, 2026), the recommended retail price where a storefront shows one (Estée Lauder Advanced Night Repair 75 ml read 134 EUR against an RRP of 179 on notino.es), EAN, order code, stock level word and how many Notino stores hold a variant; keyword search (brand names and some category words go to that page, redirected_to says so), any category, any brand and promo lists such as Black Friday with the banner's terms, 24 per page with total and pages, Notino's six sorts and its facet filters, each item with its voucher code deal (code, discount and the discounted price Notino shows) and sponsored placements flagged; one product with every variant, fragrance notes, ingredients, gift campaigns, delivery dates and the same product on the other storefronts; customer reviews 8 a page with five sorts and a star filter, per-storefront counts and translations (no reviewer identity); search suggestions and the brand directory (about 1,800 brands); Notino's stores and pickup points with opening hours in the 8 markets that have them (cz sk pl at hu ro bg hr). 10 endpoints, 1 credit per call (2 on notino.co.uk); a paged, sorted or filtered category, brand or promo list 3 (4 on gb). No per-store stock, postcode store search, member or cart prices, price history, cart or checkout.

## Task

Use `notino-api` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
