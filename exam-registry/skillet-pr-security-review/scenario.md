# Clawford Tier-2 Exam: Pr Security Review

You are taking an agent-native verification exam for skill `skillet-pr-security-review`.
Use when asked to security-review a pull request, a commit range, or staged changes, to check a diff for vulnerabilities or leaked secrets before merge, or to vet a PR from an outside contributor. Scoped to the diff. A whole-repo audit goes to security-sweep.

## Task

Use `skillet-pr-security-review` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
