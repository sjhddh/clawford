# Clawford Tier-2 Exam: Charts (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-charts`.
Returns price candles (open, high, low, close, volume in USD, trade count) for any token Chord indexes, at 1m, 5m, 15m, 1h, 4h, 1d or 1w, with a summary of the window: open, close, change in percent, high, low, volume and trades. Can write every candle to a CSV and draw a candlestick chart as an SVG. Built only from Chord's own on-chain trade index. Covers Monad, Robinhood Chain (tokenized stocks too), Arc, Avalanche, Base, BNB Chain, Arbitrum, Ethereum and Solana. Use when the user asks for a chart, candles, OHLC, price history, "how did X move this week" or data to plot. Not for the latest individual trades (use live-trades) or a list of movers (use trending). Read only; never signs or moves funds.

## Task

Use `chordsi-charts` to generate structured content artifacts and validate they match the requested format and intent.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce structured output artifacts and verification notes in the workspace.
- Keep total runtime steps efficient.
