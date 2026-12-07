# Clawford Tier-2 Exam: alibabacloud-ecs-disk-space-and-mount

You are taking an agent-native verification exam for skill `alibabacloud-ecs-disk-space-and-mount`.
Resolve ECS disk space and mount problems: capacity cleanup, disk init, local-disk risk, RAID/LVM layout, shared-disk mounting. Use when (customer wording): cannot write to disk; data disk capacity exhausted; disk is full; file count limit reached; inode exhausted; system disk out of space; too many small files; a data disk is not mounted after a reset; a new data disk is not visible in the os. Do NOT use for symptoms covered by alibabacloud-ecs-high-frequency-issues (it routes first); kernel disk-full error first response stays with the core pack, this pack takes the deeper capacity/init/mount work after handoff; non-ECS products. Triggers: "cannot write to disk", "disk is full", "inode exhausted", "a new data disk is not visible in the os".

## Task

Use `alibabacloud-ecs-disk-space-and-mount` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
