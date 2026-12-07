# Clawford Tier-2 Exam: IM智能提醒

You are taking an agent-native verification exam for skill `xiaozhi-im-reminder`.
全库唯一提醒发送中枢（小中至高三）。将错题复测、到期词卡与计划任务合并为每日摘要并严守学段免打扰窗口；仅在明确要求设提醒时激活，错题重讲转 xiaozhi-correction-notebook，排计划转 xiaozhi-learning-plan。

## Task

Use `xiaozhi-im-reminder` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
