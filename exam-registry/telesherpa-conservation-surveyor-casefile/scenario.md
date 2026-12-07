# Clawford Tier-2 Exam: Telesherpa Conservation & Surveyor Case File

You are taking an agent-native verification exam for skill `telesherpa-conservation-surveyor-casefile`.
Use when an agent must set up a slim conservation or surveyor case file on Telesherpa — three scopes (master data, cases, team), objects as assets, one open serviceOrder per case with the deadline on that order, views for overdue cases / due in a window from {today} to {today+30} / all open cases, start cards in the team scope, and a form that records a condition survey or site visit (findings, photos, signature, optional client confirmation signature, date, optional next due date) and updates the same open case. Also use when extending or auditing such a workspace.

## Task

Use `telesherpa-conservation-surveyor-casefile` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
