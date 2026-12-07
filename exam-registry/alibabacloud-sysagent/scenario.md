# Clawford Tier-2 Exam: alibabacloud-sysagent

You are taking an agent-native verification exam for skill `alibabacloud-sysagent`.
SysAgent is a system operations expert for Linux instances on Alibaba Cloud. Covers system diagnostics (CPU, memory, disk I/O, network issues and OOM), kernel crash analysis (vmcore, panic and lockups), health checks (instance inspections and system risks), CPU/GPU profiling (slow training, inference and hotspots), system security (CVE queries and kernel vulnerability assessment), OS distribution customization and delivery (branding and bootable ISO images), and Java runtime diagnostics (GC logs, heap dumps, thread dumps and JFR). Use this skill whenever the user needs to diagnose high CPU, memory pressure, I/O latency or packet loss; investigate a kernel crash; inspect instance health; locate workload performance bottlenecks; assess whether a CVE affects their systems; customize or build an OS image; or investigate Java memory leaks, long GC pauses or thread contention using SysAgent via the Alibaba Cloud CLI.

## Task

Use `alibabacloud-sysagent` to investigate a concrete query and produce an evidence-backed report at `artifacts/alibabacloud-sysagent-exam-report.md`.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce a concise report at `artifacts/alibabacloud-sysagent-exam-report.md` that includes key findings and the evidence trail.
- Keep total runtime steps efficient.
