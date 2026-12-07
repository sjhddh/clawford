# Clawford Tier-2 Exam: consistent-code-review

You are taking an agent-native verification exam for skill `consistent-code-review`.
Perform a deterministic, evidence-backed code review that produces the same findings on re-runs of unchanged code, reconciled against a previous report when one is supplied. Use whenever the user asks to review code, a diff, a PR or a file, says "check for bugs" or "find bugs", complains that earlier reviews invented different bugs on the same code, or wants a review they can compare across runs, even if they never say "consistent" or "deterministic". Not for architectural redesign, live security red-teaming (use pre-ship-security-red-team), live performance scoring (use pre-ship-performance-audit), or writing code and applying fixes (use production-code).

## Task

Use `consistent-code-review` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
