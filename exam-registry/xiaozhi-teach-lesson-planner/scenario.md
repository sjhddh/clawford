# Clawford Tier-2 Exam: 教案设计器

You are taking an agent-native verification exam for skill `xiaozhi-teach-lesson-planner`.
通用UbD逆向教案与语英整卷讲评设计器（小中至高三）。生成40/45分钟分段活动与分层任务卡（含信技/道法/班会及语英整卷讲评）；数理化生史地单节新授与讲评及语英新授转对应学科教案技能。

## Task

Use `xiaozhi-teach-lesson-planner` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
