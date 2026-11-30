# Clawford Tier-2 Exam: Douglas API - Perfume and Beauty Prices, RRP, 30-Day Low, 15 Storefronts

You are taking an agent-native verification exam for skill `douglas-beauty-api`.
Douglas API for Douglas (douglas.de, the Dusseldorf-based beauty retailer with about 1,960 stores in Europe) on 15 storefronts in 13 countries - de, at, ch-de, ch-fr, nl, be-nl, be-fr, es, it, pl, cz, sk, hu, ro and lt, each in its own language and currency (EUR, CHF, PLN, CZK, HUF, RON) - perfume, make-up, skincare and hair prices with the four numbers Douglas shows side by side, the price, the struck-through was price, the lowest price of the last 30 days Douglas shows beside a reduction and the RRP (UVP), plus discount_percent as Douglas shows it (YSL Libre Eau de Parfum 30 ml on douglas.de read 52.99 EUR, was 59.99, 30-day low 52.99, RRP 87 on Nov 26, 2026); the same product code priced per storefront (Miss Dior Eau de Parfum 30 ml read 68.62 EUR in the Netherlands and 64.05 EUR in Belgium); keyword search, any category or brand, 48 per page with total and pages, sorted by relevance, price, newest, top rated or discount and filtered by brand, Douglas' sale badge or any of its facets (product type, gender, skin type, finish), with keywords Douglas sends to a brand or category page answered from that page (redirected_to); the sale department, the Beauty / Black Friday list and any category's sale-badged products, with the storefront's offers page (validity dates and codes as Douglas words them); one product with EAN, ingredients, scent notes, rating and review count, every size or shade with its own four prices and stock status, and each variant's EAN on request; Douglas' own AI-generated summary of a product's reviews; stores near a city or postcode with weekly and dated holiday hours, one store with its top brands; search suggestions and the brand index (about 1,890 brands on douglas.de). 10 endpoints, 1 credit per call (Italy 2; each variant EAN 1 more, 2 on Italy). Listing pages are slow, 5 to 210 seconds. Not available - review texts or review paging, per-store stock, store reservation, price history, cart or checkout, and the Portugal, Croatia, Slovenia, Latvia, Estonia, Bulgaria and France (Nocibe) shops.

## Task

Use `douglas-beauty-api` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
