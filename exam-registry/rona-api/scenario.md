# Clawford Tier-2 Exam: RONA API - Store Prices, Lumber, Stock, Deals

You are taking an agent-native verification exam for skill `rona-api`.
RONA API for RONA (rona.ca, the Canadian home improvement retailer - RONA+ and RONA stores, about 425 corporate and affiliated dealer stores per RONA inc.) - RONA store prices in Canadian dollars to set next to Home Depot Canada for the same item (the same grade and length, or the same model) in the same city, at named stores on one date, with units; up to 60 article numbers priced at one RONA store in one call with price, regular price, rebate, on-sale flag, exact store units (null means RONA shows no count, not zero), distribution-centre and parcel units, aisle, UPC and model (lumber and panels can be priced differently by store - a 2-in x 4-in x 8-ft SPF Select board read 4.35 CAD at a Quebec store, 4.22 in Ontario and 4.19 in Alberta on Nov 26, 2026); keyword search, any category and RONA's weekly deals or clearance, 24, 48 or 96 a page with total and pages, six sorts on search and category, RONA's filters (brand, price band, rating, on sale, clearance, Buy in Bulk, in-store or online-only products) with counts, priced at the store_id you send or at the store RONA's site picks for the visit; one product with specifications, UPC, the sale end as RONA shows it ("until Dec 10th, 2026") plus an ISO date when unambiguous, the store's units and aisle, rating and review count; the 403 stores on RONA's store locator filtered by province, city and banner (RONA+ or RONA) or nearest a latitude and longitude; one store with hours, special hours and departments; the units at the RONA stores near a store or point for one article; the department tree. English or French. 9 endpoints, 1-3 credits per call (prices, categories, stores and store 1; search and deals 2, 3 with store_id, search 2 more when RONA redirects the term; category 2-3, or 1 by family_id at a store; product and stock 3). Not available - review text, search suggestions, postal-code store lookup, the flyer, price history, cart or checkout.

## Task

Use `rona-api` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
