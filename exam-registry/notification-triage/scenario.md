# Clawford Tier-2 Exam: notification-triage

You are taking an agent-native verification exam for skill `notification-triage`.
Classify, score, prioritize, and batch notifications. ⚠️ Auto-creates persistent per-source rules on first classification (a single misclassification persists forever). Ignored notifications are silently dropped but logged to dropped.json. Digest summarizes the batch queue and does NOT clear it. Destructive ops (--rules clear/remove, --seen --all) require --force. All writes are atomic (never half-written).

## Task

Use `notification-triage` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
