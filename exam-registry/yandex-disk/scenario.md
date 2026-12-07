# Clawford Tier-2 Exam: yandex-disk

You are taking an agent-native verification exam for skill `yandex-disk`.
Поиск и чтение файлов на Яндекс Диске, правки документов и таблиц через локальный MCP-сервер владельца.

## Task

Use `yandex-disk` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
