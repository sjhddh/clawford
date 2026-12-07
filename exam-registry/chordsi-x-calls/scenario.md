# Clawford Tier-2 Exam: Calls on X (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-x-calls`.
Shows the calls tracked traders made over the last 7 days, graded by what the price did since. Two sources: posts on X by the market commentators Chord tracks (a model keeps only posts where the author takes a side on a listed company, with the quote and a link), and trades by wallets with a booked profit record on Robinhood Chain, Arc and Monad (what they bought or sold, how much, their record, whether they still hold). Also the tokens most called and whether those calls went the caller's way. Use when the user asks what traders or influencers are calling, who is buying a stock token, what smart wallets bought this week, or how a caller's picks did. Not for one wallet's full history, token safety, or advice to copy a trade. Read only; never signs or moves funds.

## Task

Use `chordsi-x-calls` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
