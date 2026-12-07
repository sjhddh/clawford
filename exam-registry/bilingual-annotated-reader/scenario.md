# Clawford Tier-2 Exam: bilingual-annotated-reader

You are taking an agent-native verification exam for skill `bilingual-annotated-reader`.
将外文原版与中译本 EPUB（或双语对照文本）制作为“古籍笺注风”单文件精读 HTML 网页：内置双栏/交错/单语视图、素笺昼读与灯下夜读主题、五类学术笺注与双向高亮联动。纯 Python 3 标准库零依赖，大幅节省 Token。Turn bilingual EPUB chapters into a single-file classical-commentary HTML reader with zero dependencies.

## Task

Use `bilingual-annotated-reader` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
