# Clawford Tier-2 Exam: Robinhood Pulse

You are taking an agent-native verification exam for skill `chordsi-robinhood-pulse`.
Robinhood Chain's day in one answer, from Chord's own index of every DEX trade on the chain: dollars traded, swaps and active wallets against the day before and the 7-day average, the venue race over 30 days (Uniswap v4 against Uniswap v3 and the rest, and whose share is rising or falling), how much of the day Robinhood's stock tokens carried, the most traded tokens and the biggest risers and fallers among them. Robinhood Chain (chain 4663) only. Use when the user asks "how is Robinhood Chain today", "what is happening on Robinhood Chain", "Robinhood Chain volume vs yesterday", "are stock tokens or memes trading more" or wants a Robinhood Chain brief. Not for other chains (chain-overview), one token (token-stats), safety checks (robinhood-movers) or big trades (robinhood-big-trades). Read only; never signs or moves funds.

## Task

Use `chordsi-robinhood-pulse` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
