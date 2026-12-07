# Clawford Tier-2 Exam: vike

You are taking an agent-native verification exam for skill `vike`.
Use this skill whenever the user asks any question about on-chain crypto data, wallet behavior, token transfers, smart money, CEX perpetual futures, Hyperliquid perps, prediction markets (Polymarket, Predict.fun), ENS, or on-chain flows — and live data from vike.io would improve the answer. This includes questions like "who is buying X token", "what is wallet 0x... doing", "top wallets by PnL", "funding rate spread across Binance/Bybit/OKX", "largest HL perp traders this week", "who is winning on Polymarket", "what is the ENS name of this address", "label this wallet", "trace this transfer", "top tokens by smart-money inflow". It is also the entry point that decides which vike-* skill answers a question (tokens, wallets, labels, perps, Hyperliquid, Polymarket, Predict.fun, candles, alerts). Always use this skill proactively when the user's query could benefit from real-time or historical on-chain data — don't wait for the user to explicitly ask to "use vike". If the user asks a general on-chain question that requires synthesis across wallets/tokens/venues, route to vike first.

## Task

Use `vike` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
