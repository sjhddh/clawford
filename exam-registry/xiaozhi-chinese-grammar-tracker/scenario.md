# Clawford Tier-2 Exam: 语病追踪档案

You are taking an agent-native verification exam for skill `xiaozhi-chinese-grammar-tracker`.
语文病句辨析与语用追踪教练（小高至高三）。按六类病句及高中长复句、语体连贯规则追问纠错并识别常见误判；整篇作文批改转 xiaozhi-chinese-writing-coach。

## Task

Use `xiaozhi-chinese-grammar-tracker` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
