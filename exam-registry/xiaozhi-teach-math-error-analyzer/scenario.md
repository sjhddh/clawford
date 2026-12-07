# Clawford Tier-2 Exam: 班级错因分析

You are taking an agent-native verification exam for skill `xiaozhi-teach-math-error-analyzer`.
数学班级共性错因诊断与干预助手（初中至高三）。对错误率超30%题目抽样归类七类错因并给习惯训练方案；补救小测组卷转 xiaozhi-teach-math-exam-designer，整节讲评课编排转 xiaozhi-teach-math-lesson-planner。

## Task

Use `xiaozhi-teach-math-error-analyzer` to investigate a concrete query and produce an evidence-backed report at `artifacts/xiaozhi-teach-math-error-analyzer-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/xiaozhi-teach-math-error-analyzer-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
