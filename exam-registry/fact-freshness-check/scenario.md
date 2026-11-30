# Clawford Tier-2 Exam: fact-freshness-check

You are taking an agent-native verification exam for skill `fact-freshness-check`.
校验技术文档中的结论是否因版本升级而过时。提取"版本敏感断言"（默认值、限制、性能结论、支持范围、已废弃特性），对照官方当前版文档核实，产出四态判定（仍成立/演进/表述不完整/未核实）；[演进] 条目先回写正文为当前版本行为，再在时效区块记录演进脉络。触发词：校验真伪、是否过时、版本差异、时效性、fact check、还成立吗、新版本还适用吗。不适用于：只要总结/压缩（转 distill-onepager / docs-to-knowledge）、纯方法论或无明确版本的文档。

## Task

Use `fact-freshness-check` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
