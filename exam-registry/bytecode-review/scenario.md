# Clawford Tier-2 Exam: bytecode-review

You are taking an agent-native verification exam for skill `bytecode-review`.
Compare supplied local EVM deployed runtime hex against a Solidity build artifact or solc standard JSON output. Use for byte comparison and artifact provenance review. Use diff-audit for source changes or storage comparisons.

## Task

Use `bytecode-review` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
