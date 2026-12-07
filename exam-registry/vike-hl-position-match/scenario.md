# Clawford Tier-2 Exam: vike-hl-position-match

You are taking an agent-native verification exam for skill `vike-hl-position-match`.
Reverse-lookup a Hyperliquid open position from share-card details (coin + side + leverage + entry price). Use when the user pastes or describes a HL share card and asks "whose card is this?", "find this trader", or "who has a 25x ETH long open at $3,200?". Returns matching wallet(s) ranked by entry-price proximity.

## Task

Use `vike-hl-position-match` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-hl-position-match-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-hl-position-match-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
