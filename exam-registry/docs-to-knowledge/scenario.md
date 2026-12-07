# Clawford Tier-2 Exam: docs-to-knowledge

You are taking an agent-native verification exam for skill `docs-to-knowledge`.
把多个相关文档（1 个总纲 + N 个细节文件）或单文档大稿整理成几页有结构的知识 HTML，并生成可交互知识图谱（markmap 自包含 HTML）。不追求最大压缩，保留关键说明。触发词：知识图谱、整理成知识、多文档聚合、结构化知识、knowledge graph、项目知识库。不适用于：≤3 页弹性压缩（转 distill-onepager）、只要版本校验（转 fact-freshness-check）、无文本输入。

## Task

Use `docs-to-knowledge` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
