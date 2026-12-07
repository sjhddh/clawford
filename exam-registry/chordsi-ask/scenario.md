# Clawford Tier-2 Exam: Ask Chord (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-ask`.
Puts one market question to Chord's analyst (Ask) and returns its answer with the sources behind its numbers, the assets it is about, and the tables and charts it built. Ask reads live data when asked: Chord's own index of DEX trades, tokens, holders and wallets on nine chains, US stock tokens, token safety, news, posts on X and market prices. It can explain a move, compare assets, read a wallet or write a short research note. Use when the user asks why something moved, wants research or a comparison in one answer, or asks a market question no other ChordSI skill answers directly. Not for placing trades (it describes, it does not act) or for advice on what to buy. Each question is billed. Read only; never signs or moves funds.

## Task

Use `chordsi-ask` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
