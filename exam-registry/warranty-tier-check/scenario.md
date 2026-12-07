# Clawford Tier-2 Exam: 质保档位速判

You are taking an agent-native verification exam for skill `warranty-tier-check`.
输送带投标的保固档位初判工具。你说清工况三要素（物料温度、物料类型、环境条件），本技能按四档框架（通用档/T1/T3/T4）给你「档位初判＋判定依据＋需人工确认项」三段式结论，并附可直接粘进标书的保固条款话术模板。只做初判，不做最终承诺，不替代合同评审。

## Task

Use `warranty-tier-check` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
