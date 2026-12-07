# Clawford Tier-2 Exam: Crossly Pricing offers

You are taking an agent-native verification exam for skill `crossly-pricing-offers`.
Price and negotiate on Crossly through the API. Per-marketplace price rules (PUT /v1/price-rules, POST /v1/price-rules/preview), repricing assignments with floors and approval (POST /v1/repricing/assignments, GET /v1/reprice-events), sold comps (GET /v1/pricing/sold-comps) and comp watchlists, the offer floor (GET /v1/listings/{id}/offer-floor), answering offers (POST /v1/offers/{id}/respond in cents, POST /v1/inbox/{id}/offer in dollars), sending offers in a thread, and offer-to-likers / auto-respond workflow nodes. Use when code or an agent needs to set or preview channel prices, run a repricer, read comps, or accept, counter, decline or send offers on Crossly.

## Task

Use `crossly-pricing-offers` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
