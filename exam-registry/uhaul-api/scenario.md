# Clawford Tier-2 Exam: U-Haul API - Truck Rental Quotes, Locations, Self-Storage Prices, Reviews

You are taking an agent-native verification exam for skill `uhaul-api`.
U-Haul API for U-Haul (uhaul.com, the US and Canada truck rental and self-storage company) - U-Haul's own truck rental rates for a move, as its public quote form shows them for a pickup place, an optional drop-off and a date (on 2026-11-27 a one-way Dallas, TX to Austin, TX move on 2026-12-11 read $212 for the 10' Truck, $223 for the 15', $280 for the 20' and $335 for the 26', each including up to 2 days and 229 miles, with the 8' Pickup Truck and 9' Cargo Van "Not available for your move."; an in-town Chicago, IL quote read $19.95 to $49.95 plus $1.59/mile; Toronto, ON to Ottawa, ON read CAD 646 for the 10' Truck, 651 with fees, including 531 kilometers) with every truck's availability, U-Haul's Limited Availability note, inside dimensions and specs, the truck + moving labor estimate and the U-Box starting price; U-Haul locations near a city, ZIP or postal code for truck rentals, trailer rentals, moving supplies or self-storage, 6 per page, with U-Haul's location type (company center or dealer), address, public business phone, rating, review count, distance, hours, holiday hours, services and flags; one location with hours, payment methods and, for Canadian locations, the full CAD rate card (weekday and weekend day and per-km rates, daily, weekly and monthly plans with kilometers included); self-storage facilities near a place, up to 18, sorted by distance, starting rate or rating and filtered by climate control, indoor, drive-up, portable, Rent Now and RV, boat or vehicle storage; one storage facility with every unit's size, floor and climate attributes, monthly rate, Rent Now or reserve-only flag, vacant unit count and reserve window, its promotions and office and access hours (U-Haul Moving & Storage at Greenville Ave, Dallas listed 43 units, 139 vacant, a 5' x 5' indoor unit at $64.95 a month); U-Haul's own customer reviews of a location, filtered by service (trucks, storage, U-Box) and stars, sorted and paged, without reviewer names; place suggestions for pickup, drop-off and search; moving supplies prices in USD or CAD by category or product, with U-Haul's bundle prices. US and Canada, English, Spanish (es.uhaul.com) and French (fr.uhaul.com). 8 endpoints, 1 credit per call. Quotes are U-Haul's rates page only - no pickup location, nothing reserved; no trailer, towing or U-Box quotes, no price history.

## Task

Use `uhaul-api` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
