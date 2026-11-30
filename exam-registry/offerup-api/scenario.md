# Clawford Tier-2 Exam: OfferUp API - Used Prices by City, Listings, Cars

You are taking an agent-native verification exam for skill `offerup-api`.
OfferUp API for OfferUp (offerup.com, the US local marketplace for buying and selling used items, cars and trucks) - used asking prices by city - search OfferUp by keyword around any US ZIP code (required) with a radius, and location.resolved says which area OfferUp used (98101 read Seattle, 60601 Chicago, 75201 Dallas), so the same item's asking prices can be read metro by metro; sorted by best match, newest, distance or price, and for vehicles by newest model year or lowest mileage, filtered by asking price, condition and category, and in Cars & Trucks by dealer or private seller, make, model year and maximum mileage; filters_not_applied lists any filter OfferUp did not apply to the feed; 44-50 listings a page up to page 50, no total count, promoted listings marked sponsored; any OfferUp category by slug or id around a ZIP; one listing with asking price, original price, firm price, condition, posted date, description (phone numbers, emails and VIN-like codes removed), photos, category attributes, vehicle details (make, model, year, mileage, trim, drivetrain; no VIN), city and state and the seller's public numbers (seller type, rating, items sold, joined, response time; a name only for dealer and business accounts); a seller's public profile with rating tags, followers and the first 20 listings, plus website and opening hours for dealers and businesses; the category tree (14 top-level, 151 in all). 5 endpoints, 1 credit per call (a listing that needs a second fetch is 2). Asking prices, not sold prices; OfferUp publishes no sold listings; no shipping (OfferUp listings are local pickup since 2025), no search suggestions, no total count, no seller names for individuals, no VINs, no price history.

## Task

Use `offerup-api` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
