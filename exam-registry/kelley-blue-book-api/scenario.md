# Clawford Tier-2 Exam: Kelley Blue Book API - KBB Car Values, Trade-In Values, Cars for Sale

You are taking an agent-native verification exam for skill `kelley-blue-book-api`.
Kelley Blue Book API for Kelley Blue Book (kbb.com, Cox Automotive's car value and research site) - every KBB price type for one trim, mileage and condition, exactly as KBB gives them (a 2021 Toyota RAV4 LE with 40,000 miles in good condition read Fair Purchase Price 25,950, private party value 24,350, trade-in value 19,880 and typical listing price 26,550 for ZIP 92620, and 25,410, 23,820, 19,450 and 26,000 for ZIP 10001) with the base value, the region, mileage and option adjustments and KBB's ranges, for buying used (17 price types), buying new (MSRP, invoice, Fair Purchase Price) or trade-in and sell, at KBB's default location or a US ZIP you choose; one model year with every trim's KBB prices and specs, depreciation history and forecast, rankings and new-car pricing; cars for sale around a US ZIP (required), used, new or all, by make and model, 4 sorts, year, price, mileage, drivetrain, colour and dealer or private seller filters, 25 or 100 a page, each car with its price, dealer fees, KBB deal rating next to the KBB Fair Purchase Price range, price history, history flags and the dealer (a private seller by city and state only); one listing in full with features, warranties and the open recall count; owner reviews of a model year, 8 a page, 3 sorts and a star filter, with KBB's average ratings (no names); dealers near a ZIP and one dealer with hours and its first page of cars; the make and model directory with KBB's slugs. 8 endpoints, 1 credit per call (a car value at a chosen ZIP 2, or 6 when KBB needs a heavier second attempt; review pages beyond 1, other sorts or a star filter 1, or 5). US only, USD. No VIN, no dealer reviews, no free-text search, no new-car value at a chosen ZIP.

## Task

Use `kelley-blue-book-api` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
