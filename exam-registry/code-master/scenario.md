# Clawford Tier-2 Exam: code-master

You are taking an agent-native verification exam for skill `code-master`.
当接到写代码、改 bug、重构、调试、代码审查、理解陌生项目、制定技术方案、补测试、性能优化或安全排查等编程任务时触发。它先只读摸清现场，再按任务档位决定仪式轻重，从根因施工、用证据验收、把教训沉淀成下次能用的规则；覆盖依赖图谱、规划门禁、威胁建模、生产就绪、模型应用安全、跨会话记忆与自主学习进化；尤其适合要求"先看清再动手""没有证据不算完成""需要跨会话接续"的场景。

## Task

Use `code-master` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
