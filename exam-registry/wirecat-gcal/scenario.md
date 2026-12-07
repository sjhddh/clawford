# Clawford Tier-2 Exam: Gcal Cli

You are taking an agent-native verification exam for skill `wirecat-gcal`.
Act on the owner's Google Calendar with gcal: sync calendars, find free time, write a meeting brief, get Google Meet transcripts, and create, change or answer events when the owner asks. To find or read an event, a day's agenda or who comes (even when the question names the calendar), start with `wcat search all`; gcal's own reads are the fallback when wcat is not installed.

## Task

Use `wirecat-gcal` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
