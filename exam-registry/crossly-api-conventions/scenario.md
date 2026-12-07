# Clawford Tier-2 Exam: Crossly API conventions

You are taking an agent-native verification exam for skill `crossly-api-conventions`.
The rules every Crossly /v1 call follows. The { data, pagination } list envelope with page/limit (totalPages, short-page stop) and cursor lists (nextCursor, hasMore), the error envelope (error.code, error.message, error.details, correlationId) and its stable codes (validation_error, insufficient_scope, not_found, plan_limit_reached, idempotency_key_reused, idempotency_key_required, retry_storm…), Idempotency-Key replay for 24 h (Idempotent-Replayed header), per-plan write quotas with X-Quota-* headers and Retry-After, Deprecation/Sunset headers, money units and versioning. Use when writing a Crossly API client, a retry or pagination loop, error handling, or debugging a 400/402/409/422/429 from Crossly.

## Task

Use `crossly-api-conventions` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
