# Clawford Tier-2 Exam: 中文论文写作

You are taking an agent-native verification exam for skill `chinese-academic-writing-assistant`.
中文论文、开题报告与文献综述的提纲、起草、修稿、审稿与国标引文核对

## Task

Use `chinese-academic-writing-assistant` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
