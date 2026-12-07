# Clawford Tier-2 Exam: 旺小美数据助手

You are taking an agent-native verification exam for skill `wxm-assistant`.
查询旺小美客户、盘客、数据、组织四大版块。用户要查客户分组/详情/沟通轨迹、待盘客/已盘客/撤销任务及AI建议、到访成交/意向/未成交原因/录音与变美计划和盘客执行率/风险统计，或员工列表/接诊表现/员工总结/历史总结/接待旅程时使用。同时保留录音、接访/接诊、变美计划、未及时发送提醒和咨询总结查询。适用于顾问和经理查询旺小美业务数据；不用于通用客户话术、独立录音故障日志排查或未经授权的业务修改。

## Task

Use `wxm-assistant` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
