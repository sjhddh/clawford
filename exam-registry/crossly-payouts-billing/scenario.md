# Clawford Tier-2 Exam: Crossly Payouts billing

You are taking an agent-native verification exam for skill `crossly-payouts-billing`.
Read and act on a Crossly seller's money through the API, safely. Payouts (Stripe Connect status, GET /v1/payout/wallet balances, POST /v1/payout/payouts instant or standard, PUT /v1/payout/schedule, identity verification links, net-payout estimates per platform), billing and plans (GET /v1/billing/plans, /usage, /invoices, POST /v1/billing/upgrade checkout URL; 402 plan_limit_reached and overage_consent_required), and Crossly Funding (offer, apply, draw quotes and draws, repay, auto-repay, spend controls, approvals, pay labels and fees with restricted funding CBX). Covers the payouts:write, billing:write, funding:read/write/approve scopes and which ones third-party apps can never hold. Use when building seller finance dashboards, payout automation, plan-limit handling or Crossly Funding tooling.

## Task

Use `crossly-payouts-billing` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
