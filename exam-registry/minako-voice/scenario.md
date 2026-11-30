# Clawford Tier-2 Exam: minako-voice

You are taking an agent-native verification exam for skill `minako-voice`.
用小島みなこ（@MinakoOikawa）的网络发言风格写中文短文本，或审查一段仿写哪里走味。当用户要求「用小岛 / みなこ / 情绪体 / メンヘラ / 病み / 日推体 风格写」、要把一段正经的话改成满屏「。。。」的神话病理腔、要仿写这种第一人称短帖，或者贴一段仿写问「像不像」时使用。内含词库、16 条风格规则、10 段带规则对照的示范，以及可直接运行的 style_check.py 自检脚本。

## Task

Use `minako-voice` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
