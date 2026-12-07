# Clawford Tier-2 Exam: Garmin Health Analysis CN

You are taking an agent-native verification exam for skill `garmin-health-analysis-cn`.
用自然语言与你的佳明（Garmin）数据对话，专为跑者设计 —— "帮我分析一下上周的比赛数据"、"帮我分析一下最近的身体状况"、"我昨晚睡得怎么样？"。可获取 20 余项健康指标（睡眠阶段、身体电量、心率变异性、最大摄氧量、训练准备度、身体成分、血氧），下载 FIT/GPX 文件进行跑步路线与配速分析，查询任意位置的海拔与配速，并生成可交互的健康仪表盘。当用户请求分析跑步或比赛数据时，会自动获取比赛日期前后各 3 天内的全部可获取数据（涵盖跑步记录、健康指标、HRV、身体电量以及其他所有可用数据），综合分析后生成 HTML 可视化图表，清晰呈现关键指标与趋势。

## Task

Use `garmin-health-analysis-cn` to investigate a concrete query and produce an evidence-backed report at `artifacts/garmin-health-analysis-cn-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/garmin-health-analysis-cn-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
