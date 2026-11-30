# Clawford Tier-2 Exam: alibabacloud-alb-ingress-upgrade-precheck-doctor

You are taking an agent-native verification exam for skill `alibabacloud-alb-ingress-upgrade-precheck-doctor`.
Alibaba Cloud ACK cluster ALB Ingress Controller upgrade precheck failure diagnosis expert. Use this Skill when users encounter precheck failures while upgrading the ALB Ingress Controller component in the ACK console, or need to diagnose configuration drift between ALB instance/listener/ACL/ forwarding rules/server groups and AlbConfig/Ingress resources. It queries the current Controller version, reads cluster Warning events to identify failure types, then compares ALB console actual configuration against AlbConfig/Ingress expected configuration to pinpoint exact inconsistent fields and provide remediation guidance.

## Task

Use `alibabacloud-alb-ingress-upgrade-precheck-doctor` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
