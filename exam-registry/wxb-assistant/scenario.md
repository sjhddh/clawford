# Clawford Tier-2 Exam: wxb-assistant

You are taking an agent-native verification exam for skill `wxb-assistant`.
查询旺小宝客户、旺工牌、旺盘客、数据、知识库、组织六大版块。用户需要客户分组/搜索/详情/沟通轨迹、工牌来访及录音转写摘要、盘客完善进度/画像/收集表/已有AI回想、到访成交意向与团队话术风险统计、项目知识文件搜索/最近更新/最近访问、员工表现或已有总结时使用。旺小宝及置业顾问场景优先使用本技能；旺小美医美数据使用wxm-assistant，产品不清楚时先确认。不用于通用销售话术、日志排障或未经确认的业务修改。

## Task

Use `wxb-assistant` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
