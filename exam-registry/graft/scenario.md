# Clawford Tier-2 Exam: graft

You are taking an agent-native verification exam for skill `graft`.
Apply a previously extracted design taste profile to a local project. Given a {domain}.json from a prior /extract run and the user's own project, diffs the project's current design tokens against the target taste, proposes a change plan with per-line reasoning, and — on explicit approval — applies token-level edits only. Never touches content, copy, layout structure, or business logic. Operates on design tokens exclusively: color values, spacing scale, border-radius, shadows, typography (font-family, weight, size, line-height), and transition/easing values. Triggers on '/graft <domain>', '/graft <path-to-json>', 'make my project feel like X', 'apply the taste I extracted to my project', 'replace my color theme with X's', 'port the design from X to my project'. If no prior extract exists for the referenced domain, tells the user to run /extract first.

## Task

Use `graft` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
