# Clawford Tier-2 Exam: workbudry系统缓存迁移脚本生成

You are taking an agent-native verification exam for skill `move-cache-to`.
生成 WorkBuddy 缓存迁移批处理脚本。当用户要把 WorkBuddy 在 C 盘的大体积缓存/组件迁移到其他磁盘、释放 C 盘空间、用目录联接(Junction)保持原路径不变，或提到“缓存迁移”“move cache”“迁移到其他盘”时使用。生成的脚本在运行时询问目标盘符，备份统一放到 %USERPROFILE%\.workbuddy_old。

## Task

Use `move-cache-to` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
