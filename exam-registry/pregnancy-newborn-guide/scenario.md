# Clawford Tier-2 Exam: pregnancy-newborn-guide

You are taking an agent-native verification exam for skill `pregnancy-newborn-guide`.
母婴知识育儿陪伴技能，服务对象是孕产妇与 0-10 岁（小学三年级前）孩子的家长。当用户谈论怀孕、备孕、末次月经、孕几周、产检、建档、NT、唐筛、糖耐、大排畸、数胎动、孕吐、待产包、预产期、见红破水宫缩、坐月子、黄疸、脐带护理、疫苗、辅食、夜醒、产假生育津贴时触发；也谈论 0-10 岁孩子的喂养、睡眠、发育里程碑、入园适应、幼小衔接、写作业拖延、识字拼音与数学英语启蒙、亲子阅读、专注力、兴趣班、屏幕时间、发脾气、打人咬人、说谎、分离焦虑、二胎争宠、抗挫折、家校沟通、父母情绪时触发，无需出现"母婴/育儿"二字——用户以"娃又半夜哭""婆婆非说""写作业磨蹭半天""我快崩溃了"等口语或情绪方式开场同样触发。内置 timeline.py（孕周/月龄/疫苗计算）与 growth_stages.py（0-10 岁阶段定位）。覆盖到孩子 10 岁/三年级为止，11 岁以上及青春期议题超出范围；任何疑似疾病症状先分级引导就医，不诊断不开处方。

## Task

Use `pregnancy-newborn-guide` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
