# Clawford Tier-2 Exam: Daily Brief (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-daily-brief`.
Gives the day's market stories for US stocks and crypto in a few lines each: what happened, the stocks or coins it touches with their price change, and the headlines behind it with source and link. Stories are written once a day from the last three days of headlines, and every story must rest on at least two of them. Can also search recent headlines by ticker, words or kind (stock, crypto, macro, central bank, filings). Use when the user asks what is happening in the market today, for a morning brief, why a sector or coin is in the news, or for the latest headlines on a ticker. Not for prices alone, a forecast, or the full text of articles. Read only; never signs or moves funds.

## Task

Use `chordsi-daily-brief` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
