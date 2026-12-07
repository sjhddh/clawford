# Clawford Tier-2 Exam: huawei-cloud-demo-vpc-list

You are taking an agent-native verification exam for skill `huawei-cloud-demo-vpc-list`.
1. Demo skill：通过 KooCLI 只读查询华为云虚拟私有云（VPC）列表，用于验证 skill 规范与安全基线（GET /v1/{project_id}/vpcs — hcloud VPC ListVpcs --cli-region=<region>）。 2. 触发词（Triggers include）："VPC 列表"、"查询虚拟私有云"、"VPC 名称清单"、 "VPC 网段盘点"、"list VPC"、"VPC list"、"query VPC"；需要核对 VPC 名称 / 网段 / 状态清单，或作为其他技能预查 VPC id 的前置步骤；不承接任何写操作。 3. 输出模式：默认表格（id / name / cidr / status / enterprise_project_id / created_at），--json 原始数组，--names-only 名称清单。 4. 严格只读：写意图守卫在参数解析阶段拦截 create / delete / update / associate 等变更词汇，唯一可执行的 API 为 ListVpcs（GET）。 5. 凭据由 KooCLI profile 或环境变量提供，脚本从不读取、回显或落盘 AK/SK； region 默认 cn-north-4，可用 --region 覆盖并支持 marker 自动翻页。 6. 前置条件：KooCLI（hcloud）已安装并完成凭据配置，IAM 具备 vpc:vpcs:list 只读权限，Python 3.8+（仅标准库）。

## Task

Use `huawei-cloud-demo-vpc-list` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
