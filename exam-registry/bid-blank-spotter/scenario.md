# Clawford Tier-2 Exam: 标书漏填速查

You are taking an agent-native verification exam for skill `bid-blank-spotter`.
投标文件发出前的漏填漏项速查工具。你把标书内容粘给本技能（或让它读文件），它按五类检查清单逐项核对：占位符残留、资质证照、商务条款、签署栏、格式规范，出「红/黄/绿」三级检查报告——红色是发出去就废标的漏填，黄色是扣分项，绿色是通过项。只做检查，不代写、不修改原文。

## Task

Use `bid-blank-spotter` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
