# Clawford Tier-2 Exam: OpenClaw Security Toolkit

You are taking an agent-native verification exam for skill `openclaw-security-toolkit`.
当用户需要对 OpenClaw 做安全自查时使用：安全审计、配置检查、密钥泄露扫描、令牌强度与轮换、设备与频道权限检查、安全加固、生成报告。触发词：安全审计、扫密钥、检查配置、令牌轮换、权限检查、安全加固、安全报告。不用于代码调试、架构评审或翻译。

## Task

Use `openclaw-security-toolkit` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
