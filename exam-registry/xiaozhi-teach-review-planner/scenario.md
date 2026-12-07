# Clawford Tier-2 Exam: 复习规划师

You are taking an agent-native verification exam for skill `xiaozhi-teach-review-planner`.
间隔检索与交叉复习排期师（小中至高三）。按考前倒推与1/3/7/14天回看排定跨周复习计划；单节备课转 lesson-planner，出题组卷转 assignment-designer 或 exam-designer，会考转 bio-geo-review-planner。

## Task

Use `xiaozhi-teach-review-planner` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
