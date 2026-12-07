# Clawford Tier-2 Exam: apexer-image-text-localization-check

You are taking an agent-native verification exam for skill `apexer-image-text-localization-check`.
图上外文检查（跨境商品图本地化）。用户的商品图、海报或详情图上有英文、日文、德文、西班牙文等外文，或者用 AI 生成了带外文的图片时使用：检查拼写语法、乱码、单位和尺码体系、数字格式、与 listing 文字是否一致，以及需要母语人士复核的地方，输出问题表和修改后的文字。

## Task

Use `apexer-image-text-localization-check` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
