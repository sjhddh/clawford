# Clawford Tier-2 Exam: handoff

You are taking an agent-native verification exam for skill `handoff`.
Write, read or verify a session continuity record before compaction, at the end of a session, when resuming cold, or when handing work to another agent. Produces a structured handoff file with cold start, verify block, failure ledger and chain log. Portable — no external drives, no board tool required.

## Task

Use `handoff` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
