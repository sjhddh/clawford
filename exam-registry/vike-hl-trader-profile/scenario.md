# Clawford Tier-2 Exam: vike-hl-trader-profile

You are taking an agent-native verification exam for skill `vike-hl-trader-profile`.
Full profile of one Hyperliquid wallet - equity, open positions, cohort labels, lifetime PnL against deposits, win rate and risk metrics, per-symbol record, closed trades, funding paid, deposits and withdrawals, orders, TWAPs, leverage changes, liquidations, builder routing, and a live feed of its fills and closed trades. Use when the user gives a Hyperliquid address and asks "is this trader any good" / "profile this HL wallet" / "what is this wallet's track record" / "show the fills, funding or deposits of 0x..." / "watch this trader".

## Task

Use `vike-hl-trader-profile` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-hl-trader-profile-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-hl-trader-profile-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
