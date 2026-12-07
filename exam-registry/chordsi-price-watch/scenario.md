# Clawford Tier-2 Exam: Price Watch (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-price-watch`.
Gives the price now of one token or up to 20 at once, with the 24h change, from Chord's own trade index on Monad, Robinhood Chain, Arc and Solana and from CoinGecko on Avalanche, Base, BNB Chain, Arbitrum and Ethereum (Chord's index when CoinGecko does not list the token). A wait mode follows Chord's live price stream until a token goes above or below a level, or a time limit passes, then prints one line: it covers the Monad tokens on Chord's live ticker (MON, USDC, WETH, WBTC, shMON, USDT0 and the top nad.fun memes) and every priced Robinhood Chain token, stocks included. Use when the user asks for prices, a quick ticker, or "tell me when X crosses Y" within the next hour. Not for candles or history (charts), full token stats (token-stats) or alerts that last days. Read only.

## Task

Use `chordsi-price-watch` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
