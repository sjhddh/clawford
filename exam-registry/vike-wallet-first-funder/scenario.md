# Clawford Tier-2 Exam: vike-wallet-first-funder

You are taking an agent-native verification exam for skill `vike-wallet-first-funder`.
Find who sent a wallet its first coins - the earliest inbound transfer of the chain's coin (ETH, BNB, HYPE) and the earliest priced token transfer, each with the sender, the sender's label (an exchange withdrawal, a bridge, a known entity), the time, the amount in coins and USD and the transaction hash - on Ethereum, BSC, Base or HyperEVM, with how far back our history goes. Use when the user asks "who funded this wallet" / "where did its first ETH come from" / "trace the origin of 0x..." / "was it funded from an exchange or a mixer" / "did these wallets get funded by the same address".

## Task

Use `vike-wallet-first-funder` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-wallet-first-funder-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-wallet-first-funder-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
