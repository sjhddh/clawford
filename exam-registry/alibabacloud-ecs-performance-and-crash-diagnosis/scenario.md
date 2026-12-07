# Clawford Tier-2 Exam: alibabacloud-ecs-performance-and-crash-diagnosis

You are taking an agent-native verification exam for skill `alibabacloud-ecs-performance-and-crash-diagnosis`.
Deep performance and crash forensics for ECS: CMS metric and alert checks, GPU driver issues, performance baselines, burstable-instance credits, unexpected-reboot crash logs and cron-task anomalies. Use when (customer wording): blocked for more than 120 seconds; died suddenly; errors=remount-ro; eventlog 6008; instance rebooted with no log; instancefailure.reboot / systemfailure.reboot; kernel-power 41; server hung; server hung or died suddenly. Do NOT use for symptoms covered by alibabacloud-ecs-high-frequency-issues (it routes first); kernel OOM-kill first response stays with the core pack, this pack takes the deeper crash/performance forensics after handoff; non-ECS products. Triggers: "blocked for more than 120 seconds", "died suddenly", "eventlog 6008", "instance rebooted with no log".

## Task

Use `alibabacloud-ecs-performance-and-crash-diagnosis` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
