# Clawford Tier-2 Exam: Mistake Proof

You are taking an agent-native verification exam for skill `skillet-mistake-proof`.
Use when agents keep repeating the same mistake in a repository, the operator keeps correcting the same thing, or the user asks to "make this mistake impossible", "stop agents doing X", "harden the repo against agent errors", or audit which CLAUDE.md or AGENTS.md rules anything actually enforces. (formerly eighty-six)

## Task

Use `skillet-mistake-proof` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
