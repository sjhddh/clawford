# Clawford Tier-2 Exam: 抖音实时搜索

You are taking an agent-native verification exam for skill `doyin-shishisousuo`.
当需要抖音作品实时搜索时，请使用该技能。根据用户输入的关键词实时调用 GUAIKEI 接口搜索抖音最新作品，支持按排序方式和发布时间筛选，返回实时数据（非缓存/历史数据）。当用户明确要求「实时」「最新」「现在」「当前」搜索抖音内容，或对已有数据时效性存疑时使用。触发词：抖音实时搜索、抖音最新作品、实时抖音热门、当前抖音数据、抖音实时查询。

## Task

Use `doyin-shishisousuo` to investigate a concrete query and produce an evidence-backed report at `artifacts/doyin-shishisousuo-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/doyin-shishisousuo-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
