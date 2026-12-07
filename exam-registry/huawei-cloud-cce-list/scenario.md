# Clawford Tier-2 Exam: huawei-cloud-cce-list

You are taking an agent-native verification exam for skill `huawei-cloud-cce-list`.
1. List Huawei Cloud Cloud Container Engine (CCE) clusters in a tenant region through KooCLI (hcloud CCE ListClusters — read-only GET /api/v3/projects/{project_id}/clusters), with an automatic fallback to the official huaweicloudsdkcce v3 SDK when hcloud is not installed. 2. Three output modes: full-field table (default, every returned field including 名称/UID/别名/状态/类型/规格/版本/类别/计费模式), --json (raw response array), and --names-only (compact cluster-name list). 3. Supports --name / --id filtering (applied client-side, because the v3 ListClusters API exposes no name/id query parameters), and a region override. 4. Explicit error hints for empty cluster lists (「当前区域无云容器引擎（CCE）集群」), 403 / insufficient IAM permission (「无权限访问云容器引擎（CCE）」), missing or invalid AK/SK credentials, and hcloud not installed. 5. Built-in write-intent guard: any mutating intent (create / delete / update / upgrade / resize / hibernate / wakeup / add-node / remove-node / ...) or any operation other than ListClusters is rejected before execution — this skill is strictly read-only. 6. Triggers include: "list CCE clusters", "cce cluster list", "云容器引擎集群列表", "查询CCE集群", "CCE 集群清单", "list clusters", "cloud container engine inventory", "华为云CCE". 7. Offline unit tests (mocked hcloud subprocess) cover output modes, filters, error scenarios, SDK fallback, and the write-intent guard.

## Task

Use `huawei-cloud-cce-list` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
