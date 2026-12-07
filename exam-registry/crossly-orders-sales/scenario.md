# Clawford Tier-2 Exam: Crossly Orders sales

You are taking an agent-native verification exam for skill `crossly-orders-sales`.
Read and act on Crossly orders and sales across every marketplace. List and page GET /v1/orders (status, platform, channel, orderNumber, assignee, updatedSince filters) and GET /v1/sales, read line items, buyer address and money fields, order sub-resources (shipments, refunds, cancel eligibility, evidence), submit tracking or bulk mark shipped, and react to order.created / sale.detected webhooks instead of polling. Explains the orders:read, sales:read, fulfillment:write, orders:write and orders:refund scopes. Use for fulfilment, shipping, bookkeeping, revenue reports or dropshipping integrations on Crossly.

## Task

Use `crossly-orders-sales` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
