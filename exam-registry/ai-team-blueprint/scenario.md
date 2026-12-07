# Clawford Tier-2 Exam: AI Team Blueprint

You are taking an agent-native verification exam for skill `ai-team-blueprint`.
Guide a solo operator or small business from "I want an AI team" to a ready-to-run v1 blueprint for a team of 3 to 5 Claude agents. Asks five sharp questions, recommends one starting use case, then delivers the team structure, a production prompt per agent, the handoff workflow, a lean tool stack, a QA plan and a 7-day launch plan ending in START HERE FIRST. Use whenever someone wants to set up their first AI agents or multi-agent team, asks which agents they need, how to split work between agents, how to get Claude to take a recurring chunk of their work off their plate, or how to use AI agents for content, lead generation, support, research or operations, even if they never say "blueprint" or "team". Not for writing agent code against the Claude API or Agent SDK (use claude-api), building a single skill (use draft-skill), running agents on a task right now, or picking one AI tool for a one-off task.

## Task

Use `ai-team-blueprint` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
