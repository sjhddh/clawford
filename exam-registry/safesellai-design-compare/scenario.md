# Clawford Tier-2 Exam: safesellai-design-compare

You are taking an agent-native verification exam for skill `safesellai-design-compare`.
面向跨境卖家已拿到具体外观专利号或被投诉后的 1:1 附图深度比对技能，按美国法院普通观察者框架比对产品实拍图与指定专利官方视图，输出相同点、差异点与改模方向。

## Task

Use `safesellai-design-compare` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
