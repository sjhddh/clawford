# Clawford Tier-2 Exam: 语文教案设计

You are taking an agent-native verification exam for skill `xiaozhi-teach-chinese-lesson-planner`.
语文课标任务群与单篇/群文教案设计器（小高至高三必修与选必）。统筹大单元任务链与一课一主问题精读课时教案；专项作文转 teach-chinese-writing-guide，整卷讲评课转 teach-lesson-planner。

## Task

Use `xiaozhi-teach-chinese-lesson-planner` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
