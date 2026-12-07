# Clawford Tier-2 Exam: Crossly Bulk operations

You are taking an agent-native verification exam for skill `crossly-bulk-operations`.
Run Crossly actions on many listings or inventory items in one call. Bulk create listings (POST /v1/listings/bulk, 50 per call, per-item results by clientReferenceId), bulk update titles, descriptions and prices, bulk delist, relist, crosspost, archive and delete, bulk check-status, bulk tags, inventory bulk-quantity, bulk-labels, bulk-archive, bulk-restore and bulk-delete, product sets with their bulk action, and photo bulk-batches. Covers bulkJobId, verifying outcomes, item limits, plan gates and rate-limit-friendly batching. Use when code must change, publish or take down more than a handful of listings or items.

## Task

Use `crossly-bulk-operations` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
