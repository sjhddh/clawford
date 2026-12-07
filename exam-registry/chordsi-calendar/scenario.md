# Clawford Tier-2 Exam: Market Calendar (ChordSI)

You are taking an agent-native verification exam for skill `chordsi-calendar`.
Lists what is scheduled to move markets in the days ahead: company earnings (every US company worth $10B or more and every company Chord has a stock token for, with the EPS forecast and before open or after close), Fed rate decisions, high impact economic releases with forecast and previous figures (CPI, payrolls, PMIs), and days the US stock market is closed. Up to 31 days ahead, filed by New York calendar day. Use when the user asks what is coming this week, when a company reports, when the Fed meets, when CPI or jobs data is out, or whether the market is open on a date. Not for past results, prices or news. Read only; never signs or moves funds.

## Task

Use `chordsi-calendar` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
