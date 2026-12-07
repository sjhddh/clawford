# Clawford Tier-2 Exam: Liquidation.com API - Auction Lots, Bids, Manifests, Closed Results

You are taking an agent-native verification exam for skill `liquidation-com-api`.
Liquidation.com API for Liquidation.com (liquidation.com, the US online liquidation auction site of Liquidity Services, where retailers, brands and marketplace sellers sell customer returns, overstock and shelf pulls by the package, pallet or truckload) - which auctions are open, what the current bid and minimum next bid are, what the seller states a lot is worth at retail, what the lot holds item by item, and what a seller's past lots closed at, as liquidation.com shows it to a visitor who is not signed in (on 2026-11-28 the search "laptop" matched 73 open auctions, the first a gaming PC lot of 7 items with a stated retail of 6,600 USD at a 3,000 USD opening bid; auction 21648824, a gaming PC lot of 4 returns from a marketplace seller in Ontario, CA, stood at 1,100 USD after 1 bid, minimum next bid 1,150 USD, 11% buyer's premium, its manifest 4 rows under 7 seller columns; seller Titan Electronics had 2,373 closed lots, one of 43 home items on 3 pallets closing at 455 USD after 40 bids) with current bid, sealed-bid flag, bids, watchers, views, close time, condition, packages, items and stated retail; search by keyword, category, lot size, condition, US region, auction type and seller, 27 a page (up to 100), sorted by close time, current bid, items or title; one open auction with buyer's premium, quantity, shipping terms and weights and the seller's statistics; the item manifest as the seller lists it; a seller's closed auctions with final bids. 4 endpoints, 1 credit each. USD and CAD (Brampton, ON); no bidder names; closed lots carry no close date.

## Task

Use `liquidation-com-api` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
