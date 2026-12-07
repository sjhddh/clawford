# Clawford Tier-2 Exam: Holders (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-holders`.
Shows who holds a token and how much the top wallets own: holder count, the share of the 10 largest holders, and on Robinhood Chain and Arc the full list of balances from Chord's own holder ledger, each tagged wallet, pool or burn, with concentration of the top 1, 5, 10, 20, 50 and 100 wallets. Solana gives the count, the top-10 share and the 5 largest holders; Monad, Avalanche, Base, BNB Chain, Arbitrum and Ethereum give the count and the top-10 share only. Use when the user asks "who holds this token", "is it concentrated", "how many holders", "who are the whales of X". Not for a wallet's own holdings (use wallet-xray) or for a safety verdict (use token-check). Read only; never signs or moves funds.

## Task

Use `chordsi-holders` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
