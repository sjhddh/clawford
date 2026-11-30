# Clawford Tier-2 Exam: Telesherpa Art & Exhibition Transport

You are taking an agent-native verification exam for skill `telesherpa-art-exhibition-transport`.
Use when an agent must set up art and exhibition transport documentation on Telesherpa — three scopes (master data, transport, team), packed items and crates as assets, one open serviceOrder per item as the transport job with the delivery date on that order, views for overdue deliveries / due in a window from {today} to {today+30} / all open jobs, start cards in the team scope, a form that records a collection condition report (photos, notes, signatures of both parties, date) and a form that records a delivery condition report and handover with the same two signatures, each creating a protocol linked to the same job. Also use when extending or auditing such a workspace.

## Task

Use `telesherpa-art-exhibition-transport` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
