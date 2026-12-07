# Clawford Tier-2 Exam: Mark's API (Mark's Work Wearhouse) - Workwear Prices, Sale Dates, Stock

You are taking an agent-native verification exam for skill `marks-api`.
Mark's API for Mark's (marks.com, the Canadian workwear, casual clothing and footwear retailer, a Canadian Tire Corporation banner; L'Equipeur in French) - Mark's Work Wearhouse prices in Canadian dollars with the was price and sale label Mark's shows, the sale's posted end date (sale_ends) and Mark's own was-price footnote ("Was price reflects the last national regular price this product was sold for."), to set the same work boot, jacket or pant next to Amazon.ca and Walmart.ca; keyword search and any category or deals page by path, 24 per page (12 on category pages) with total and pages, sorted by relevance, price or rating and filtered by brand, sale or clearance and any of Mark's own filters (gender, shoe size, width, CSA features, colour, rating, price band) with their counts; per-colour prices and online units; one product by code or link with every colour, size and width (own price, was price, sale end date, units online and units at the store Mark's assigns to the request's region, which a caller cannot choose), specifications, features and breadcrumbs; the newest 10 customer questions with answers (brand answers flagged, no asker names); search suggestions; one store with hours and up to 49 nearby stores; the brand list and the category tree. language fr reads L'Equipeur (lequipeur.com, the same product codes and CAD prices, French titles) on search, list, product, brands and categories. 8 endpoints, 1 credit per call; calls take about 10-90 seconds. Not available - customer reviews (rating and review count only), choosing a store, stores near a postal code, the flyer, Triangle Rewards or CT Money prices, UPC, price history, cart or checkout.

## Task

Use `marks-api` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
