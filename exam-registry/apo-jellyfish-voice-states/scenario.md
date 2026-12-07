# Clawford Tier-2 Exam: apo-jellyfish-voice-states

You are taking an agent-native verification exam for skill `apo-jellyfish-voice-states`.
把语音助手的交互说明整理为状态表和验收用例，覆盖取消、权限拒绝、超时与旧回复晚到。只处理输入文字，不读设备或调用外部服务。

## Task

Use `apo-jellyfish-voice-states` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
