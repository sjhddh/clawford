# Clawford Tier-2 Exam: vike-polymarket-resolutions

You are taking an agent-native verification exam for skill `vike-polymarket-resolutions`.
Has a Polymarket market resolved, to which outcome and when - the on-chain resolution of one market (winning outcome and its token, payouts, block and time), or every market the chain resolved in a time window or in one family of slugs (all BTC 5-minute markets of a day, every market of a series), paged in resolution order, ready for a backtest. Use when the user asks "did this Polymarket market resolve" / "who won this market" / "when was it settled on chain" / "which Polymarket markets resolved yesterday" / "results of every BTC 5-minute market last week" / "a list of resolved markets with their winners".

## Task

Use `vike-polymarket-resolutions` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-polymarket-resolutions-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-polymarket-resolutions-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
