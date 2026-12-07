# Clawford Tier-2 Exam: Robinhood Trader Score

You are taking an agent-native verification exam for skill `chordsi-robinhood-trader-score`.
A scorecard of one Robinhood Chain wallet's trading: realized and paper profit over every swap Chord holds for it on the chain, win rate over the tokens it sold, best and worst tokens, open positions, tokens that arrived by transfer or left with no sale, positions over 1,000x their cost, a check of its best token on Chord's scam screen, plain bot signs from the address (contract, transactions sent, swaps it never sent) and its rank on today's top-traders board. Robinhood Chain (chain 4663) only. Use when the user asks "is this Robinhood Chain wallet a good trader", "score wallet 0x... on Robinhood Chain" or "should I trust this trader's PnL". Not for listing the best wallets (robinhood-top-traders), other chains (bsc-trader-score, wallet-pnl) or what a wallet holds (wallet-xray). Numbers, never advice to copy anyone; read only.

## Task

Use `chordsi-robinhood-trader-score` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
