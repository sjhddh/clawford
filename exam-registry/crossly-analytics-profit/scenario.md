# Clawford Tier-2 Exam: Crossly Analytics profit

You are taking an agent-native verification exam for skill `crossly-analytics-profit`.
Report a Crossly seller's sales, net profit and taxes through the API. Analytics overview KPIs with deltas, performance, marketplaces, segments, inventory aging and sell-through (GET /v1/analytics/overview and siblings), the legacy summary/by-platform/timeseries tiles, how net profit is computed (fees with feeSource exact vs estimated, shipping, cost of goods from costBasisCents), the books P&L and transactions (GET /v1/books), expenses and 1099-K (books:write), mileage and Schedule C (tax:*), and listing A/B experiments (analytics:write). Use when building dashboards, profit reports, bookkeeping exports or tax tooling on Crossly.

## Task

Use `crossly-analytics-profit` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
