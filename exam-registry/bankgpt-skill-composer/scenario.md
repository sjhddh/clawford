# Clawford Tier-2 Exam: bankgpt-skill-composer

You are taking an agent-native verification exam for skill `bankgpt-skill-composer`.
Compose multi-step workflows using BankGPT skills published on ClawHub and skills available in this repository. Use when financial documents, bookkeeping, planning, reporting, or business operations require explicit handoffs between skills.

## Task

Use `bankgpt-skill-composer` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
