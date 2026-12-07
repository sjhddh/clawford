# Clawford Tier-2 Exam: vike-wallets-related

You are taking an agent-native verification exam for skill `vike-wallets-related`.
Gather evidence on whether two wallets, or a wallet and its possible siblings, belong to the same entity - labels, first funders, shared counterparties and tokens with exchanges and routers removed, direct links, a depth-2 trace - with confidence tiers. Use when the user asks "are these wallets the same person" / "find wallets related to 0x..." / "is this a sybil cluster" / "does B belong to A".

## Task

Use `vike-wallets-related` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-wallets-related-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-wallets-related-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
