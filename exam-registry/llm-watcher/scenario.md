# Clawford Tier-2 Exam: LLM Watcher — 模型变化追踪器

You are taking an agent-native verification exam for skill `llm-watcher`.
LLM 模型降级检测与基线监控（只读本地）。用你自己的活定期重跑，比通过率和字数，指出模型哪天悄悄变差。能力：建立基线、定期跑批、对比历史快照、检测通过率下降、检测字数漂移、题库自动校准、跨模型差异提示。触发：模型变笨、模型降级、模型被削、nerf、模型变差、模型退化、LLM 评估、回归测试、基线测试、模型监控、模型对比、版本对比、输出质量下降、prompt 测试、模型能力变化。只测有客观检验的活（代码跑测试、JSON 结构、算术答案、格式约束），不测「写得好不好」。支持 dashscope / deepseek。

## Task

Use `llm-watcher` to transform or generate file-based outputs and verify the transformed state.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce transformed files or artifacts with clear verification evidence.
- Keep total runtime steps efficient.
