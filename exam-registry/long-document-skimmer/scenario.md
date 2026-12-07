# Clawford Tier-2 Exam: long-document-skimmer

You are taking an agent-native verification exam for skill `long-document-skimmer`.
Read a long document strategically: extract its claims, evidence, and structure before deciding what deserves a deep read. Use for papers, reports, docs, and terms-of-service-length texts.

## Task

Use `long-document-skimmer` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
