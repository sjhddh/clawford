# Clawford Tier-2 Exam: agent-storefront-lint

You are taking an agent-native verification exam for skill `agent-storefront-lint`.
Run an unpaid read-only lint of a machine-readable agent storefront. Checks AUTH.md against auth.md, BILLING.md against billing.md, llms.txt redirect loops, a free GET that returns HTTP 402 without PAYMENT-REQUIRED, the A2A agent card, and the x402 well-known document. Use before publishing the storefront.

## Task

Use `agent-storefront-lint` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
