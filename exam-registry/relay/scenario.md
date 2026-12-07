# Clawford Tier-2 Exam: relay

You are taking an agent-native verification exam for skill `relay`.
Use when one QA/dev engineer runs the whole dev+test lifecycle with a team of AI assistants: a supervisor dispatches, specialists each own one external write channel, and parallel helpers scale out — covering requirement → cases → review → data → execution → report → defects → notify → release. Before delivery a scoring gate checks the flow was followed and re-runs until it passes (default 80). Model-agnostic. (中文文档见 https://innonestx.github.io/relay/ 的语言切换。)

## Task

Use `relay` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
