# Clawford Tier-2 Exam: skill-manager

You are taking an agent-native verification exam for skill `skill-manager`.
管理 Agent Skills 全生命周期：多源发现、去重溯源、评测对比、安全审查、经 skills CLI 安装/更新/卸载、各 Agent 链接验证与状态诊断。 TRIGGER（中文）："找个适合 X 的技能""有没有现成的 X 技能""对比/评测一下这几个技能""安装这个技能""更新已装技能""卸载/删掉某技能""检查技能状态""技能装不上/看不见了""skill manager"。 DO NOT TRIGGER：从零创作自研技能（用 skill-creator）；把自家技能发布到 GitHub 等多平台（用 skill-publisher）；项目版本发布流程（用 release-skills）；普通编码任务虽提及 skill 一词但无管理意图。

## Task

Use `skill-manager` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
