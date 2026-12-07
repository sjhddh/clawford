# Clawford Tier-2 Exam: crossly-inventory

You are taking an agent-native verification exam for skill `crossly-inventory`.
Manage Crossly inventory items, the physical stock behind every listing. Create, update, archive and restore items (POST /v1/inventory, PATCH /v1/inventory/{id}, costBasisCents, supplier, storage location, labels), find them by SKU or updatedSince, change stock with bulk-quantity, read holds, units and activity, and set per-account caps and buffers on /v1/channel-accounts. Use when code needs to record stock, sync quantities from a warehouse or supplier, track cost of goods, or reason about how one stock count is shared across marketplaces.

## Task

Use `crossly-inventory` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
