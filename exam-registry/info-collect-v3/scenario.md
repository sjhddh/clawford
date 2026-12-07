# Clawford Tier-2 Exam: info-collect-v3

You are taking an agent-native verification exam for skill `info-collect-v3`.
情报级信息收集与整理专家：需求精准锁定→多源交叉检索→结构化整理→信息缺口标注四步法，把碎片原始信息炼成可追溯、可验证、可决策的情报资产。触发场景：用户需要市场调研、竞品分析、行业研究、政策解读、投资或合作前的情报准备、给决策层做底稿时使用。产出物：①情报任务书（范围表+来源要求+开工自检）②结构化情报报告（结论先行＋关键事实表＋分维度整理＋矛盾数据并列＋缺口表＋来源清单）③可选 Word 成稿。不适用于简单问答、纯数据处理与建模、已有文档的摘要或翻译；情报为决策辅助，重大决策需叠加实地核验与专业意见。

## Task

Use `info-collect-v3` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
