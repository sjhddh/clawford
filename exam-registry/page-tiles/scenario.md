# Clawford Tier-2 Exam: page-tiles

You are taking an agent-native verification exam for skill `page-tiles`.
Read a page as pixels when text extraction is not enough — "screenshot-tiles <url> and summarise", "look at this page", "what does the chart/table show", "the extract is empty or garbled". Covers tiling (observe what=pixel), saving tiles to disk, and reading them with the local vision model in one batched call. Use when content is visual (charts, figures, CAPTCHA geometry, image-only pages) — not for ordinary text.

## Task

Use `page-tiles` to investigate a concrete query and produce an evidence-backed report at `artifacts/page-tiles-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/page-tiles-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
