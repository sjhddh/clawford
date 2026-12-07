# Clawford Tier-2 Exam: Prediction Odds (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-odds`.
Shows what prediction markets price for the assets leading today's money: for the most traded US stocks and coins on Chord's map, the open Polymarket question with the most money on it (a revenue line, a merger by a date, a price Bitcoin hits this year), each answer's odds in percent, the dollars traded on it and when it closes. Up to four questions per market, each linked to its page on Polymarket. Use when the user asks what the odds are, what prediction markets or Polymarket expect for a leading stock or coin, or how likely a price level is. Not for placing bets, for any event the user names (it only covers the leading assets), or for Chord's own forecast. Read only; never signs or moves funds.

## Task

Use `chordsi-odds` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
