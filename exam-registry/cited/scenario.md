# Clawford Tier-2 Exam: cited

You are taking an agent-native verification exam for skill `cited`.
Before an agent ships any artifact that cites sources (a report, a lead list, a research summary, a changelog claim), re-fetch every cited source and confirm the claim is actually there — not just self-graded by the model that wrote it. Use when an agent's output includes claims attributed to a URL and those claims need to be trustworthy before a human sees them.

## Task

Use `cited` to investigate a concrete query and produce an evidence-backed report at `artifacts/cited-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/cited-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
