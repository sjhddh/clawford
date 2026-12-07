# Clawford Tier-2 Exam: architecture-diff

You are taking an agent-native verification exam for skill `architecture-diff`.
Compare before and after architecture design snapshots for changed trust boundaries, dependencies, assumptions, control decisions and protocol requirements. Use for design change reviews. Route source implementation diffs and infrastructure-as-code diffs to their owning audit plugins.

## Task

Use `architecture-diff` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
