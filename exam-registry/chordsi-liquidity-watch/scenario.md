# Clawford Tier-2 Exam: Liquidity Watch (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-liquidity-watch`.
Shows who added or pulled liquidity on a token in the last day: totals added and removed, the net, the largest removals, the wallets that took the most out net of what they put back, and a flag when a pull is large against the token's liquidity (the classic rug). Avalanche, Base, BNB Chain, Arbitrum and Ethereum: every add and remove with its wallet, read live from the token's busiest pools. Solana: per pool, deposits against withdrawals. Arc: the token's pool list only. Monad and Robinhood Chain are not covered. Use when the user asks whether liquidity was pulled or drained, who removed it, or if a token is being rugged. Not for price or volume (token-stats), holders (holders) or contract safety (token-check). Read only; never signs or moves funds.

## Task

Use `chordsi-liquidity-watch` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
