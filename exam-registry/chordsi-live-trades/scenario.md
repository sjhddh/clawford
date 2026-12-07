# Clawford Tier-2 Exam: Live Trades (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-live-trades`.
Shows the latest trades of a token, newest first: time, buy or sell, size in USD, amount, price, the wallet that traded, the venue and the transaction. Filters by side and minimum size. On Avalanche, Base, BNB Chain, Arbitrum and Ethereum it can also show the newest prints across the whole chain. Covers Monad, Robinhood Chain, Arc, Avalanche, Base, BNB Chain, Arbitrum, Ethereum and Solana, from Chord's own trade tape. Use when the user asks "who is buying this", "show the latest trades", "any big sells on X", "what is trading right now" or for the wallets behind a move. Not for candles or price history (use charts) or a wallet's own history (use wallet-xray). Read only; never signs or moves funds.

## Task

Use `chordsi-live-trades` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
