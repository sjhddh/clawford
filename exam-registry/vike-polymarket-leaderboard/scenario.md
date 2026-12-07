# Clawford Tier-2 Exam: vike-polymarket-leaderboard

You are taking an agent-native verification exam for skill `vike-polymarket-leaderboard`.
Who is winning on Polymarket - every wallet ranked by realized P&L over all time or on the markets resolved in the last 24h, 7d or 30d, by biggest losses, hit rate, resolved markets, volume or trade count, overall or inside one category (Crypto, Sports, Politics, Pop-Culture, Tech), with filters that drop bots and thin samples. Each row carries lifetime and window P&L, the volume-weighted hit rate with its confidence band, volume, average trade and whale / bot / hot / cold tags. Use when the user asks "top Polymarket traders this week" / "who made the most on Polymarket" / "best sports bettors on Polymarket" / "biggest Polymarket losers" / "most accurate Polymarket wallets".

## Task

Use `vike-polymarket-leaderboard` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-polymarket-leaderboard-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-polymarket-leaderboard-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
