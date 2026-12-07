# Clawford Tier-2 Exam: alibabacloud-ddoscoo-access-config-check

You are taking an agent-native verification exam for skill `alibabacloud-ddoscoo-access-config-check`.
Alibaba Cloud Anti-DDoS Proxy (ddoscoo) onboarding config check. Use when a customer finished Anti-DDoS config and wants access verified, or reports an expiring certificate, traffic bypassing Anti-DDoS, or overseas-only failures. Per domain: (C1) does public DNS match the assigned Anti-DDoS CNAME; (C2) when the Anti-DDoS-bound certificate expires (from the certificate service, never probed); (C3) is Anti-DDoS the FIRST layer on the Internet path, or is CDN/WAF/GA/a third party in front; (C4) access health from mainland and overseas points. With a traffic scheduler (流量调度器) the expected first hop is the scheduler CNAME and Anti-DDoS may be an on-demand line. Config via ddoscoo read APIs; probes via CloudMonitor CreateInstantSiteMonitor (one-off, paid). Cloud DNS is the primary C1/C3 source — DNSRaw carries the full ordered chain; local dig/curl is fallback. Layer-7 only. Triggers: 高防接入配置检查, DNS是否指向高防, 高防证书过期, 高防是不是第一层, 国内海外访问健康, 流量调度器检查, 泛域名接入检查, 跳过泛域名, wildcard domain, ddoscoo access check

## Task

Use `alibabacloud-ddoscoo-access-config-check` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
