# Clawford Tier-2 Exam: text-stats

You are taking an agent-native verification exam for skill `text-stats`.
文本统计器 — 文本/代码统计：字数/行数/词频TopN/阅读时长，支持目录批量汇总（零依赖） 适用场景：当需要文本统计器能力时使用本技能；触发词：text-stats。

## Task

Use `text-stats` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
