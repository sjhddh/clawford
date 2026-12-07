# Clawford Tier-2 Exam: 会勇禾口王·终端工作台（免费版）

You are taking an agent-native verification exam for skill `hekouwang-terminal-lite-skill`.
Hekouwang Terminal Lite 的 hkw CLI Agent 适配器：在 macOS 上只读探测后安装、迁移、换肤、体检、同步、更新或卸载终端配置，也可用 pro install 叠加专业版 zip。写操作须用户明确要求；已有自定义 .zshrc 先 migrate 报告；setup-cli 仅作显式 --config 的例外入口。不用于与终端配置无关的普通编码。

## Task

Use `hekouwang-terminal-lite-skill` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
