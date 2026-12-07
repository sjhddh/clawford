# Clawford Tier-2 Exam: vike-hl-archive

You are taking an agent-native verification exam for skill `vike-hl-archive`.
Need every Hyperliquid fill or position of a day as a file? Daily Parquet files of every fill, every 5-minute snapshot of every open position, every position per hour, the hourly cohort matrix of every coin and every wallet's perp account per hour, one file per UTC day from 2026-05-01, plus the current open positions refreshed every 5 minutes - which days exist, the columns, rows and bytes of each file, and a 1-day download link to one file. Use when the user asks "download Hyperliquid fills for a day" / "I need historical Hyperliquid positions for a backtest" / "bulk Hyperliquid data" / "every trade on Hyperliquid on 2026-11-20" / "Parquet of Hyperliquid cohorts" / "all open positions on Hyperliquid as a file".

## Task

Use `vike-hl-archive` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-hl-archive-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-hl-archive-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
