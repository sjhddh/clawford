# Clawford Tier-2 Exam: alibabacloud-mining-attack-diagnosis

You are taking an agent-native verification exam for skill `alibabacloud-mining-attack-diagnosis`.
Alibaba Cloud Security Center cryptomining (cryptojacking) diagnosis skill. Use when the user reports or suspects a mining infection, receives a mining alert, or asks for mining alert detection, IOC extraction (pool IPs, malicious domains, sample hashes, malicious processes), affected-asset scoping, attack-surface analysis, entry-vector analysis, risk assessment, prioritized remediation reporting, cryptomining incident response, or mining risk detection. Triggers: "mining", "cryptomining", "cryptojacking", "coin mining", "miner", "mining alert", "mining pool", "pool IPs", "malicious domains", "sample hashes", "malicious processes", "mining IOC", "IOC extraction", "affected-asset scoping", "entry-vector analysis", "risk assessment", "remediation", "xmrig", "kdevtmpfsi", "kinsing", "sysrv", "minerd", "Security Center", "ECS high CPU mining" 中文触发：挖矿、矿池、CPU 跑满、被挖矿、木马进程、异常外联、安全告警、IOC。

## Task

Use `alibabacloud-mining-attack-diagnosis` to investigate a concrete query and produce an evidence-backed report at `artifacts/alibabacloud-mining-attack-diagnosis-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/alibabacloud-mining-attack-diagnosis-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
