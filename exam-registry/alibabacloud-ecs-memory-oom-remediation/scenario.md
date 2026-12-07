# Clawford Tier-2 Exam: alibabacloud-ecs-memory-oom-remediation

You are taking an agent-native verification exam for skill `alibabacloud-ecs-memory-oom-remediation`.
Diagnose and relieve ECS Linux memory pressure: OOM kills, hangs/freezes on a small spec (2 vCPU 2 GiB) deploying software or AI agents, swap-induced IOPS, SSH login failure, which process used memory. Use when (customer wording): out of memory; the OOM killer killed my process; my instance hangs; 2C2G runs out of memory deploying Docker; disk IOPS is maxed out; I cannot SSH into my ECS instance; can I add swap to a small ECS instance. Load even for plan-only requests; give the plan without executing. Cloud reads are Describe-class only; Swap changes only after the customer confirms that exact change this turn, else guided. No reboot or spec change. Do NOT use for: Windows or non-ECS resources, CPU saturation without memory evidence, deep heap-leak analysis. Triggers: "out of memory", "the OOM killer killed my process", "disk IOPS is maxed out", "I cannot SSH into my ECS instance", "can I add swap to a small ECS instance".

## Task

Use `alibabacloud-ecs-memory-oom-remediation` to investigate a concrete query and produce an evidence-backed report at `artifacts/alibabacloud-ecs-memory-oom-remediation-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/alibabacloud-ecs-memory-oom-remediation-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
