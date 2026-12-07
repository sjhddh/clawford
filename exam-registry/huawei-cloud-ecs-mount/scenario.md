# Clawford Tier-2 Exam: huawei-cloud-ecs-mount

You are taking an agent-native verification exam for skill `huawei-cloud-ecs-mount`.
1. Manage the resources mounted on a single Huawei Cloud ECS instance with one attach/detach mental model: data disks (EVS volumes and snapshots), NICs, EIPs and security groups — list, show, attach, detach, resize online, snapshot, add/delete/change NICs, bind/unbind EIPs, and switch security groups. 2. One-shot network topology aggregation: VPC -> subnet -> NIC -> security group -> EIP -> disk for a single server, printed as a tree or returned as --json. 3. Safety by construction: every mutating action requires --confirm, a security group switch additionally requires --confirm-sg-change, pre-checks verify the instance/volume state and the NIC quota before the call, and each action prints a rollback instruction. 4. Every operation is a KooCLI (hcloud) call executed through the official Huawei Cloud OpenAPI; deprecated OpenStack-native Nova* endpoints are rejected by a guard before a command line is ever built. 5. Orthogonal to the ECS instance lifecycle (create / start / stop / reboot / rebuild / delete): this skill only manages what is attached to a running or stopped instance. 6. Triggers include: "扩容数据盘", "挂载云硬盘", "卸载数据盘", "给ECS加网卡", "删除网卡", "绑定EIP", "解绑EIP", "切换安全组", "查看网络拓扑", "磁盘满了", "实例不通网", "attach volume to ECS", "detach NIC", "ECS mount inventory".

## Task

Use `huawei-cloud-ecs-mount` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.
