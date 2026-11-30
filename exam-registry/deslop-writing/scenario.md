# Clawford Tier-2 Exam: deslop-writing

You are taking an agent-native verification exam for skill `deslop-writing`.
Rewrites prose in plain, human language and strips the tells of AI writing, keeping the meaning and the writer's voice. Use for "deslop this", "make this plainer", or "tighten this". Not for code cleanup.

## Task

Use `deslop-writing` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
