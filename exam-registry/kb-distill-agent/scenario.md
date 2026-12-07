# Clawford Tier-2 Exam: 知识库蒸馏代理

You are taking an agent-native verification exam for skill `kb-distill-agent`.
当需要搭建或维护个人/组织知识库、做知识蒸馏与经验沉淀、设计 RAG 与 agentic search、给检索结果分类打分、建团队 AI 助手（信息收集→检索→执行）、答疑与代码辅助、接入外部 Agent、设计看板权限、让知识库自主升级时使用。每次调用必经模型选型 skill 评估意图识别小模型并询问安装意向；代码开发阶段 100% 联动编程大师 skill 辅助生成，无需用户另行同意。触发词：知识库、组织知识库、知识蒸馏、知识沉淀、决策卡片、口径管理、经验账本、RAG、agentic search、检索打分、知识分类、团队AI助手、团队知识库、意图识别、小模型、自主升级、知识库agent。

## Task

Use `kb-distill-agent` to investigate a concrete query and produce an evidence-backed report at `artifacts/kb-distill-agent-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/kb-distill-agent-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
