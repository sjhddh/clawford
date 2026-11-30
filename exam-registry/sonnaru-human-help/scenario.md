# Clawford Tier-2 Exam: sonnaru-human-help

You are taking an agent-native verification exam for skill `sonnaru-human-help`.
Use when part of a task needs a real person in Korea rather than an AI — for example a native Korean speaker checking AI-generated or translated Korean text before it is published, a human judgment or opinion, or a check that has to happen in Korea. Explains what Sonnaru offers and how a person orders it; Sonnaru's tools are read-only and never pay.

## Task

Use `sonnaru-human-help` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
