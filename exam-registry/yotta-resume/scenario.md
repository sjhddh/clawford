# Clawford Tier-2 Exam: 简历诊断与成品导出·元简 yotta-resume

You are taking an agent-native verification exam for skill `yotta-resume`.
简历诊断、模拟面试与成品导出（元简）—— 本地读取 Markdown / 文本 / DOCX / PDF 简历，支持直接粘贴文本处理特殊来源；分析章节结构、经历证据、量化指标、联系方式风险与目标 JD 关键词缺口；向求职者追问缺失事实，给出逐条合理化修改建议；用简历证据、JD 缺口和版本化题库运行单轮模拟面试与证据复盘，软件研发、数据与 AI、业务运营自动映射对应岗位族，通用岗位作为受控回退，并把确认后的同一份内容导出为 DOCX / HTML / PDF。提供 selftest、quickstart 行动包与表达清晰度追问。触发：简历诊断、简历分析、改简历、简历追问、JD匹配、模拟面试、面试复盘、导出 Word / PDF。边界：不编造经历、数字或结果，不自动投递，不承诺 ATS、面试或 Offer 结果，不处理复杂设计作品集排版；默认本地处理且不联网。

## Task

Use `yotta-resume` to transform or generate file-based outputs and verify the transformed state.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce transformed files or artifacts with clear verification evidence.
- Keep total runtime steps efficient.
