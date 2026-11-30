# Clawford Tier-2 Exam: CarMax API - Used Car Prices, Car Value Offers, Store Inventory

You are taking an agent-native verification exam for skill `carmax-api`.
CarMax API for CarMax (carmax.com, the US used-car retailer with no-haggle prices, 263 stores in 42 states as CarMax states it) - recent CarMax instant offers for one model-year next to CarMax's own listed prices for that model-year, as CarMax shows them (the 2019 Ford F-150 value page listed 10 recent offers from 11,000 to 20,000 USD between Oct 11 and Nov 25, 2026, while its headline read $16,400-$25,400, and a 2019 F-150 XL with 14,014 miles was listed at 27,998 near Dallas) with each offer's mileage, trim and date, the range per trim and the median offer by year; used-car search by make and model (F-150 and F150 both work), body type or keyword around a US ZIP (required) within 5 to 500 miles or nationwide, 8 sorts, up to 100 cars a page, CarMax's facet filters (drivetrain, colour, engine type, features, packages, cab and bed) with counts, year, price and mileage ranges and the max shipping fee, each car with its no-haggle price, original price and price-drop flag, mileage, specs, the CarMax store holding it, the distance and the shipping fee and dates to the ZIP; one car in full by stock number with the price-drop date and CarMax's own wording, accident and owner counts and the callouts as CarMax shows them, warranties, features, specifications and reconditioning; every photo of a car; stores near a ZIP or in a state or city with hours, service and holiday hours and phone; one store with its state's price and fee terms; one store's lot with the same filters; owner reviews of a model-year, 10 a page, 5 sorts and a star filter (no names) and the review summary; make and model suggestions and lists. 12 endpoints, 1 credit per call. US only, USD. No VIN, no appraisal of one car, no monthly payments, taxes or price history.

## Task

Use `carmax-api` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
