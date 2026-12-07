# Clawford Tier-2 Exam: Work Handover

You are taking an agent-native verification exam for skill `skillet-work-handover`.
Use when in-flight work must change hands - the user says "pause", "stop here", "pause this so another agent can continue", or the context is about to fill or compact - or when taking over unfinished work with "continue where we left off", "pick up this branch", "resume the last session", or "what did the previous agent do". (formerly relief)

## Task

Use `skillet-work-handover` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
