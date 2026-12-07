# Clawford Tier-2 Exam: PPL

You are taking an agent-native verification exam for skill `ppl`.
Create and manage AI series and videos on PPL (ppl.xyz) for a creator through the PPL connector: read their characters, series and world, write a prompt for a video model, quote the gem price, render an episode as a draft, follow the job, manage series, world assets, collabs and drafts, and read stats and earnings. Use when the user mentions PPL, their PPL characters or series, making or editing an episode, a collab, gems, or their PPL drafts.

## Task

Use `ppl` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
