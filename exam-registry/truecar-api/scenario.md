# Clawford Tier-2 Exam: TrueCar API - Car Prices, Market Average vs MSRP, Dealer Inventory

You are taking an agent-native verification exam for skill `truecar-api`.
TrueCar API for TrueCar (truecar.com, the US car-buying marketplace) - dealer advertised prices for new and used cars around a US ZIP next to TrueCar's own Starting MSRP and Starting Market Average per trim and its national average listed price per trim, as TrueCar labels them (the 2026 Ford F-150 XLT read a Starting MSRP of 48,490 USD and a Starting Market Average of 46,102.13, TrueCar's national average listed price for new F-150 XLTs was 60,668 across 8,315 listings, and a 2026 F-150 XLT SuperCrew 4WD near Dallas was advertised at 52,880 against an MSRP of 59,770 on Nov 26, 2026); new or used dealer inventory search around a US ZIP (required) with a radius, by make, model and trim or body style, 30 vehicles a page, TrueCar's 10 sorts and filters for model year, price, maximum mileage, drivetrain, colour, fuel type, accident-free and certified pre-owned, each vehicle with its advertised price, MSRP, TrueCar's price label and price rating as given, mileage, specs, accident and owner counts, days on market, the distance and the dealer; one listing by a VIN you supply with TrueCar's price breakdown (advertised price, the dealer's listed fees, dealer asking price), the AutoCheck flags TrueCar shows, warranties, specs and features and the dealer's hours; a model overview with trims, owner rating, specs and TrueCar's national new and used figures; owner reviews by generation with a star filter and text search (no names); a dealer's profile with hours, links and services and its new or used inventory; TrueCar's search suggestions; makes and models with slugs. 9 endpoints, 1 credit per call. US only, USD. No VIN returned, no price history, dealer reviews, dealer search near a ZIP, payment estimates or what others paid.

## Task

Use `truecar-api` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
