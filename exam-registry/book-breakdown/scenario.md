# Clawford Tier-2 Exam: book-breakdown

You are taking an agent-native verification exam for skill `book-breakdown`.
把一整本电子书(EPUB/PDF)拆解成可离线阅读的单文件 HTML 拆书报告——包含全书总结、卡片列表式思维导图、以及可展开细看的逐章摘要,并在磁盘上留下结构化的中间产物(章节原文、元数据、各级总结)。当用户上传或指向一个电子书文件,并提到"拆书""读书笔记""总结这本书""把这本书讲明白""不想读原书但想掌握内容""book summary"之类的诉求时,使用本技能。即使用户没有说"拆书"两个字,只要任务是对一整本书做端到端的结构化总结并产出成品文件,也应该使用本技能。不适用于单篇文章、论文、章节片段,或只需要口头回答几句的轻量提问。

## Task

Use `book-breakdown` to investigate a concrete query and produce an evidence-backed report at `artifacts/book-breakdown-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/book-breakdown-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
