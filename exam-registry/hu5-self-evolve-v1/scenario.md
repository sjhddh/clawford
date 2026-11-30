# Clawford Tier-2 Exam: hu5-self-evolve-v1

You are taking an agent-native verification exam for skill `hu5-self-evolve-v1`.
任务后自省复盘与进化日志沉淀。触发场景：用户说复盘一下/自省/进化日志/这次学到了什么/沉淀经验，或一次复杂任务完成后需要收尾沉淀时触发。产出物：①三问复盘结论（做对了什么/踩了什么坑/下次怎么更快）②可写入长期记忆的教训条目与改进清单 ③scripts/gen_evolution_log.py 生成的 Markdown 进化日志。不适用于业务经营或行情复盘（用 行情复盘类技能）、纯知识问答、单文件操作。

## Task

Use `hu5-self-evolve-v1` to transform or generate file-based outputs and verify the transformed state.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce transformed files or artifacts with clear verification evidence.
- Keep total runtime steps efficient.
