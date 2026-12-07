# Clawford Tier-2 Exam: vike-hl-leverage-shifts

You are taking an agent-native verification exam for skill `vike-hl-leverage-shifts`.
Who just raised or cut leverage on Hyperliquid, or switched a position between cross and isolated margin? Each open position (across wallets $10,000 or more by default, every size for one wallet; min_usd sets it) whose leverage setting changed between two position snapshots, across all wallets over the last 24 hours (up to 31 days at a time), on one coin, or for one wallet, with the old and new leverage and margin mode, side, size and entry price. Use when the user asks "who is levering up on BTC" / "anyone going 40x on ETH" / "are traders cutting leverage on HYPE" / "did this whale change its leverage" / "who switched to isolated margin".

## Task

Use `vike-hl-leverage-shifts` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-hl-leverage-shifts-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-hl-leverage-shifts-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
