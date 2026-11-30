# Clawford Tier-2 Exam: knowledge-router

You are taking an agent-native verification exam for skill `knowledge-router`.
知识整理总入口：对任意输入（一个链接、一个文档、多个文档/目录）自动路由到 distill-onepager（1–3 页弹性压缩，默认 1–2 页）或 docs-to-knowledge（3–6 页结构化知识+图谱），并强制执行 fact-freshness-check 知识校验。触发词：帮我整理知识、这个链接总结一下、这些文档整理成、浓缩（没说几页时）、知识整理、自动选择方式。不适用于：用户已点名下游 skill、只要求校验、输入无文本。

## Task

Use `knowledge-router` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
