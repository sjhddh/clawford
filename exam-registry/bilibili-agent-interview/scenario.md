# Clawford Tier-2 Exam: 课程视频转面试知识库（一键解析url）

You are taking an agent-native verification exam for skill `bilibili-agent-interview`.
输入 B 站/抖音/小红书等主流平台的面试真题、八股、系统设计、课程或项目实战视频链接，一键解析成可直接背的面试问答卡、结构化知识点索引、项目拆解与批量课程知识库。底层经 Cue Omni Reader 远程端点解析（自动绕过各平台反爬），再由大模型按求职场景加工交付。

## Task

Use `bilibili-agent-interview` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
