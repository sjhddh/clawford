# Clawford Tier-2 Exam: vike-wallet-transactions

You are taking an agent-native verification exam for skill `vike-wallet-transactions`.
Raw per-wallet transfer list (individual transactions, not aggregates) with direction, day, USD, and token filters. Use when the user asks "show me recent transfers for X" / "last 100 transactions of Y" / "all USDC moves from this wallet" / any forensic audit query.

## Task

Use `vike-wallet-transactions` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-wallet-transactions-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-wallet-transactions-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
