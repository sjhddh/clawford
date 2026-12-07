# Clawford Tier-2 Exam: Discount Tire API - Tire Prices by Store, Vehicle Fitment, Stock

You are taking an agent-native verification exam for skill `discount-tire-prices-api`.
Discount Tire API for Discount Tire (discounttire.com, the US tire and wheel retailer, America's Tire in parts of CA, PA, NJ and NY) - Discount Tire tire prices per tire at the store you name (a store code or a ZIP, the store used echoed in every answer), the same tire at other Discount Tire and America's Tire stores (Michelin Defender 2 225/65R17 read $206 at 9 stores in 8 states and $205 at an America's Tire store in New Jersey; across 45 tires 0 differences in TX, FL and WA, 1 in CA, 3 in MI, 13 of 32 at the NJ store), no set-of-four price field (4 x the per-tire price is arithmetic), promotions as Discount Tire words them with their end date (many carry condition MYACCOUNT, which may need a Discount Tire account); tires by size with staggered front / rear pairs, the vehicle selector one step per call (years, makes, models, trims, tire size options, fitment with front and rear sizes, staggered flag and optional plus sizes), the tires Discount Tire lists for a vehicle with the OE tire flagged and its Treadwell ranking estimates; one tire or wheel in full (UTQG, load index, speed rating, tread depth, GTIN, manufacturer part number), every size of a model with its price; the exact units of up to 4 items at the stores near a ZIP (5 per page, 10-150 miles), where a store with 0 units can still say "Available as soon as <date>"; wheels by size or by vehicle; models by category, brand or keyword; the stores near a ZIP, city or point, one store with dated hours, store reviews, Discount Tire's own tire reviews with full paging, sorts and a star filter (no reviewer names), the category list, search suggestions and a store's appointment calendar, read only. 15 endpoints, 1 credit per call. No set price field, installation or fee amounts, road hazard or certificate prices, financing, Treadwell chat, fleet accounts, Tire Rack, price history, booking or checkout.

## Task

Use `discount-tire-prices-api` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
