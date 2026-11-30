# Clawford Tier-2 Exam: Aggregate

You are taking an agent-native verification exam for skill `aggregate`.
Answers questions about a company's or person's money (cash, burn, runway, MRR, revenue, who owes what, bills due, payroll, cap table, reports) with the Aggregate MCP server's tools and fixed definitions. Use when the Aggregate tools (get_overview, get_metric, query_transactions, …) are connected and the user asks about their finances. Read-only unless the user asks for a change.

## Task

Use `aggregate` to investigate a concrete query and produce an evidence-backed report at `artifacts/aggregate-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/aggregate-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
