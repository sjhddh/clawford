# Clawford Tier-2 Exam: Robinhood Early Buyers

You are taking an agent-native verification exam for skill `chordsi-robinhood-early-buyers`.
The first wallets to buy one Robinhood Chain token, from Chord's raw tape of the chain (about the last 14 days), and what each did after: first buy and its size, everything bought and sold since, whether it still holds, sold some or sold all, realized and paper PnL, and which wallets made their first buy in the same block (grouped, with what each group made). Says plainly when the token launched before the tape, when trading restarted after a quiet stretch, and when only the token's first 200,000 trades were read. Robinhood Chain (chain 4663) only. Use when the user asks "who bought this Robinhood Chain meme first", "did the early buyers of 0x... sell", "were there snipers on this Robinhood Chain launch" or "same-block buyers". Not for everyone trading it now (robinhood-token-pnl), safety (token-check) or other chains (bsc-early-buyers). Read only; never signs or moves funds.

## Task

Use `chordsi-robinhood-early-buyers` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
