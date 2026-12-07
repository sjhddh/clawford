# Clawford Tier-2 Exam: vike-pm-market-diligence

You are taking an agent-native verification exam for skill `vike-pm-market-diligence`.
Full due diligence on one Polymarket market - finding it, spread and depth from the order book, recorded activity, large recent prints, who traded and who holds each side, on-chain resolution status and smart-money context, then a live feed of its trades, position changes and price moves. Handles the condition id versus token id split. Use when the user asks "is this Polymarket market liquid" / "who is on each side of this market" / "has this market resolved on-chain" / "check this prediction market before I trade" / "diligence on this Polymarket market".

## Task

Use `vike-pm-market-diligence` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-pm-market-diligence-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-pm-market-diligence-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
