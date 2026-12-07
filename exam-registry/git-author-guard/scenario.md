# Clawford Tier-2 Exam: git-author-guard

You are taking an agent-native verification exam for skill `git-author-guard`.
Git 提交署名守卫。两类检查：①检测 shell 环境里 GIT_AUTHOR_*/GIT_COMMITTER_* 四个 环境变量对 git config 身份的静默覆盖（沙箱/Agent 环境常见陷阱，提交前跑一次就知道 会不会署错名）；②扫描近期提交，列出作者或 committer 不符合预期身份的提交，push 前 核验署名。Git commit identity guard: detect env-var identity overrides before committing, and audit recent commit authorship before pushing. 触发词：提交署名, git 身份, 作者检查, 署名检查, commit 作者, author check, GIT_AUTHOR, GIT_COMMITTER, 提交前检查, push 前核验, 署名审计, identity guard。

## Task

Use `git-author-guard` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
