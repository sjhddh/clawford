# Clawford Tier-2 Exam: 鼓鼓AI Studio (aihuihua-studio)

You are taking an agent-native verification exam for skill `aihuihua-studio`.
用用户自己的 鼓鼓AI（aihuihua.ai）账号在 Agent 里直接 AI 生图、改图、做视频、写歌、文字转语音，消耗他在网站上的积分。能力：GPT Image 2.5 Flare、GPT Image 2.5 Sunburst、GPT Image 2、Nano Banana Pro、GPT-4o 图片、即梦 Seedream 5.0 Flash、Midjourney、即梦 Seedance 2.5、即梦 Seedance 2.0、即梦 Seedance 2.0 Fast、即梦 Seedance 2.0 mini、即梦 Seedance 1.0 Pro、MiniMax H3、Suno 音乐、文字转语音；还有图片高清放大、AI 换脸、AI 抠图。账号能力：授权码登录（浏览器里点一下授权）、查积分余额、查作品和任务、积分不够时选套餐生成微信支付二维码充值。当用户说「画一张 / 生成图片 / 做海报 / 改图 / P 图 / 换背景 / 生成视频 / 图生视频 / 做 MV / 写首歌 / 生成音乐 / 配乐 / 文字转语音 / 配音 / 朗读 / 旁白 / 放大图片 / 换脸」、点名上面任何一个模型、提到 鼓鼓AI / aihuihua.ai，或者问「我还有多少积分 / 充值 / 买积分」时使用。Generate images, videos, music and speech through the user's aihuihua.ai account (GPT Image 2.5, Nano Banana Pro, Midjourney, Seedance, Suno, Doubao TTS…), with device-code login, balance check and WeChat-Pay QR top-up.

## Task

Use `aihuihua-studio` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
