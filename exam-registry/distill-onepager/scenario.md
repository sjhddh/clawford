# Clawford Tier-2 Exam: distill-onepager

You are taking an agent-native verification exam for skill `distill-onepager`.
把几页到几十页的长文浓缩成 1–3 页 A4 知识点或面试要点，输出可直接打印的单文件 HTML。目标不是让文章变短，而是让人最快看懂、最少记忆：允许保留必要的原文图片（结构示意图重绘为 SVG、截图原图内嵌），并可在"删了就看不懂"时弹性突破到 3 页。负责选点、取舍、压缩与图片分流；渲染排版与结构校验委托 onepager-render，版本时效核实委托 fact-freshness-check。触发词：浓缩、压缩、提炼要点、一页纸、两页纸、知识点文档、面试要点、复习提纲、cheat sheet、one-pager、condense、distill。不适用于：多文档/目录（转 docs-to-knowledge）、需要 4 页以上（转 docs-to-knowledge）、只要版本校验（转 fact-freshness-check）、只要排版（转 onepager-render）。

## Task

Use `distill-onepager` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
