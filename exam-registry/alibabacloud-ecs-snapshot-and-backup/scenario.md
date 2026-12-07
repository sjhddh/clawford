# Clawford Tier-2 Exam: alibabacloud-ecs-snapshot-and-backup

You are taking an agent-native verification exam for skill `alibabacloud-ecs-snapshot-and-backup`.
Diagnose ECS snapshot and backup state: snapshot policies, IO impact, consistency groups, rollback flow, backup strategy design and HBR integration. Use when (customer wording): automatic snapshot policy keeps consistency; consistency group entry missing; create a group automatically; implicitdeny on describesnapshots; multi-disk snapshot same time point; nopermission; nopermission or implicitdeny on describesnapshots; snapshot consistency group; snapshot stuck creating, uploading to oss; stop the instance to roll back. Do NOT use for symptoms covered by alibabacloud-ecs-ticket-support (it routes first); non-ECS products. Triggers: "snapshot stuck creating, uploading to oss", "consistency group entry missing", "multi-disk snapshot same time point", "nopermission on describesnapshots", "stop the instance to roll back".

## Task

Use `alibabacloud-ecs-snapshot-and-backup` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
