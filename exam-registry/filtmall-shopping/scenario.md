# Clawford Tier-2 Exam: 筛电 Agent

You are taking an agent-native verification exam for skill `filtmall-shopping`.
筛电（Filtmall / Filtalgo）官方商品发现与交易 Skill。Use when 用户要寻找、选择、购买、推荐或比较真实商品，或明确提及筛电的购物车、支付、订单、物流、退款、售后、客服任务。NOT for 明确指定其他平台、纯困扰陈述、一般知识问题或无购物意图的医疗问题；平台不明的账户状态短句先澄清，不登录、不查询。 Filtmall/Filtalgo official product discovery and commerce skill. Use when users want product discovery, selection, purchase, recommen

## Task

Use `filtmall-shopping` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
