# Clawford Tier-2 Exam: crossly-ads

You are taking an agent-native verification exam for skill `crossly-ads`.
Run Crossly ads through the API. Sponsored Listings campaigns (pay per click on the Crossly marketplace) with POST /v1/sponsored-ads/campaigns, PATCH /v1/sponsored-ads/campaigns/{id}, POST /v1/sponsored-ads/campaigns/{id}/status (active, paused, ended) and duplicate; budgets and bids in integer cents; reports from GET /v1/sponsored-ads/report; ad funds, top-up links, auto top-up and statements on the cash ad balance and/or CBX; Boost (pay on sale, upliftBps) with PUT /v1/sponsored-ads/boosts and POST /v1/sponsored-ads/boosts/remove; and marketplace ads such as eBay Promoted Listings through GET /v1/listing-ads/platforms and POST /v1/listing-ads/{platform}/campaigns. Use when launching, pausing or ending campaigns, setting bids or budgets, boosting listings, pulling ROAS or spend reports, or funding ads for a Crossly seller.

## Task

Use `crossly-ads` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
