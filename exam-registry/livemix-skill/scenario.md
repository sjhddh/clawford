# Clawford Tier-2 Exam: LiveMixStudio

You are taking an agent-native verification exam for skill `livemix-skill`.
当用户想把一场直播或一段本地视频变成可直接发布的短视频切片时使用：录制直播流 / 抖音直播间、下载 mp4 直链、导入本地视频，整片语音转写，按提示词让 AI 选出高光句段并精确裁剪，生成可在剪映中继续编辑的剪映草稿，或直接云端导出 MP4 成片，并把草稿按需安装到本机剪映草稿箱。本技能逐参数复刻开源客户端 LiveMix Studio 的「直播录制 → 一键成片 → 剪映草稿 / 成片导出」完整能力，脚本全部使用 Python 标准库。触发词：直播切片、直播录像切片、直播回放、一键成片、直播录制、抖音直播录制、抖音直播间、HLS 录制、本地视频切片、AI 选片、高光切片、ASR 转写、语音转

## Task

Use `livemix-skill` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
