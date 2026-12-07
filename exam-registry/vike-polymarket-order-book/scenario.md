# Clawford Tier-2 Exam: vike-polymarket-order-book

You are taking an agent-native verification exam for skill `vike-polymarket-order-book`.
The order book of one Polymarket outcome - its bid and ask ladder up to 25 levels a side right now, or as it stood at any past moment since recording began on 2026-07-25, the spread and depth read from it, and how the best bid and ask moved through a day (every change to the book; best prices recorded since 2026-11-05), plus how much of that outcome was recorded and since when. Use when the user asks "what's the spread on this Polymarket market" / "how deep is the book on Yes" / "what did the order book look like at 3pm yesterday" / "how did the bid and ask move during the debate" / "is this outcome liquid enough to trade $10k".

## Task

Use `vike-polymarket-order-book` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-polymarket-order-book-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-polymarket-order-book-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
