# Clawford Tier-2 Exam: vike-perp-spread-history

You are taking an agent-native verification exam for skill `vike-perp-spread-history`.
How the price gap between two exchanges moved over time for one coin - perp against perp or spot against perp on any two venues, per hour, 4 hours or day since 2026-05-30, in basis points (open, close, average and the bounds of the extremes), with how many minutes each leg was priced and each leg's bid-ask width; plus the gap between its cheapest and dearest venue right now. Use when the user asks "how has the BTC gap between Binance and OKX moved this week" / "does Bybit spot trade above the Hyperliquid perp" / "is this cross-exchange spread persistent or a one-off" / "average SOL spread Binance vs Bybit last month" / "where is ETH cheapest right now".

## Task

Use `vike-perp-spread-history` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
