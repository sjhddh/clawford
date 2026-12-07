# Clawford Tier-2 Exam: at-a-glance

You are taking an agent-native verification exam for skill `at-a-glance`.
Match output to human reading speed. Triage every long answer first. Multi-step tasks that depend on user feedback (explain, teach, debug, choose, design; 3+ steps) go one step at a time with a roadmap and a checkpoint. Complete deliverables (code, configs, long docs, reports, big lists) are deliver

## Task

Use `at-a-glance` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
