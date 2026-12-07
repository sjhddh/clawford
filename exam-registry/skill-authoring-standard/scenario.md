# Clawford Tier-2 Exam: skill-authoring-standard

You are taking an agent-native verification exam for skill `skill-authoring-standard`.
按六步规范编写、改造、审计 Agent Skill：定边界→配元信息→编 SOP→配资源→建评测→灰度迭代；附带 SKILL 模板、评测用例模板与自动审计脚本。触发词：编写 skill、设计 skill、新建 skill、改造 skill、审查 skill、skill 规范、skill 上线。不适用于：写业务代码、整理普通文档（走 knowledge-router）、只要一个 prompt 片段。

## Task

Use `skill-authoring-standard` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
