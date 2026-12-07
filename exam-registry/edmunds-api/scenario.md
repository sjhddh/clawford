# Clawford Tier-2 Exam: Edmunds API - Car Listings, Suggested Price, Appraisal Values, Reviews

You are taking an agent-native verification exam for skill `edmunds-api`.
Edmunds API for Edmunds (edmunds.com, the US car research and shopping site owned by CarMax) - MSRP, invoice and Edmunds Suggested Price per trim of a model year, with the place Edmunds computed the suggested price for, as Edmunds gives them (the 2026 Ford F-150 XLT read MSRP 50,850 USD, invoice 47,726 and Edmunds Suggested 48,579 near Norwalk, CT 06850, based on sales through November 16th, on Nov 26, 2026), and Edmunds' used-car values per style and condition (dealer retail, private party, trade-in, auction) for the mileage and place Edmunds states; car listings around a US city and state (a ZIP is not accepted) within 10 to 500 miles, used and certified or new, by make and model or every make, 21 a page, 5 sorts and filters for year, price, mileage, trim, drivetrain, colour, body type, Edmunds deal rating and no accidents, each listing with price, last price change, MSRP, Edmunds' local and national deal rating with its price limits and savings, days on Edmunds, estimated days to sell, history summary and the seller; one listing by a VIN you supply with dealer fees, destination fee, price history, history flags and the dealer's hours; owner reviews of a model year, 5 a page, 4 sorts and a star filter (no names); a dealer's page with sales and service ratings, inventory counts and reviews (no names); a model year's research page with every style's base MSRP and invoice, the expert review and the owner rating; every make and one make's models. 8 endpoints, 2 credits per call. US only, USD. No VIN returned, no ZIP search, no dealers near a ZIP, no private-seller search, no autocomplete or market trends.

## Task

Use `edmunds-api` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
