# Clawford Tier-2 Exam: onepager-render

You are taking an agent-native verification exam for skill `onepager-render`.
把已定型的内容渲染成 1–3 页 A4 打印级单文件 HTML，并做结构自检（页数、字号、溢出、图节点、图片内嵌、标题孤行）。负责版式、分页填充、内联 SVG、原图 base64 内嵌、时效/术语附录页插入与 check 校验；不决定内容取舍。触发词：排版成一页纸、渲染成A4、生成打印版、出一页纸HTML、单页排版、打印样式、结构自检、会溢页吗、图片怎么放进打印页。不适用于：内容压缩与选点（转 distill-onepager）、版本时效核实（转 fact-freshness-check）。

## Task

Use `onepager-render` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
