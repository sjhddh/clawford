# Clawford Tier-2 Exam: Arbitrum Pulse

You are taking an agent-native verification exam for skill `chordsi-arbitrum-pulse`.
Arbitrum One's day in one answer, from Chord's own index of every DEX trade on Arbitrum: dollars traded, swaps and active wallets against the day before and the 7-day average, the venue race over 30 days (Uniswap v3, v4 and v2 against PancakeSwap, Camelot, SushiSwap and the unnamed forks, and whose share is rising or falling), the most traded tokens, the biggest risers and fallers among them, and the largest of the newest trades. Arbitrum One (chain 42161) only. Use when the user asks "how is Arbitrum today", "what is happening on Arbitrum", "is Uniswap losing share on Arbitrum", "Arbitrum volume vs yesterday" or wants an Arbitrum brief. Not for other chains (chain-overview), one token (token-stats), safety checks (arbitrum-movers) or the big trades of the last minutes (arbitrum-big-trades). Read only; never signs or moves funds.

## Task

Use `chordsi-arbitrum-pulse` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
