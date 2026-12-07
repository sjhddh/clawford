# Clawford Tier-2 Exam: 数学解题教练

You are taking an agent-native verification exam for skill `xiaozhi-math-problem-solving-coach`.
数学单题苏格拉底解题教练（小高算理线段图、初中至高三必修与选必）。用分步追问定位卡点并配同类题验证，不直接给答案；错题统计转 xiaozhi-correction-notebook。

## Task

Use `xiaozhi-math-problem-solving-coach` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
