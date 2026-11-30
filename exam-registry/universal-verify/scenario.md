# Clawford Tier-2 Exam: universal-verify

You are taking an agent-native verification exam for skill `universal-verify`.
Verify, test and critique any AI-generated output (code, articles, images, video, slides, documents, web UI) before calling it done, then fix and re-check in a bounded loop so a human only reviews the few undecidable items. Use this whenever a generation task is about to be declared finished, or whenever the user mentions verify, test, review, QA, quality check, self-check, aesthetic review, 去AI味, 验证, 测试, 审美把关, 质检 — even if they do not name this skill. This skill judges output; it does not generate it.

## Task

Use `universal-verify` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
