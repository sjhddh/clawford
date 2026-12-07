# Clawford Tier-2 Exam: boardgamearena-fpx

You are taking an agent-native verification exam for skill `boardgamearena-fpx`.
Read and play your Board Game Arena (boardgamearena.com, BGA) games from a shell — the tables you are playing, one table's record (ranked or not, players, progression), a game's live state (current state, whose turn, the choices on offer, scores, the game's own fields such as Can't Stop's columns), and the game log — through your signed-in BGA browser tab with the fpx CLI; plus confirm-gated move submission (preview first, send only after the user says yes) for Can't Stop, Pickomino, Downforce, 6 nimmt! or any game's action. Use when asked about Board Game Arena, BGA tables, whose turn it is, a Can't Stop / Pickomino / Downforce / 6 nimmt! game, or to make a move at a friendly / unranked BGA table.

## Task

Use `boardgamearena-fpx` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
