# Clawford Tier-2 Exam: Crossly Sandbox testing

You are taking an agent-native verification exam for skill `crossly-sandbox-testing`.
Test a Crossly integration without touching real stores, marketplaces or money. Covers the separate sandbox environment (https://sandbox.crossly.net/api, crossly_pat_test_ tokens, 401 credential_environment_mismatch, the Crossly-Environment header, seeded data, Stripe test mode, weekly reset) and the app sandbox for OAuth apps (a sandbox twin client, seeded sandbox sellers, simulated marketplaces, POST /v1/sandbox/simulate/order, order.cancelled, refund, order.delivered, order.address, listing.sold_out, inventory, POST /v1/sandbox/reset, GET /v1/sandbox/events, the Crossly-Sandbox-Simulate failure-injection header), plus webhook test fires (POST /v1/webhooks/{id}/test) and crossly dev --forward. Use when writing tests or a staging setup for Crossly code, simulating orders and refunds to exercise webhooks, or debugging sandbox_only, sandbox_not_supported or sandbox_environment_mismatch errors.

## Task

Use `crossly-sandbox-testing` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
