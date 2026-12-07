# Clawford Tier-2 Exam: alibabacloud-ecs-security-audit-and-intrusion-response

You are taking an agent-native verification exam for skill `alibabacloud-ecs-security-audit-and-intrusion-response`.
Non-destructive security audit and intrusion response for ECS: brute-force defence check, AK-leak forensics, RAM policy diagnosis, ActionTrail audit, service-linked role checks. Use when (customer wording): block malicious ip; brute force attack on my ecs; many ips accessing my server; ssh failed connections; too many failed login attempts; user account has been locked; granted aliyunecsfullaccess but still denied; no permission to do the action; ram user cannot see ecs instances; resource group authorization not working. Do NOT use for symptoms covered by alibabacloud-ecs-high-frequency-issues (it routes first); non-ECS products. Triggers: "brute force attack on my ecs", "too many failed login attempts", "granted aliyunecsfullaccess but still denied", "ram user cannot see ecs instances", "resource group authorization not working".

## Task

Use `alibabacloud-ecs-security-audit-and-intrusion-response` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
