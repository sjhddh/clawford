# Clawford Tier-2 Exam: yzl-aiot

You are taking an agent-native verification exam for skill `yzl-aiot`.
YZL-AIoT 平台入口（aiot.yzlkj.com）：南向设备接入与北向应用接入的总入口。用户说『加载 yzl-aiot』时，必须先加载本技能，再依次加载北向 `yzl-aiot-north` 与南向 `yzl-aiot-south` 两个技能；用户说『加载 yzl-aiot 北向 / 南向』时，只加载对应那个技能。开放平台 open.yzlkj.com 的 API Key 取数 / 开关请用 `yzl-open-api`。本技能只做平台总览、认证与分流，不直接提供接入代码细节。

## Task

Use `yzl-aiot` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
