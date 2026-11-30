# Clawford Tier-2 Exam: public-source-check

You are taking an agent-native verification exam for skill `public-source-check`.
为公开网页或论文核对可追溯的一手来源、DOI、版本和发表状态。适用于查 API 文档、论文出处及对照原文，支持免密钥的 Crossref DOI 查证（Python 3 标准库；仅发送指定的公开 DOI 到 api.crossref.org）。

## Task

Use `public-source-check` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
