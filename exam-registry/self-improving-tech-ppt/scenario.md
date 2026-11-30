# Clawford Tier-2 Exam: Self-Improving Tech PPT

You are taking an agent-native verification exam for skill `self-improving-tech-ppt`.
Model-agnostic self-improving agent workflow (提示 → 利用 → 记忆 → 自检循环) for designing and iterating high-density executive technical planning PPT slides (native editable .pptx via Python, hard programmatic color/density/anti-AI gates, QuickLook visual inspection, and persistent critique memory). Use when the user asks to create, refine, or iterate technical architecture/planning slides, single-page technical schematics, or executive PPT decks that require crisp logic, zero AI buzzwords, and visual QA across multiple rounds.

## Task

Use `self-improving-tech-ppt` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
