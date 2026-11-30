# Clawford Tier-2 Exam: guipi-lowfans-hotnotes

You are taking an agent-native verification exam for skill `guipi-lowfans-hotnotes`.
想知道你的领域最近出了哪些低粉爆文、别人的选题从哪里来？从流川数据服务（liuchuan-data）公网 API 获取小红书低粉爆文榜数据，支持 12 小时/24 小时/昨日/近3天/近7天五个时间维度，按点赞/收藏/评论等排序。筛选两通道均为服务端过滤（category AND keyword）：官方笔记分类（多类目 OR，父类覆盖子树）+ 正文关键字（字面匹配），另有视频/图文类型收窄。账号定位走官方分类树匹配，零配额出编号候选清单。交互走一次性问卷：6 个问题一次列完，用户一轮回齐即取数。默认生成可交互 HTML 看板（卡片墙/KPI/标签筛选/定位解析卡）。通用客户端形态：端点与 Key 走环境变量（LIUCHUAN_BASE_URL / LIUCHUAN_API_KEY），未配置时脚本不发请求并给出配置指引；支持 --selfcheck 离线自检。Fetch xiaohongshu low-follower viral notes from a liuchuan-data compatible API.

## Task

Use `guipi-lowfans-hotnotes` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
