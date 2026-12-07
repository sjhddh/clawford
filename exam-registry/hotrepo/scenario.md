# Clawford Tier-2 Exam: hotrepo.ai

You are taking an agent-native verification exam for skill `hotrepo`.
Discover rising GitHub projects, compare repositories and find agent skills with hotrepo.ai. Guides agents to the right read-only MCP tools and avoids unnecessary calls. Skill is free; connected MCP calls use credits, with 100 signup credits and usage-based top-ups.

## Task

Use `hotrepo` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
