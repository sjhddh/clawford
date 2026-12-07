# Clawford Tier-2 Exam: PG1 Preflight

You are taking an agent-native verification exam for skill `pg1-preflight`.
One call before your agent opens a link, installs a package, pays a wallet or trusts another agent. PG1 runs the relevant checks (phishing lists, domain age, package look-alikes and vulnerabilities, sanctions, wallet age) and returns one decision: no_flags, flagged or unknown.

## Task

Use `pg1-preflight` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
