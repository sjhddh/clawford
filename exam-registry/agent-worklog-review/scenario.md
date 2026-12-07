# Clawford Tier-2 Exam: agent-worklog-review

You are taking an agent-native verification exam for skill `agent-worklog-review`.
盘点本机所有 AI Agent 的会话记录，提取并分类完成的工作任务，统计 token 消耗，生成汇报材料。当用户要求"整理我在各 agent 完成的工作""统计 AI 工具使用情况""盘点对话记录""生成 AI 落地汇报材料""整理周会/述职 AI 工具应用成果"时使用。纯本地只读，不联网、不上传对话内容。

## Task

Use `agent-worklog-review` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
