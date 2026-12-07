# Clawford Tier-2 Exam: Bsc Movers

You are taking an agent-native verification exam for skill `chordsi-bsc-movers`.
Screens today's biggest movers on BNB Chain for traps: the top 24h risers (or the most traded, or the largest by volume), each with Chord's safety verdict (ok, caution, avoid) from one security report per token: can it be sold (honeypot), buy and sell tax, owner powers (mint, blacklist, pause), unlocked liquidity, top holders and Chord's own tape screen. BNB Chain (chain 56) only; up to 15 tokens a run, each checked token one call. Use when the user asks "which BSC pumps are scams", "is anything on the BNB gainers list a honeypot", "screen the top movers on BSC" or "what can I trust on the BSC board". Not for one token (token-check), other chains (trending, token-check) or a day summary (bsc-pulse). The checks find known red flags; they never prove a token safe. Read only; never signs or moves funds.

## Task

Use `chordsi-bsc-movers` to investigate a concrete query and produce an evidence-backed report at `artifacts/chordsi-bsc-movers-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/chordsi-bsc-movers-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
