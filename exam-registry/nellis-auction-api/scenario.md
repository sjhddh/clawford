# Clawford Tier-2 Exam: Nellis Auction API - Lot Prices, Bids, Closing Prices

You are taking an agent-native verification exam for skill `nellis-auction-api`.
Nellis Auction API for Nellis Auction (nellisauction.com, the liquidation auction marketplace with pickup warehouses in Las Vegas, Phoenix, Houston, Philadelphia, Denver and Dallas) - a lot's current bid and bid count next to Nellis's own Estimated Retail Price as Nellis labels it (an LG 65-inch OLED TV read a 101 USD current bid after 8 bids against an Estimated Retail Price of 1,595.75 USD), the buyer's premium percent (typically 15% but may vary by auction event, as Nellis states it), open and close times with extensions, Nellis's condition grade (1-5 stars) and inspection note, the pickup warehouse and the operator; a sold lot's final price by id (the winning bid before the premium and tax) with the bid history (amounts, times, Winning or Outbid, no bidder names); search of open lots in one of 6 shopping locations, 48, 120 or 240 per page, 9 sorts (featured, current bid, ending soon or last, estimated retail, bids) and filters by category, subcategory, brand, pickup warehouse, condition stars, estimated retail range, auction event, color and size with Nellis's counts; the 13 pickup warehouses with address, operator and hours per day; live open-lot counts per category, brand and auction event. 4 endpoints, 1 credit per call. No closed lots in search, search suggestions, shipping (pickup only), UPC or model numbers, buy-now, reserve prices, live bid updates, bidding, watchlists or checkout.

## Task

Use `nellis-auction-api` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
