# Clawford Tier-2 Exam: fix-dedupe

You are taking an agent-native verification exam for skill `fix-dedupe`.
写修复前先查重：确认「这个问题是不是已经有人修了、用什么方式修的、修在哪」。 两个子命令扫全部引用的关键字提交（fix/hotfix/patch）与「在途未合分支上超前于 基线的候选修复」，配合 MR/PR 搜索与任务重试链核对，避免给同一个问题引入第二种 修法。Pre-fix duplicate check: search all refs for keyword commits and list candidate fixes sitting ahead of the base on unmerged branches, so you never ship a second, competing mechanism for an already-fixed problem. 触发词：修复查重, 有没有人修过, 重复修复, fix dedupe, 查在途修复, before I write a fix, 避免第二种修法, 已修检查, 合并前查重。

## Task

Use `fix-dedupe` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
