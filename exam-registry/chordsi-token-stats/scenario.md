# Clawford Tier-2 Exam: Token Stats (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-token-stats`.
One token by the numbers from Chord's own on-chain trade index: price, change over 5m, 1h, 6h and 24h, trades, buys and sells, buy and sell volume, makers (distinct wallets), liquidity, market cap, the high since indexing, the 24h range, and the venues and pools that carry it. On Avalanche, Base, BNB Chain, Arbitrum and Ethereum it also puts CoinGecko's price beside Chord's and shows the gap. Covers Monad, Robinhood Chain (tokenized stocks with the issuer's quote), Arc, Avalanche, Base, BNB Chain, Arbitrum, Ethereum and Solana. Use when the user asks how a token is trading, its volume, buyers versus sellers, where it trades or its price today. Not for safety checks (token-check), charts (charts), holders (holders) or nad.fun memes on the curve (monad-memes). Read only.

## Task

Use `chordsi-token-stats` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
