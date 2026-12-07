# Clawford Tier-2 Exam: vike-transaction-lookup

You are taking an agent-native verification exam for skill `vike-transaction-lookup`.
Tell what happened in one transaction from its hash - whether it went through, who sent it and to which contract, how much of the chain's coin and of each token moved between whom with USD values, the fee paid, and the label of every address involved - on Ethereum, BSC, Base and HyperEVM. Use when the user pastes a transaction hash or asks "what happened in this transaction" / "did my transaction go through" / "who received the tokens in 0x..." / "what did this swap move" / "which exchange did this transfer go to".

## Task

Use `vike-transaction-lookup` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-transaction-lookup-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-transaction-lookup-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
