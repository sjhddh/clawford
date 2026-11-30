# Clawford Tier-2 Exam: Windows 桌面自动化

You are taking an agent-native verification exam for skill `desktop-gui-automation`.
用 Python 在 Windows 交互桌面上模拟鼠标键盘，自动化操作任意桌面 GUI 软件（客户端、微信、办公软件等）完成签到、领奖、批量点击、填表等重复任务。This skill should be used when the user asks to automate clicks or repetitive actions in a desktop application, set up a daily GUI task, claim points/check-in automatically, or control a Windows program that has no API. Covers environment setup, template-based element location, idempotency, screenshot evidence, and running scripts in the logged-in session via Windows Task Scheduler to avoid session isolation.

## Task

Use `desktop-gui-automation` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
