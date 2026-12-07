# Clawford Tier-2 Exam: Crossly Buyer API

You are taking an agent-native verification exam for skill `crossly-buyer-api`.
Build a shopper's app on the Crossly Buyer API (/v1/buyer/*) with a buyer OAuth token (buyer:* scopes, no PAT) and @crossly/buyer-sdk createBuyerClient. Covers catalog search, a listing, availability and shipping (buyer:catalog:read), the cart and its delivered quote (cart.addItem, cart.quote, taxComplete, meta.checkoutUrl), unattended POST /v1/buyer/checkout behind buyer:checkout:write and the per-key spending controls (GET/PUT /v1/buyer/checkout/controls), orders (list, eligibility, cancel, received, item-not-received case), feedback, integer-cents money, errors, rate limits, required idempotency and monitor webhook signatures. Use when writing code that acts on a person's own Crossly shopping, or when a Buyer API call returns 401, 402, 403 or 429.

## Task

Use `crossly-buyer-api` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
