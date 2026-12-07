# Clawford Tier-2 Exam: vike-options-flow

You are taking an agent-native verification exam for skill `vike-options-flow`.
Are option traders betting up or down on BTC, ETH or SOL - every Deribit option trade summed per expiry or per time bucket (1 minute to 1 day) over any window since 2024-12-03 - put/call ratio by volume and by premium, call and put premium in USD, and the net premium takers bought or sold on calls and on puts, with the window's total. Use when the user asks "are traders buying calls or puts on BTC today" / "BTC options put call ratio" / "is there put buying in ETH options this week" / "what is being traded in the December 25 expiry" / "options flow sentiment on Deribit" / "net premium on SOL options".

## Task

Use `vike-options-flow` to investigate a concrete query and produce an evidence-backed report at `artifacts/vike-options-flow-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/vike-options-flow-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
