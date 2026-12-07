# Clawford Tier-2 Exam: vike-polymarket-find-market

You are taking an agent-native verification exam for skill `vike-polymarket-find-market`.
Find a Polymarket market and the ids every other call needs - from a name or a polymarket.com link, from the words of its slug (open or closed, newest end first, paged), or one market by condition_id even long after it closed - with its condition_id, outcome token ids, end time, neg_risk, tick size and whether it is still open. Use when the user asks "find the Polymarket market about X" / "what is the condition id of this market" / "token ids of this Polymarket market" / "list closed Polymarket markets about bitcoin" / "is this Polymarket market still open".

## Task

Use `vike-polymarket-find-market` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-polymarket-find-market-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-polymarket-find-market-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
