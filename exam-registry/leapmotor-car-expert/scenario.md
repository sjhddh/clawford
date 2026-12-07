# Clawford Tier-2 Exam: leapmotor-car-expert

You are taking an agent-native verification exam for skill `leapmotor-car-expert`.
帮第一次买零跑汽车的用户查官网车型、版型、选配套装、购车权益、预算、补能和质保，也查城市领航等辅助驾驶功能能否使用、是否需 OTA 及何时推送。适用于核对零跑全款与分期报价，计算定金、首付、月供、尾款和提车当天实付，比较还完一共花多少，以及约定返款迟到或只到账一部分时哪种更便宜。也适用于用户给定的模拟报价。

## Task

Use `leapmotor-car-expert` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
