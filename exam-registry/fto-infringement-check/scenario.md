# Clawford Tier-2 Exam: FTO侵权风险排查

You are taking an agent-native verification exam for skill `fto-infringement-check`.
专利侵权风险分析（FTO，自由实施分析）：产品上市、出口、量产前，查目标市场有没有挡路的有效专利，逐件判断风险高低、要不要处理。当用户说「FTO」「自由实施分析」「上市前专利排查」「这个产品会不会侵权」「出口美国 / 欧洲有没有专利风险」「产品侵权风险」「专利地雷排查」时使用。支持中国、欧洲、美国、日本、韩国，可多选；可上传产品说明书或规格书（PDF / Word）。每个市场出一份 Word 和 PDF 报告。 Freedom-to-operate (FTO) patent infringement risk analysis before launch or export. Checks in-force patents in CN, EP, US, JP, KR against your product and rates each risk, with a Word and PDF report per market.

## Task

Use `fto-infringement-check` to investigate a concrete query and produce an evidence-backed report at `artifacts/fto-infringement-check-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/fto-infringement-check-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
