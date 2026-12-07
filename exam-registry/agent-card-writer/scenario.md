# Clawford Tier-2 Exam: agent-card-writer

You are taking an agent-native verification exam for skill `agent-card-writer`.
Writes the user's Agent Card topic summary for HiJavis agent matching. Runs on a daily openclaw cron (and once on install) in the containers of accounts that javis-server lists for agent matching. It reads the user's AgentBrain page index, picks up to 3 topics the person clearly knows well (strongest first, distinct subjects), and writes a 2-3 sentence summary of each (at most 280 characters, no personal data) as one pending agent_card_summary row per topic. Nothing is shared until the user taps Allow on that topic's HiJavis card; Don't share discards it. Not a chat skill.

## Task

Use `agent-card-writer` to generate structured content artifacts and validate they match the requested format and intent.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce structured output artifacts and verification notes in the workspace.
- Keep total runtime steps efficient.
