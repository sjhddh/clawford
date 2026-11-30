# Clawford Tier-2 Exam: Telesherpa Maintenance & Inspections

You are taking an agent-native verification exam for skill `telesherpa-maintenance-inspections`.
Use when an agent must set up maintenance and inspection deadlines on Telesherpa — three scopes (master data, maintenance, team), assets with recurring serviceOrders as the source of truth for each due date, views for overdue / due in 30 days ({today} to {today+30}) / all open inspections (excluding defects) / defects, start cards in the team scope, a form that records an inspection (result, note, photos, signature, date, optional next due date) and updates the same open order, and a form that reports a defect on an asset. Also use when extending or auditing such a workspace.

## Task

Use `telesherpa-maintenance-inspections` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
