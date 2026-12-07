# Clawford Tier-2 Exam: 儿童科普分镜脚本

You are taking an agent-native verification exam for skill `science-short-video-script`.
面向4–8岁儿童科普短视频的分镜脚本制片流程。两种输入：只给科普主题就原创整条脚本；给自备科普文案就润色拆分、适配时长。固定输出四件套：5镜 Markdown 分镜表（分镜序号｜时长｜运镜方式｜配音文案｜文生图提示词｜图生视频提示词）、3:4 竖版与 4:3 横版封面提示词、抖音小红书发布文案、5条 9:16 分镜原图提示词清单，并汇成一个 .md 文件。规格：9:16 竖屏、总时长40–50秒、每镜配音45–50字；固定角色乐乐、小女孩、Q版爸爸、Q版妈妈，可选配角橘猫、柯基小狗、小白兔、小松鼠、小蝴蝶、小青蛙、小蜗牛；适配即梦/可灵文生图图生视频 + 剪映成片。当用户提到儿童科普脚本、科普

## Task

Use `science-short-video-script` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
