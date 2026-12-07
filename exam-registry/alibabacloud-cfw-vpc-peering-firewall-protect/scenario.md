# Clawford Tier-2 Exam: alibabacloud-cfw-vpc-peering-firewall-protect

You are taking an agent-native verification exam for skill `alibabacloud-cfw-vpc-peering-firewall-protect`.
Manage Alibaba Cloud Firewall (CFW) VPC boundary firewall for VPCs connected by Express Connect / VPC peering (对等连接): query firewalls and switch status, view detail, enable/disable the protection switch, assess protectable pairs and produce an enablement plan, run the creation pre-check, create a firewall, rename it or adjust its protected route (CIDR) tables, and read or adjust its IPS defense config (mode / rule group) and ACL engine mode (strict vs loose). Deleting/releasing is NOT supported: close the switch instead; release happens in the console. CEN-based VPC firewalls are out of scope. 管理阿里云云防火墙（CFW）VPC边界防火墙（高速通道/VPC对等连接）：查询防火墙与开关状态、查看详情、 开启/关闭防护开关、开墙评估与方案、创建预检查、创建VPC防火墙、重命名或调整防护路由（CIDR）表、 读取或调整IPS入侵防御配置与访问控制引擎模式（严格/宽松）。不支持删除/释放防火墙，需用户在控制台 自行操作；不含云企业网CEN类VPC防火墙。适用于VPC对等连接防火墙、及该防火墙下的IPS入侵防御引擎 与ACL访问控制引擎（严格/宽松）等场景。 Triggers: "对等连接防火墙", "VPC peering firewall", "VPC对等链接防火墙".

## Task

Use `alibabacloud-cfw-vpc-peering-firewall-protect` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
