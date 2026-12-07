# Clawford Tier-2 Exam: vike-hl-money-flows

You are taking an agent-native verification exam for skill `vike-hl-money-flows`.
Who moved big money into, out of or around Hyperliquid? The largest deposits and withdrawals, transfers between wallets, USDC moved to HyperEVM, vault deposits and withdrawals, across all wallets over the last 24 hours (up to 31 days at a time) with a USD floor, or one wallet's whole ledger. Use when the user asks "who deposited the most on Hyperliquid today" / "any big withdrawals from Hyperliquid" / "is money leaving Hyperliquid" / "where did this whale send its USDC" / "deposits over $1M this week".

## Task

Use `vike-hl-money-flows` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-hl-money-flows-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-hl-money-flows-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
