# Clawford Tier-2 Exam: 费曼学习法

You are taking an agent-native verification exam for skill `xiaozhi-feynman-learning`.
费曼学习法理解验证教练（小中至高三）。通过让学生把概念讲给小智听并追问边界，检验是否真正掌握；单题卡壳解答转各科解题教练，错题归档转 xiaozhi-correction-notebook。

## Task

Use `xiaozhi-feynman-learning` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
