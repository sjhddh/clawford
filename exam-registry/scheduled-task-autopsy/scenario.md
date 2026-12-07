# Clawford Tier-2 Exam: scheduled-task-autopsy

You are taking an agent-native verification exam for skill `scheduled-task-autopsy`.
定时任务「显示启用却没产出」法医诊断。用三路独立证据判定卡在哪一环：①应用日志按 小时统计模型请求事件（区分「调度器没触发」和「触发了但产出丢失」）；②输出文件 mtime（last-run.md 多久没更新）；③仓库提交时间戳（任务是否真的交付过）。附带 通知目标失效探测与三处常见误判清单。Forensic autopsy for enabled-but-silent scheduled tasks: per-hour log event counts, output-file staleness, and repo commit evidence, plus the three usual misreadings. 触发词：定时任务没跑, 定时任务没产出, 调度器坏了, 日报没收到, cron 没触发, task didn't run, scheduled task silent, 诊断定时任务, 任务卡死, 静默失败。

## Task

Use `scheduled-task-autopsy` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
