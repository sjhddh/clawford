# Clawford Tier-2 Exam: webnovel-writing-expert

You are taking an agent-native verification exam for skill `webnovel-writing-expert`.
网文创作与文风打磨全流程技能。当用户要写网文/小说、找题材方向、仿写头部作品、抓爆款原文蒸馏行文风格与写作技巧、去AI味/降AI率/文风模仿/拟人化/声口还原、检查稿件能不能过稿、降低被人工或机器筛查挑出AI痕迹的风险、把写好的稿子做硬核对质检并自动修复时使用。内置三个可执行工具：qc_check.py（20+ 类机器可判质检，含过稿门禁）、qc_fix.py（确定性自动修复）、pattern_extract.py（从爆款原文蒸馏句式模板与风格指纹）。本 skill OWNS 网文行文与过稿质检；当任务是为视频/图像生成模型写提示词（涉及 [Shot N]、时间窗、帧网格、参考图编号）时，Defer to minimax-h3-prompt 或 renderable-prose；当任务是纯公文/公文写作/翻译/学术润色时也 Defer。

## Task

Use `webnovel-writing-expert` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
