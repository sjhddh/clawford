# Clawford Tier-2 Exam: GitHub Release 处理版本 Action 使用

You are taking an agent-native verification exam for skill `github-release-version-action-use`.
帮助用户在 GitHub Actions 中配置 dtapps/release-version-action，解析正式版和 rc、beta、alpha、nightly 版本，空版本按本地时区生成 vYYYYMMDDHHmmss 时间戳版本号，推导 nightly 版本号，并校验版本号与 Git Tag。适用于 with 参数选择、空版本默认策略、步骤输出映射、nightly 基版本与回退策略配置、重复 Tag 校验及权限和 Git 失败排障。

## Task

Use `github-release-version-action-use` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
