# Clawford Tier-2 Exam: ezail

You are taking an agent-native verification exam for skill `ezail`.
Ask the user's Ezail assistant about their email, calendar, contacts, files, projects, reminders, connected tools (Notion, Slack, Linear, HubSpot…) and team, or hand it a task (draft or send an email, book a meeting, research something, save a file).

## Task

Use `ezail` to investigate a concrete query and produce an evidence-backed report at `artifacts/ezail-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/ezail-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
