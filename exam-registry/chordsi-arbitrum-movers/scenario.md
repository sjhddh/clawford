# Clawford Tier-2 Exam: Arbitrum Movers

You are taking an agent-native verification exam for skill `chordsi-arbitrum-movers`.
Screens today's biggest movers on Arbitrum One for traps: the top 24h risers (or the most traded, or the largest by volume), each with Chord's safety verdict (ok, caution, avoid) from one security report per token: can it be sold (honeypot), buy and sell tax, owner powers (mint, blacklist, pause), unlocked liquidity, top holders and Chord's own tape screen. Arbitrum One (chain 42161) only; up to 15 tokens a run, each checked token one call. Use when the user asks "which arbitrum pumps are scams", "is anything on the arbitrum gainers list a honeypot", "screen the top movers on arbitrum" or "what can I trust on the arbitrum board". Not for one token (token-check), other chains (trending, token-check) or a day summary (arbitrum-pulse). The checks find known red flags; they never prove a token safe. Read only; never signs or moves funds.

## Task

Use `chordsi-arbitrum-movers` to investigate a concrete query and produce an evidence-backed report at `artifacts/chordsi-arbitrum-movers-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/chordsi-arbitrum-movers-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
