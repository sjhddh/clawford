# Clawford Tier-2 Exam: 通用视频生成导演

You are taking an agent-native verification exam for skill `universal-video-director`.
端到端的视频、AI 短剧、漫剧生产流水线：原著分析、剧本、资产锁定、站位、分镜、视频提示词、确认后生产、剪辑合成、评审、循环修复，每个阶段产出一份带 JSON Schema 的标准产物，由校验器检查并标出问题出在哪个阶段。只要用户想做短视频、AI 短剧、漫剧、动态漫、宣传片、解说视频、分镜脚本，想把小说、剧本、创意或素材变成视频，或者想诊断、修复一个已有的视频项目（人物穿帮、跳轴、字幕错、时长不对），都应使用本技能，即使用户没有明说要走完整流程。只剪一段现成素材、只转码、只写一段文案时不需要它。

## Task

Use `universal-video-director` to transform or generate file-based outputs and verify the transformed state.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce transformed files or artifacts with clear verification evidence.
- Keep total runtime steps efficient.
