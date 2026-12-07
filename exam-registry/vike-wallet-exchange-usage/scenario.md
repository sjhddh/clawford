# Clawford Tier-2 Exam: vike-wallet-exchange-usage

You are taking an agent-native verification exam for skill `vike-wallet-exchange-usage`.
Show which centralised exchanges a wallet deposits to and withdraws from - per exchange the USD sent and received, the number of transfers each way, the share of all its outgoing USD, first and last seen - over 30 days to all time on Ethereum, BSC, Base or HyperEVM, and whether it sweeps 90%+ of its money to one exchange. Use when the user asks "which exchanges does this wallet use" / "where does 0x... cash out" / "does it deposit to Binance" / "how much did it withdraw from Coinbase" / "is this an exchange deposit address".

## Task

Use `vike-wallet-exchange-usage` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-wallet-exchange-usage-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-wallet-exchange-usage-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
