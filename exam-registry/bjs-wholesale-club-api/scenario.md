# Clawford Tier-2 Exam: BJ's Wholesale Club API - Club Prices, Instant Savings, Coupons, Reviews

You are taking an agent-native verification exam for skill `bjs-wholesale-club-api`.
BJ's Wholesale Club API for BJ's (bjs.com, the US warehouse club; USD) - BJ's online prices, instant savings and coupons as BJ's shows them to a visitor (Scotch-Brite lint rollers, 4 pk. read $9.99 against a $12.99 regular price, $3 savings, offer from 2026-11-12 to 2026-12-25; Folgers Classic Roast 43.5 oz. $24.79 with a "$4.00 off" coupon and 15,079 bought last month), with the club price and club sale of the club BJ's assigned to the visit where it gives one (priced_for Jersey City, NJ, club 0044, on a TV category, a Samsung 75" TV $599.99 with a $397.99 sale to 2026-11-30); member-only items are flagged (member_only_price true) and carry the list price only, never a hidden member price; club-only items carry price null; keyword search and category listings, the first 40 results with BJ's total (125 for coffee) and facets, departments and related searches; one product by id or link with UPC, model, regular price, savings, offer dates, unit price, every variant and the clubs eligible for same-day delivery, pickup, ship from club and EBT; the full category tree (982 categories, 13,503 products); reviews 10 per page with the rating histogram, recommend ratio and BJ's own AI review summary, plus page 1 of Q&A, no reviewer names; BJ's guest coupon book (268 of 567 offers loaded, value, limit, expiry, qualifying BJ's item numbers); the club directory (283 clubs in 22 states, openings included). 7 endpoints, 1 credit per call. US only. No price or stock at a club you choose, no ZIP club finder, no member prices, no results past the first 40, no gas prices, no price history.

## Task

Use `bjs-wholesale-club-api` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
