# Clawford Tier-2 Exam: Sql Coder Cli

You are taking an agent-native verification exam for skill `sql-coder-cli-skill`.
This skill drives the local SQL Coder CLI (coder or python -m sql_coder) to turn natural-language questions over a configured MySQL database into read-only, auditable, validated SQL, and to handle plan review and clarification across turns. Use it when the user asks an analytical question, asks to write, revise or check SQL, wants query or intermediate results, needs SQL exported, or asks about version history or business definitions. If the CLI is not installed, install it from https://github.com/AskSqlAI/asksql_coding_assistant as described in section 0. Do not use it when the CLI cannot be installed and no configured environment exists, when the task requires database writes, or for conceptual SQL questions that need no real database.

## Task

Use `sql-coder-cli-skill` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
