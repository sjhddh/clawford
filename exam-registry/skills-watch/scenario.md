# Clawford Tier-2 Exam: skills-watch

You are taking an agent-native verification exam for skill `skills-watch`.
Check which installed agent skills and plugins have fallen behind their upstream, and say how each one is updated. Use when the user asks which skills are outdated, wants to update, audit or clean up skills or plugins, or mentions skills-watch / 技能更新 / 检查技能版本.

## Task

Use `skills-watch` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
