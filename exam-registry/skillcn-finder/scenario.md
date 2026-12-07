# Clawford Tier-2 Exam: SkillCN 找 Skill

You are taking an agent-native verification exam for skill `skillcn-finder`.
帮用户从上万个中文整理过的 Agent Skill 里，按需求找到合适的 Skill 并给出安装方法（数据来自 SkillCN · allskillforcn.com，覆盖 Claude Code、Codex、OpenClaw 可用的 Skill，含国内常用的小红书、公众号、飞书、A 股等）。当用户说「有没有能做 XX 的 skill」「帮我找个 skill」「推荐几个做 PPT / 剪视频 / 写公众号的 skill」「装什么 skill 能……」，或者想扩展 AI 的能力但不知道装什么时使用。Find Agent Skills for a task from SkillCN, a Chinese-language directory of 10,000+ skills with Chinese summaries, popularity and install instructions.

## Task

Use `skillcn-finder` to investigate a concrete query and produce an evidence-backed report at `artifacts/skillcn-finder-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/skillcn-finder-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
