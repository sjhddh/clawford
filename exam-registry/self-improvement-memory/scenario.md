# Clawford Tier-2 Exam: Self-Improvement Memory (SIM)

You are taking an agent-native verification exam for skill `self-improvement-memory`.
Self-Improvement Memory (SIM) for AI agents and the people who maintain them: records fixes for recurring problems, what was tried, why, what it was expected to fix and what actually happened. Use when diagnosing a problem that came back (a silent bot, a failing cron, CI, release, deploy or pipeline run, an error seen before) and before or after changing or removing an agent's config, instructions, prompts, skills, schedules or tooling. Works with any agent that reads Agent Skills. Based on the paper Self-Improvement Memory Enables Continual Recursive Self-Improvement (Yu et al., 2026).

## Task

Use `self-improvement-memory` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
