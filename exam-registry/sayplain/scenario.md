# Clawford Tier-2 Exam: sayplain

You are taking an agent-native verification exam for skill `sayplain`.
中文技术书与文档的「去 AI 味」审校工作流 Skill，附 4 个零依赖 Python 质检脚本。当用户要求去 AI 味、消除翻译腔、改写技术章节、统一术语口径或点名 sayplain 时使用；按格式统一、改写、只删不添减法、事实锚复核四道工序执行，确保数字代码专名不丢。不用于外文翻译或从零写作。

## Task

Use `sayplain` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
