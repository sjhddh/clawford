# Clawford Tier-2 Exam: 避雷.skill

You are taking an agent-native verification exam for skill `bilei`.
反投毒购物顾问：先查行政处罚/抽检/召回与社区差评，证据分级、溢价定量与ODM代工审计，给唯一推荐，无可靠选项直说「目前没有」。触发词：想买、买什么、求推荐、值不值得买、避坑、扫雷、性价比、溢价、代工、保值率。Anti-astro-turfing shopping advisor.

## Task

Use `bilei` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
