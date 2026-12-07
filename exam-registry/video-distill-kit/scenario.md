# Clawford Tier-2 Exam: video-distill-kit

You are taking an agent-native verification exam for skill `video-distill-kit`.
把短视频（视频号/抖音/B站/本地文件）完整蒸馏成结构化内容：逐字稿转写、视频画面页文字提取、萃取卡产出，可选推入 ima 知识库。触发场景：用户给一个视频链接或本地视频文件，要求'蒸馏/萃取这个视频''提取逐字稿''视频转文字/成卡'。

## Task

Use `video-distill-kit` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
