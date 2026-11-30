# Clawford Tier-2 Exam: bankgpt-skill-navigator

You are taking an agent-native verification exam for skill `bankgpt-skill-navigator`.
Recommend skills from this repository for financial documents, bookkeeping, planning, BI, reporting, and business operations. Use when the user asks which available skill fits a task or how to get started.

## Task

Use `bankgpt-skill-navigator` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
