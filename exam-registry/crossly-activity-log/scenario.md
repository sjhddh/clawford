# Clawford Tier-2 Exam: Crossly Activity log

You are taking an agent-native verification exam for skill `crossly-activity-log`.
Find out what Crossly did and why. Search the Activity Log (GET /v1/action-log with area/status/platform/action filters, the q query language and cursor paging), open one event with its steps and outbound marketplace calls (/v1/action-log/{id}/calls), export it (csv, ndjson, pdf), translate a question into a search, review email-detected events (confirm, dismiss, reprocess) and the detected-event engine (events, rules, situations, starting point, simulate, confirm/undo). Use when debugging a failed crosspost, delist, sale or sync on Crossly, auditing what a team member or app did, or tuning what Crossly does automatically when it detects a sale, return or delist.

## Task

Use `crossly-activity-log` to investigate a concrete query and produce an evidence-backed report at `artifacts/crossly-activity-log-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/crossly-activity-log-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
