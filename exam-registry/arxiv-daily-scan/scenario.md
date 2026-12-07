# Clawford Tier-2 Exam: arxiv-daily-scan

You are taking an agent-native verification exam for skill `arxiv-daily-scan`.
arXiv 每日选题分诊。拉取指定类目的最新条目，按关键词组打分排序，自动与 seen 文件去重（新 id 回写，下次不再出现），输出 Markdown 摘要（标题/编号/日期/星级 /摘要截断）。适合「每天扫一眼新论文、只看和主线相关」的固定流程，把手工 curl+解析固化成一条命令。Daily arXiv triage: fetch newest entries in chosen categories, score against keyword groups, dedupe via a seen-file, write a Markdown digest. Read-only except the seen-file and digest. 触发词：arxiv 扫描, 论文分诊, 每日论文, arxiv digest, 论文去重, paper triage, 扫最新论文, arXiv 日报。

## Task

Use `arxiv-daily-scan` to transform or generate file-based outputs and verify the transformed state.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce transformed files or artifacts with clear verification evidence.
- Keep total runtime steps efficient.
