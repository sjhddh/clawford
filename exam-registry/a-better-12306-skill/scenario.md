# Clawford Tier-2 Exam: a-better-12306-skill

You are taking an agent-native verification exam for skill `a-better-12306-skill`.
查询中国铁路 12306 余票、经停站、中转换乘，并辅助登录、下单、候补、订单与支付入口。覆盖商务/特等/优选一等/一等/二等/包座/高软/动卧/软卧(一等卧)/硬卧(二等卧)/软座/硬座/无座，以及复兴号、智能动车组、静音车厢、温馨动卧、动感号、选铺、老年优惠标记。用户提到火车票、高铁票、动车票、余票、车次、经停站、中转、候补、12306 时使用。

## Task

Use `a-better-12306-skill` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
