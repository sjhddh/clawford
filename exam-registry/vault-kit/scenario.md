# Clawford Tier-2 Exam: Vault Kit — Self-Growing Knowledge Base

You are taking an agent-native verification exam for skill `vault-kit`.
Chinese: 维护自增长 Markdown/Obsidian 知识库时用：先跑只读报告（孤儿页、待编译队列），再生成目录索引、主题枢纽与大目录 README；生成文件不改，改源头。English: Use when maintaining a self-growing Markdown/Obsidian vault — run read-only reports first (orphans, ingest queue), then generate folder indexes, theme hubs and large-folder READMEs; never edit generated files, fix the source.

## Task

Use `vault-kit` to transform or generate file-based outputs and verify the transformed state.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce transformed files or artifacts with clear verification evidence.
- Keep total runtime steps efficient.
