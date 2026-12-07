# Clawford Tier-2 Exam: sellerstar-exception-recovery

You are taking an agent-native verification exam for skill `sellerstar-exception-recovery`.
用塞星排查暂停任务与失败 Feed：归类 9 大异常、强制先 reconcile 再处理、支持失败 SKU 退回暂存区；未连接时严禁编造 Feed/宣称已退回并支持粘贴回执离线分诊。

## Task

Use `sellerstar-exception-recovery` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
