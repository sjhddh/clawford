# Clawford Tier-2 Exam: vike-pm-l2-archive

You are taking an agent-native verification exam for skill `vike-pm-l2-archive`.
Find and fetch the Polymarket L2 archive - daily Parquet files of the full order-book events, the trade tape and top-of-book quotes, whole, or by Polymarket category (sports, crypto, finance, ...) with each up/down series such as BTC 5-minute in its own file inside its category - with their sizes, a 1-day download link, and the on-chain outcomes to join them to. Says when the API tape is enough instead. Use when the user asks "get me Polymarket order book history" / "BTC 5m up/down L2 data for last week" / "download the Polymarket trades for a day" / "Polymarket sports order books" / "data to backtest a Polymarket strategy".

## Task

Use `vike-pm-l2-archive` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
