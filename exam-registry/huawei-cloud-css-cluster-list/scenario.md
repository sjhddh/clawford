# Clawford Tier-2 Exam: huawei-cloud-css-cluster-list

You are taking an agent-native verification exam for skill `huawei-cloud-css-cluster-list`.
1. Inventory Huawei Cloud CSS (Cloud Search Service, Elasticsearch & OpenSearch) clusters in a tenant region through KooCLI — read-only only. 2. Three GET APIs: `hcloud CSS ListClustersDetails` (GET /v1.0/{project_id}/clusters, supports --limit / --offset / --datastoreType), `hcloud CSS ShowClusterDetail` (GET /v1.0/{project_id}/clusters/{cluster_id}) and `hcloud CSS ShowClusterVolumeUsage` (GET /v1.0/{project_id}/clusters/{cluster_id}/volume). 3. Output modes: compact cluster list (default: name / id / status), `--table` cluster view (id / name / status / engine / version / node spec / node count / storage GB / disk usage / VPC / subnet / security group / created / region), `--table --cluster-id <id>` node view (node id / name / type / spec / status / IP / AZ / disk usage / capacity / used), and `--json` raw response. 4. Abnormal cluster status (anything other than `200`), disk usage >= 80% and abnormal nodes are highlighted in a separate section, never mixed with normal rows; `--status abnormal` lists only abnormal clusters. 5. Filters: `--name` (`--fuzzy` for substring), `--cluster-id` drill-down, `--status` (client-side), `--datastore-type` (elasticsearch / opensearch), `--region` (default cn-north-4). `--limit` 1..100 with automatic paging. 6. SDK fallback: when hcloud is missing, the script uses the official `huaweicloudsdkcss` v1 SDK with the same read-only semantics. 7. Strict write-intent guard: create / delete / restart / reboot / update / scale / shrink / snapshot intents are rejected before execution (exit 1). 8. Explicit, actionable errors for empty results, 403 / IAM denial, missing credentials, `[USE_ERROR]` parameter problems and non-existent clusters. 9. Triggers include: "list CSS clusters", "CSS cluster list", "CSS 集群列表", "查询云搜索服务集群", "Elasticsearch cluster inventory", "OpenSearch cluster list", "CSS 容量巡检", "CSS 节点异常排查", "huawei-cloud-css-cluster-list", "list cloud search service clusters".

## Task

Use `huawei-cloud-css-cluster-list` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
