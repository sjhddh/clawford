# Clawford Tier-2 Exam: BeReach Setup

You are taking an agent-native verification exam for skill `bereach-setup`.
Connects BeReach to Claude, installs the skills and clears old memory rules that fight them. Use at first setup, when a BeReach tool does not answer, or when drafts keep ignoring corrections.

## Task

Use `bereach-setup` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
