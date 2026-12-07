# Clawford Tier-2 Exam: 来财·存档与到期

You are taking an agent-native verification exam for skill `money-state`.
Keep business decisions across sessions. save: checkpoint the conclusions the user confirmed (and only those) to ~/.smtm/sessions/<project>/. restore: show the last saved state in a new session and stop — never runs anything by itself. report: merge all saved snapshots into one dated, shareable report. due: list commitments whose review date has arrived and ask only whether each condition was met. Triggered by: 'save this', 'checkpoint', 'lock it in', 'continue from last time', 'where did we leave off', 'resume', 'make me a report', 'what's due', '保存', '存档', '接着上次', '续上', '出报告', '到期了吗'.

## Task

Use `money-state` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
