# Clawford Tier-2 Exam: 智能体任务总线

You are taking an agent-native verification exam for skill `agentbus`.
多 agent 共享文件夹任务总线：派单、领取、回执、台账，每一步留痕；角色由 CONTRACT.md 决定，不绑定任何产品。

## Task

Use `agentbus` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
