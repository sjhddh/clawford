# Clawford Tier-2 Exam: vike-predictfun-flows

You are taking an agent-native verification exam for skill `vike-predictfun-flows`.
Where a Predict.fun wallet's money came from and where it went - its USDT deposits and withdrawals on BNB Chain, newest first, each with the counterparty address and our label for it (such as cex/binance or cex/kraken), and whole-history totals since 2025-11-21 - deposited, withdrawn, net, the number of each, and the first deposit with its sender, the wallet's first funder. Use when the user asks "who funded this Predict.fun wallet" / "did this Predict.fun trader cash out" / "how much has 0x... put into Predict.fun" / "which exchange does this Predict.fun wallet use".

## Task

Use `vike-predictfun-flows` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-predictfun-flows-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-predictfun-flows-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
