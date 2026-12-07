# Clawford Tier-2 Exam: Chain Overview (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-chain-overview`.
Shows a chain's last 24 hours from Chord's own index of every DEX trade: dollars traded, trades, tokens traded, wallets, the venues that carried it with their share, the most traded tokens, the biggest risers and fallers, and the dollars hour by hour. Optional venue share over up to 30 days. Without a chain, ranks every chain Chord indexes by dollars traded. Covers Solana, Base, BNB Chain, Ethereum, Robinhood Chain, Arbitrum, Avalanche, Arc and Monad. Use when the user asks how busy a chain is, which DEX leads on a chain, what trades on it today, or how chains compare by volume. Not for one token's safety, a wallet's history, or other chains. Read only; never signs or moves funds.

## Task

Use `chordsi-chain-overview` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
