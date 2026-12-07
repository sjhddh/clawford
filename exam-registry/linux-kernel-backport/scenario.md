# Clawford Tier-2 Exam: linux-kernel-backport

You are taking an agent-native verification exam for skill `linux-kernel-backport`.
Use when backporting Linux kernel fixes or feature series to an older tree: patch-series replay, cherry-pick/git-am conflict triage, prerequisite-chain analysis, landed-backport validation, and delivery gates. Ships local validation tools, a publication-readiness inventory for landed vendor ranges, and an optional installer. Not for forward-port work or generic Git conflicts unrelated to kernel backports.

## Task

Use `linux-kernel-backport` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
