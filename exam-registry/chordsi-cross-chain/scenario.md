# Clawford Tier-2 Exam: Cross-chain Move (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-cross-chain`.
Moves a token from one chain to another (and can swap on the way): USDC from Arbitrum to Monad, ETH from Base to Ethereum, USDC on Monad into NVDA on Robinhood Chain. Between Monad, Robinhood Chain and Arc it uses Chord's own plan (its router on each side, Circle CCTP or Relay in the middle); between other chains it uses Relay or LI.FI end to end. Shows what arrives, the minimum, every fee, the wait and who pays gas, then, after the person's yes, returns the UNSIGNED steps for their wallet and tracks the move until it lands. Use when the user wants to bridge, move or send a token to another chain, or asks what a move costs. Not for swaps on one chain (swap), Solana, or sending to another person. Never signs or moves funds.

## Task

Use `chordsi-cross-chain` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
