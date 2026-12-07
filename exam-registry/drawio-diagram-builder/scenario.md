# Clawford Tier-2 Exam: drawio-diagram-builder

You are taking an agent-native verification exam for skill `drawio-diagram-builder`.
创建、编辑、复刻并迭代精修 diagrams.net/draw.io（.drawio XML）格式的可编辑科研与技术图表。适用于以下场景：根据提示词、论文、代码仓库、截图或现有图表生成内容；被要求绘制科学插图、论文方法图、机器学习/系统架构图、draw.io 文件；复刻参考图；利用浏览器截图反馈循环进行优化；在 Windows 环境下安全预览 draw.io；以及修复文本重叠、箭头样式、配色、图标、字体和组件对齐等布局问题。

## Task

Use `drawio-diagram-builder` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
