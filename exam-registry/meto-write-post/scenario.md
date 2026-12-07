# Clawford Tier-2 Exam: meto-write-post

You are taking an agent-native verification exam for skill `meto-write-post`.
MeTo「写朋友圈」场景 Skill（L2·write.post）。用用户的个人风格包与授权素材生成可发布的私域内容草稿，必经合规校验并落草稿库。当用户要求"写朋友圈""帮我写一条今日朋友圈""用我的风格写内容""生成私域内容草稿""写一条带产品的分享"时使用。

## Task

Use `meto-write-post` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
