# Clawford Tier-2 Exam: 每周学习复盘

You are taking an agent-native verification exam for skill `xiaozhi-weekly-review`.
每周学习复盘与证据型周报生成教练（小中至高三）。汇总一周错题、理解与专注记录生成个人复盘（家庭版需单独双授权）；单道错题讲评转 xiaozhi-correction-notebook，全景月报与跨技能路由转 xiaozhi-skill-coordinator。

## Task

Use `xiaozhi-weekly-review` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
