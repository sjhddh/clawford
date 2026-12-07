# Clawford Tier-2 Exam: SKILL 编写工具

You are taking an agent-native verification exam for skill `xiaozhi-skill-creator`.
小智伴学SKILL开发者编写与自检工具（面向开发者与编程基础高中生）。提供四层提示词骨架、未成年人安全危机底线模板与门禁自检清单；日常学科答疑与备课请使用对应业务技能。

## Task

Use `xiaozhi-skill-creator` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
