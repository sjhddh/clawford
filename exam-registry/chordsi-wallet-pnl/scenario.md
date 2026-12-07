# Clawford Tier-2 Exam: Wallet PnL (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-wallet-pnl`.
Measures whether a wallet makes money from its swaps: realized profit (sold) and open profit (still held) per chain and per token at average cost, a day-by-day realized calendar, and its latest swaps with explorer links. Reads a 0x wallet on Monad, Robinhood Chain, Arc, Avalanche, Base, BNB Chain, Arbitrum and Ethereum at once, adds Solana with the wallet's Solana address, or reads a Solana address alone. Counts swaps on every venue Chord indexes, not only Chord's own router; transfers, holdings and staking are not trades, so a wallet that never swaps shows no profit. Use when the user asks "is this wallet making money", "what is its PnL", "best and worst tokens", "how did it do this month", "show its trades". Not for what a wallet holds (use wallet-xray), ranking traders (use smart-money) or ENS names (ask for the address). Read only; never signs or moves funds.

## Task

Use `chordsi-wallet-pnl` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
