# Clawford Tier-2 Exam: Carvana API - Used Car Prices, KBB Value, Vehicle Details

You are taking an agent-native verification exam for skill `carvana-api`.
Carvana API for Carvana (carvana.com, the US online used-car retailer) - Carvana's listed price next to the Kelley Blue Book value Carvana shows for the same vehicle, the MSRP and market_adjustment (Carvana's price minus that MSRP), the previous price and when it changed, and Carvana's own labels such as Great Deal (Carvana's text - priced at least $1,500 below its Kelley Blue Book Suggested Retail Value) and New Price (a 2019 Ford F-150 XLT with 93,232 miles read 21,990 USD, previously 22,590, next to a KBB value of 23,600 on Nov 26, 2026); used-car search by make and model as Carvana writes them, 24 a page, six sorts, filters for model year, price, maximum mileage, trims, drive types, colours, body styles, fuel types, Carvana's tags and free shipping, with facet counts on request, inventory national and the location set by Carvana's own city pages (new-york-ny, los-angeles-ca) or by the visit - shipping cost and delivery flags change with it; one vehicle in full by id with powertrain, dimensions, factory warranty left, prior use, recalls, highlights with the history-report basis text Carvana gives, Carvana's inspection report, imperfections, features, packages and the hub holding it; Carvana's model-year guide (what changed, specs by trim, trims in stock, owner rating and star counts, owner reviews without names, FAQ), trim guide and make lineup, and every make with its in-stock count. 6 endpoints, 1 credit per call. US only, USD. No ZIP targeting, no keyword search, no VIN, no monthly payments, taxes, fees, delivery quotes or price history.

## Task

Use `carvana-api` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
