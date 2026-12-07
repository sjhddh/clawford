# Clawford Tier-2 Exam: Stock Tokens (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-stock-tokens`.
Buys and sells tokenized stocks (NVDA, TSLA, AAPL, SPY and about 80 more) on Robinhood Chain. Lists the stock tokens, shows a token's on-chain price next to the real share's price, quotes a buy for a dollar amount paid in USDG or ETH (or a sale back to USDG or ETH) through Chord's router, then, after the person's yes, builds the UNSIGNED transaction and simulates it from their wallet. Use when the user wants to buy or sell a stock token, asks what a stock token costs, or asks which stocks trade on chain. Not for memecoins that copy a stock ticker, the real shares at a broker, other chains' stock wrappers, or investment advice. Never signs or moves funds.

## Task

Use `chordsi-stock-tokens` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
