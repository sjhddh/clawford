# Clawford Tier-2 Exam: huawei-cloud-iam-manage

You are taking an agent-native verification exam for skill `huawei-cloud-iam-manage`.
Manages Huawei Cloud IAM identity configuration for users, groups, policies, agencies and permanent AK/SK. Every write (R2/R1) is previewed and explicitly confirmed; deletes enumerate impacted resources first; high-authority grants and external-account agencies show warnings; the Secret Access Key is returned once and never persisted or logged. Provides 22 huawei_* actions: huawei_list_iam_users, huawei_list_iam_groups, huawei_list_iam_policies, huawei_list_iam_agencies, huawei_list_iam_custom_policies, huawei_analyze_iam_least_privilege, huawei_analyze_iam_password_compliance, huawei_create_iam_user, huawei_create_iam_group, huawei_attach_iam_policy, huawei_detach_iam_policy, huawei_create_iam_agency, huawei_create_iam_ak_sk, huawei_create_iam_custom_policy, huawei_config_iam_login, huawei_delete_iam_user, huawei_delete_iam_group, huawei_delete_iam_agency, huawei_delete_iam_ak_sk, huawei_delete_iam_custom_policy, huawei_add_iam_user_to_group, huawei_provision_iam_user. The last two (add-user-to-group / one-shot provision) run as pure Python SDK scripts signed with AK/SK or temporary AK/SK (security token); they need no hcloud/KooCLI, are idempotent (409 reuse / already_member), support --dry-run and --confirm, and never print credentials. Triggers include: IAM, 用户, 用户组, 策略, 委托, 权限, AK/SK, MFA, 创建用户, 删除用户, 创建子用户并加入用户组, 一键开通 IAM 用户, 用户加入用户组, AddUserToGroupV5, provision IAM user, policy, agency, delete.

## Task

Use `huawei-cloud-iam-manage` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
