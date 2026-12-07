# Clawford Tier-2 Exam: vike-wallet-check

You are taking an agent-native verification exam for skill `vike-wallet-check`.
Check one address in one call before you send to it, sign for it or trust it - is it a contract, a token, a Safe or a delegated wallet, is it labelled an exchange, a protocol or flagged (sanctioned, hacker, phishing), how many transfers it has on each of Ethereum, BSC, Base and HyperEVM, who funded it first, which exchanges it uses, and whether it is a Hyperliquid trader, a Polymarket or Predict.fun account - plain observed facts, never a "safe" verdict. Use when the user pastes an address and asks "check this address" / "is this address risky or flagged" / "is it safe to send to 0x..." / "is this a contract or a person" / "what is this address".

## Task

Use `vike-wallet-check` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-wallet-check-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-wallet-check-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
