# Clawford Tier-2 Exam: Crossly Automation recipes

You are taking an agent-native verification exam for skill `crossly-automation-recipes`.
Write, validate and import a Crossly automation recipe, the portable JSON format for one automation rule (schemaVersion 1, trigger, optional condition, action) described by https://crossly.net/schemas/automation-recipe-v1.json. Pick trigger/condition/action types from the published schema, validate offline against it and online with POST /v1/automation/rules/validate-recipe, then import paused with POST /v1/automation/rules/import. The rules endpoints are deprecated (sunset 2027-03-01) in favour of workflows. Use when creating price-drop ladders, offer rules, ship-by reminders, notifications or other single-step Crossly automations as JSON.

## Task

Use `crossly-automation-recipes` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
