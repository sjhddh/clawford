# Clawford Tier-2 Exam: book-extract-batch

You are taking an agent-native verification exam for skill `book-extract-batch`.
书籍萃取批处理编排 skill：一次输入 1~4 本书名，自动完成「WebSearch 事实核验 → 按元层基座版 v3 直出 13 段完整版 md（深度/轻量双模）→ 并行蒸馏提速 → 结构闸自动质检(check_extract.py) → 单道预览闸确认 → 封装 COS 上传入库 → 总目录自动 REPLACE 更新」。 吸取 bookbone 抽骨架思想，但产出形态直接是「榨干一本书：XXX」元层基座版 md（非独立 skill 文件），并固化 ima-mcp-cos-upload 的签名算法与全部已知坑。 触发词：「萃取《XX》」「批量萃取 N 本」「书籍蒸馏入库」「榨干一本书」「续萃下一批」。

## Task

Use `book-extract-batch` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
