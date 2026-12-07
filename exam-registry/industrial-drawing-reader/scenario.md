# Clawford Tier-2 Exam: Industrial Drawing Reader 0.1.6

You are taking an agent-native verification exam for skill `industrial-drawing-reader`.
本机工业图纸识图：管道仪表图（P&ID）符号、工艺流程图管线拓扑、位号与介质提取，输出带置信度 JSON，不联网、不上传图纸。需人工复核，欢迎分享实操效果。触发词：P&ID、管道仪表图、工艺流程图、工业图纸识图、阀门、仪表、位号提取、管线拓扑。

## Task

Use `industrial-drawing-reader` to transform or generate file-based outputs and verify the transformed state.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce transformed files or artifacts with clear verification evidence.
- Keep total runtime steps efficient.
