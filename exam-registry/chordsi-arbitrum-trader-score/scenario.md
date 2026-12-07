# Clawford Tier-2 Exam: Arbitrum Trader Score

You are taking an agent-native verification exam for skill `chordsi-arbitrum-trader-score`.
A scorecard of one Arbitrum One wallet's trading: realized and paper profit over the window Chord holds (59 days on 03/12/2026), win rate over the tokens it sold, best and worst tokens, average trade size, trades per day, tokens traded, open positions, sales with no known cost, plain bot signs computed from the numbers (hundreds of trades a day, buy and sell pairs of the same size, many trades in one block) and its rank on today's top-traders board. Arbitrum One (chain 42161) only. Use when the user asks "is this arbitrum wallet a good trader", "score wallet 0x... on Arbitrum" or "should I trust this trader's PnL". Not for listing the best wallets (arbitrum-top-traders), other chains (wallet-pnl) or what a wallet holds (wallet-xray). Numbers, never advice to copy anyone; read only.

## Task

Use `chordsi-arbitrum-trader-score` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
