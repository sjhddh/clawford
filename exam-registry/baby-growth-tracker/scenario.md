# Clawford Tier-2 Exam: baby-growth-tracker

You are taking an agent-native verification exam for skill `baby-growth-tracker`.
维护 1-3 岁宝宝的喂养与成长数据：记录每餐食物与克重、身高体重测量，计算当日营养摄入与全天推荐量达成率，生成营养建议、WHO 生长曲线判型和 7/30 天报告，并导出 JSON 备份。This skill should be used when 用户要记一餐、查今天营养够不够、加成长记录、看生长曲线、生成宝宝营养报告、维护宝宝档案或迁移备份，尤其涉及宝宝成长信息、辅食记录、营养缺口、身高体重等中文请求时。

## Task

Use `baby-growth-tracker` to transform or generate file-based outputs and verify the transformed state.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce transformed files or artifacts with clear verification evidence.
- Keep total runtime steps efficient.
