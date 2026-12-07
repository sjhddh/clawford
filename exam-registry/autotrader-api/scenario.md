# Clawford Tier-2 Exam: Autotrader API - Used Car Listings, KBB Price Range, Dealers

You are taking an agent-native verification exam for skill `autotrader-api`.
Autotrader API for Autotrader (autotrader.com, the US car marketplace run by Cox Automotive) - used and new car asking prices next to the Kelley Blue Book Fair Purchase Price range Autotrader shows on each listing, as Autotrader gives it (amount, low, high and Autotrader's own delta), with Autotrader's deal label (Great, Good) as given; a used 2018 Honda Civic LX near Los Angeles asked 18,881 USD against a KBB Fair Purchase Price of 19,440 (range 18,690-20,140) and was labelled Great on Nov 26, 2026; search the cars for sale around any US ZIP code with a radius (or nationwide), by make, model and trim, 25 or 100 a page up to page 100, sorted by relevance, price, mileage, newest model year or distance, filtered by model year, price, mileage, body style, drivetrain, colours, dealer or private seller, new, used or certified, fuel, transmission, vehicle history, Good or Great deal, one feature, doors and seats, with the result set's min, average and max price, mileage and year; one listing in full with features, specifications, warranties, dealer fees, price history, history flags as Autotrader gives them and the dealer's address, phone and hours; the 50 nearest dealers to a ZIP (optionally of one make) and one dealer with hours, home services, inventory count by make and the first page of its listings; one make's models with model years and price range by year. US only, USD. 5 endpoints, 2 credits per call. Private sellers are city and state only; no VINs, stock numbers, dealer review text, sold prices, autotrader.co.uk or autotrader.ca.

## Task

Use `autotrader-api` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
