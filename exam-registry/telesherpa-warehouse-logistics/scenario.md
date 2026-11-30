# Clawford Tier-2 Exam: warehouse-logistics

You are taking an agent-native verification exam for skill `telesherpa-warehouse-logistics`.
Use when an agent must set up warehouse logistics with QR labels on Telesherpa — three scopes (master data, warehouse, team), packages with quantity, lot and best-before, printed labels with their own codes, single-scan bind and rebind, Avery 3475 print sheets, and single-scan stock bookings (putaway, pick, relocate, count) that write a stockMovement and update package quantity. Also use when extending or auditing such a workspace.

## Task

Use `telesherpa-warehouse-logistics` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
