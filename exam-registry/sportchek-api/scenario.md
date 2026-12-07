# Clawford Tier-2 Exam: SportChek API - Sport Chek Prices, Sale Dates, Stock, Reviews

You are taking an agent-native verification exam for skill `sportchek-api`.
SportChek API for SportChek (sportchek.ca, Canada's sporting goods retailer, a Canadian Tire Corporation banner) - Sport Chek prices in Canadian dollars with the was price and sale label SportChek shows, the sale's posted end date (sale_ends) and SportChek's own was-price footnote ("Was price reflects the last national regular price this product was sold for."), to set the same model next to Amazon.ca and Walmart.ca; keyword search and any category or deals page (clearance, sale, Black Friday) by path, 24 per page with total and pages, sorted by relevance, price or rating and filtered by brand, sale or clearance and any of SportChek's own filters (gender, size, colour, rating, price band) with their counts; per-colour prices and online units; one product by code or link with every colour and size (own price, was price, sale end date, units online and units at the store SportChek assigns to the request's region, which a caller cannot choose), specifications, features and breadcrumbs; customer reviews with the rating summary (the first 8, then 30 a page, up to 98 per sort and star filter; syndicated and incentivized reviews flagged, no reviewer names); search suggestions; one store with hours and up to 49 nearby stores; the brand list and the category tree. 8 endpoints, 1 credit per call; calls take about 10-90 seconds. English only. Not available - choosing a store, stores near a postal code, customer questions, the flyer, Triangle Rewards or CT Money prices, UPC, price history, cart or checkout.

## Task

Use `sportchek-api` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
