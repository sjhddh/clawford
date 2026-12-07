# Clawford Tier-2 Exam: BSC Winning Tokens (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-bsc-winning-tokens`.
Where traders made, and lost, the most money on BNB Chain in the last 24 hours: the tokens whose traders took out the most cash and the ones where they lost most, each with its traders, the share of them in profit, realized and paper dollars and volume. Flags the rows that mislead at a glance (a few wallets took the profit, no trustworthy price, paper gains bigger than the day's trading) and reads the flagged winners in detail to show who won. BNB Chain (chain 56) only. Use when the user asks "which BSC tokens made traders money today", "where are traders losing on BNB Chain" or "most profitable tokens to have traded today". Not for ranking wallets (bsc-top-traders), one token in full (bsc-token-pnl), one wallet (bsc-trader-score) or safety (bsc-movers). A record of what happened, not a tip; read only.

## Task

Use `chordsi-bsc-winning-tokens` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
