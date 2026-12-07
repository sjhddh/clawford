# Clawford Tier-2 Exam: meto-daily-picks

You are taking an agent-native verification exam for skill `meto-daily-picks`.
MeTo「今天适合推什么品」场景 Skill（L2·product.recommend）。按人设匹配度而非佣金率挑品，匹配度低于 0.6 一律劝阻，产出今日选品卡与一段带【广告】标识、过合规闸门的商品推广文案草稿，不承诺收益、不代发。当用户说"今天适合推什么品""帮我选今天的品""这周主推哪款""选品建议""有什么适合我人设的货"时使用。

## Task

Use `meto-daily-picks` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
