# Clawford Tier-2 Exam: Handoff3

You are taking an agent-native verification exam for skill `skill-handoff3`.
跨agent会话记忆与交接，边记边交。常驻：$LIB=项目根`.handoff3/root.txt`首行绝对路径，无则项目内`.handoff3`，指错停。每轮先读`$LIB/handoff_patches.md`（有则读、无则跳过，判据句对所有轮生效），再把实质结论追加进`$LIB/memory/mem_<agent>_<会话>.md`（空格换下划线，带agent/时间/类型/逐字quote）。写入只限`$LIB`内、其余不写（正向白名单，不穷举）；"参考某agent记忆"仅指读取。优先级：用户当轮指令>项目AGENTS.md>patches判据句>技能正文，用户答"是"的patch与AGENTS.md冲突时视为最新指令可覆盖。末条回复二选一落款：碰过mem文件（写入或修复）→落款（反引号绝对路径+token，取不到省括号），完全没碰→未写入提示（默认，拿不准用它）；语言随该条回复，拿不准用英文，模板§2.2。五动作（交接/更新记忆/自检/基于记忆/帮助）触发词与边界见references/commands.md；仅「基于记忆」须`/handoff3`前缀。

## Task

Use `skill-handoff3` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
