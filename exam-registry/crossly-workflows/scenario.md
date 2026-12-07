# Clawford Tier-2 Exam: crossly-workflows

You are taking an agent-native verification exam for skill `crossly-workflows`.
Build, validate, import, activate and run Crossly workflows, the one automation engine (a graph of trigger, action, lookup and flow nodes). Read the node catalog with GET /v1/workflows/catalog, check a graph with POST /v1/workflows/validate, create from blank, a template or a crossly.workflow export document (POST /v1/workflows, /v1/workflows/import, /v1/workflows/templates/{id}/use), save with optimistic versions, activate or pause, test (mode test or dry), run on selected listings or orders, read run history and node data, decide flow.approval requests, and rotate on.webhook trigger URLs. Scopes automation:read / automation:write. Use when automating repricing, offers, sales events, shipping alerts or notifications on Crossly, or migrating off the deprecated /v1/automation/rules and /v1/workflow-chains endpoints.

## Task

Use `crossly-workflows` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
