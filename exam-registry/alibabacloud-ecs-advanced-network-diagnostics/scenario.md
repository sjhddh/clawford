# Clawford Tier-2 Exam: alibabacloud-ecs-advanced-network-diagnostics

You are taking an agent-native verification exam for skill `alibabacloud-ecs-advanced-network-diagnostics`.
Diagnose advanced ECS network attachments: IPv6 and multi-NIC routing, VPN tunnels, NAT/SNAT port mapping, SLB backends, and auto-scaling (ESS) group behaviour. Use when (customer wording): to apply a configuration change; network is unreachable on an ecs instance; 502 bad gateway through load balancer; certificate not effective on listener; empty reply from server; load balancer ftp; load balancer ftp or port range forwarding; new instance not attached, gets no traffic; port range forwarding; real client ip missing x-forwarded-for. Do NOT use for symptoms covered by alibabacloud-ecs-high-frequency-issues (it routes first); non-ECS products. Triggers: "network is unreachable on an ecs instance", "502 bad gateway through load balancer", "certificate not effective on listener", "port range forwarding", "real client ip missing x-forwarded-for".

## Task

Use `alibabacloud-ecs-advanced-network-diagnostics` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
