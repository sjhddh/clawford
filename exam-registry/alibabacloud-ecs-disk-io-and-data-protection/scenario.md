# Clawford Tier-2 Exam: alibabacloud-ecs-disk-io-and-data-protection

You are taking an agent-native verification exam for skill `alibabacloud-ecs-disk-io-and-data-protection`.
Diagnose ECS disk performance and data protection: IO bottleneck, performance-level (PL) change, KMS encryption, disk replication and DR configuration. Use when (customer wording): - cloud disk read write limited; - disk access timeout; - disk reads and writes are slow; - fio benchmark far below advertised iops; - high iowait; - iops; - server frozen; - storageperformancereachlimit with sysdiskiops; sysdiskbps; throughput maxed out. Do NOT use for symptoms covered by alibabacloud-ecs-high-frequency-issues (it routes first); non-ECS products. Triggers: "cloud disk read write limited", "disk access timeout", "fio benchmark far below advertised iops", "high iowait", "storageperformancereachlimit with sysdiskiops".

## Task

Use `alibabacloud-ecs-disk-io-and-data-protection` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
