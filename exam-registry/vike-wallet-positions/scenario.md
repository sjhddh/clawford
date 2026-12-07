# Clawford Tier-2 Exam: vike-wallet-positions

You are taking an agent-native verification exam for skill `vike-wallet-positions`.
Show what one wallet made or lost on each token it traded on Ethereum, BSC, Base or HyperEVM - per token the amount and USD bought and sold, average buy and sell price, realized profit, the balance held now with its value and unrealized profit - plus its total realized and unrealized PnL and how many tokens were profitable. Use when the user asks "what did this wallet make on each token" / "is 0x... in profit" / "what is it holding and at what cost" / "its biggest wins and losses" / "what is its average entry on PEPE".

## Task

Use `vike-wallet-positions` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-wallet-positions-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-wallet-positions-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
