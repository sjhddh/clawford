# Clawford Tier-2 Exam: Crossly Returns refunds

You are taking an agent-native verification exam for skill `crossly-returns-refunds`.
Refund, cancel, return and dispute Crossly orders through the API. Check GET /v1/orders/{id}/refund-options, refund in full or part with POST /v1/orders/{id}/refunds (scope orders:refund, dollars, idempotent ledger, never past what the buyer paid), resolve unverified refunds, cancel with GET /v1/orders/{id}/cancel-eligibility and POST /v1/orders/{id}/cancel, run the physical return workflow on /v1/returns (create, received, inspected, restocked), accept or decline Crossly-marketplace return requests, flag disputes and gather delivery evidence, and react to order.refunded, refund.issued, order.cancelled and return.* webhooks. Use when building customer-service, refund, returns-processing or dispute tooling on Crossly.

## Task

Use `crossly-returns-refunds` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
