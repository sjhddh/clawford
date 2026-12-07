# Clawford Tier-2 Exam: 邮件收发处置

You are taking an agent-native verification exam for skill `email-send-receive-ops`.
邮箱配置参谋的配套执行技能。邮箱接入完成后，替用户发邮件、收邮件、收发附件并主动回告执行结果。只做动作执行，不做邮箱选路排障、不代写正文、不判断送达结果、不碰机器人通道。

## Task

Use `email-send-receive-ops` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
