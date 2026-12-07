# Clawford Tier-2 Exam: alibabacloud-ecs-boot-and-login-repair

You are taking an agent-native verification exam for skill `alibabacloud-ecs-boot-and-login-repair`.
Repair ECS boot and login configuration: key pair setup, Linux file permissions blocking login, boot-failure repair, system-event notifications. Use when (customer wording): - authorized_keys lost; - bound a key pair but it does not take effect; - cannot connect using a temporary ssh key; - reset the instance password, create key pair failed; - unprotected private key file, bad .pem permissions; - windows logon 0xd07, account locked out; changed on its own; cannot escalate privileges; cannot su to root; - stuck in grub rescue / emergency mode after reboot. Do NOT use for symptoms covered by alibabacloud-ecs-high-frequency-issues (it routes first); SSH publickey-denial first response stays with the core pack, this pack takes the deeper keypair/boot repair after handoff; non-ECS products. Triggers: "authorized_keys lost", "bound a key pair but it does not take effect", "unprotected private key file, bad .pem permissions", "windows logon 0xd07, account locked out", "grub rescue".

## Task

Use `alibabacloud-ecs-boot-and-login-repair` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
