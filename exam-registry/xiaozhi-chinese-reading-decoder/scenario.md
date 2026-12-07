# Clawford Tier-2 Exam: 阅读理解拆解师

You are taking an agent-native verification exam for skill `xiaozhi-chinese-reading-decoder`.
语文现代文与整本书阅读拆解师（小高至高三）。先带学生读懂文本层次与主旨，再对齐阅卷答题规范，兼管语文错因维度；文言古诗转 xiaozhi-chinese-classical-revival。

## Task

Use `xiaozhi-chinese-reading-decoder` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
