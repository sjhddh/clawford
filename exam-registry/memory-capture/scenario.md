# Clawford Tier-2 Exam: memory-capture

You are taking an agent-native verification exam for skill `memory-capture`.
PicoClaw memory 会话记忆技能：读取 hook 的 turn_end 通告，先把会话追加到中间 inbox（turns.jsonl），再由 collect/decisions/apply 三段式沉淀成带日期的每日笔记；不改写 MEMORY.md，仅检测其容量、超限时提醒用户自行摘要。触发：捕获记忆、写每日笔记、记忆捕获、memory capture、会话归档、picoclaw memory、agent memory。

## Task

Use `memory-capture` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
