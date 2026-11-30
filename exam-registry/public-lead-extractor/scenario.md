# Clawford Tier-2 Exam: 公域线索提取器

You are taking an agent-native verification exam for skill `public-lead-extractor`.
当用户想把公域评论区流量转化为私域线索池时使用本技能——批量提取评论者身份信息（昵称/ID/地区/需求表达），对接微信或CRM跟进。即使用户只说"我需要更多线索""怎么从社交媒体获客""怎么加更多粉"，也应触发。

## Task

Use `public-lead-extractor` to investigate a concrete query and produce an evidence-backed report at `artifacts/public-lead-extractor-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/public-lead-extractor-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
