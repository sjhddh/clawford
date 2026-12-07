# Clawford Tier-2 Exam: Swap (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-swap`.
Finds the best route for a token swap on Monad, Robinhood Chain, Arc, Avalanche, Base, BNB Chain, Arbitrum and Ethereum, through Chord's router (another aggregator only when Chord has no route). Resolves both tokens, checks an unlisted token for honeypots and taxes before quoting, shows amount, route, fee and minimum received, then, after the person's yes, builds the UNSIGNED transaction and simulates it from their wallet. Use when the user wants to buy, sell, swap, trade or convert one token into another on one chain, or asks for a swap quote or the best price. Not for Solana (solana-swap), moving tokens between chains (cross-chain), tokenized stocks (stock-tokens), transfers, perps or limit orders. Never signs or moves funds.

## Task

Use `chordsi-swap` to transform or generate file-based outputs and verify the transformed state.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce transformed files or artifacts with clear verification evidence.
- Keep total runtime steps efficient.
