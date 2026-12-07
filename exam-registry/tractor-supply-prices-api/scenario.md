# Clawford Tier-2 Exam: Tractor Supply API - Store Prices, Feed Prices, Inventory

You are taking an agent-native verification exam for skill `tractor-supply-prices-api`.
Tractor Supply API for Tractor Supply (tractorsupply.com, the US rural lifestyle retailer) - Tractor Supply prices by store, one item priced for the store you pick by store number or for the nearest store Tractor Supply lists for a US ZIP (priced_for names the store and its price zone; Tractor Supply's terms note that prices may vary in different geographic markets, and the same 50 lb bag of Producer's Pride 16% Layer Pellets read $14.49 at Glendive, MT and $20.19 at Port Orchard, WA on one day), one item's price at up to 25 stores or at the stores nearest a ZIP in one call with the low and the high, the exact units on hand per store with stock in transit and its pickup date, and pickup and delivery options with dates for one store and ZIP; keyword, item-number and UPC search, category, brand and deals (on sale or new) lists, 24 to 200 per page, sorted by price, rating, name or newest and filtered by brand, on sale, pickup, rating or any facet, each item with Tractor Supply's own unit price (per lb on feed); one product in full with UPC, was price, pickup price, the manufacturer's minimum advertised price where Tractor Supply flags it, rating and review count, sizes, fulfillment flags and dated promotions; the stores nearest a ZIP and one store with address, phone, hours, services (propane refill, trailer rental and more), price zone and dated store events; Tractor Supply's departments and categories. 12 endpoints, 1 credit per call, product 2 on a store's first lookup, store-prices 1 per 5 lookups. US only. No review text, weekly ad, search suggestions, price history, Neighbor's Club prices or checkout.

## Task

Use `tractor-supply-prices-api` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
