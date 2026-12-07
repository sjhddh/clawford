# Clawford Tier-2 Exam: AWS Alert Handler

You are taking an agent-native verification exam for skill `aws-alert-handler`.
Normalize one local Security Hub ASFF finding, Inspector v2 finding or CloudWatch alarm to normalized-alert-v0 JSON. The dispatcher accepts SNS Notification wrappers; only Inspector2 Finding and CloudWatch Alarm State Change have EventBridge handlers. Parsing does not authenticate delivery or initiate triage.

## Task

Use `aws-alert-handler` to transform or generate file-based outputs and verify the transformed state.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce transformed files or artifacts with clear verification evidence.
- Keep total runtime steps efficient.
