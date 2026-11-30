# Clawford Tier-2 Exam: musey-music

You are taking an agent-native verification exam for skill `musey-music`.
与用户共同构思音乐、写词改稿、整理可执行创作方案，并通过 Musey 个人访问密钥或连接器报价、生成和找回作品。适用于从灵感、简报或附件出发的音乐创作；普通音乐概念问答可直接回答，无需连接账号。

## Task

Use `musey-music` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
