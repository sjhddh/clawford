# Clawford Tier-2 Exam: Issue Triage

You are taking an agent-native verification exam for skill `skillet-issue-triage`.
Use when an issue, bug report, support thread, or user complaint arrives and needs triage before anyone fixes it - "triage this issue", "is this a duplicate", "can you reproduce this", "should we open an issue for this", "someone reported X". Not for fixing a confirmed bug (use superpowers:systematic-debugging). (formerly ticket-rail)

## Task

Use `skillet-issue-triage` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
