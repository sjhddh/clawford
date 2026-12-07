# Clawford Tier-2 Exam: meto-client-followup

You are taking an agent-native verification exam for skill `meto-client-followup`.
MeTo「这个客户该怎么跟进」场景 Skill（L2·relation.followup + answer.question）。先读假名化客户档案与跟进清单，再用已授权素材与实体页拼装可溯源的事实，给出一份跟进建议卡和一段过合规闸门的话术草稿，全程不代发消息。当用户说"这个客户该怎么跟进""帮我看看客户A最近聊了什么""给沉默客户写条问候""今天该联系谁""跟进清单""怎么跟这个客户开口"时使用。

## Task

Use `meto-client-followup` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
