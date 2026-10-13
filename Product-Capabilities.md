<a id="product-capabilities"></a>

Semaphore EX ships one product with all implemented features included.
No license key, subscription or commercial tier unlocks functionality.
Configuration, permissions, safety policy and lifecycle state still control whether an included feature is usable.
These guides describe the published `develop` implementation; consult release notes when running an older tagged build.

<a id="feature-matrix"></a>

## Feature matrix

| Area | Included behavior and guide |
|---|---|
| Automation | [Ansible](Ansible), [Terraform/OpenTofu](Terraform-and-OpenTofu), [Terragrunt](Terragrunt), [Bash](Bash-Scripts), [PowerShell](PowerShell), [Python](Python) and [configured applications](Applications) |
| Project resources | [Repositories](Repositories), [inventories](Inventory), [Variable Groups](Variable-Groups), [templates and immutable versions](Task-Templates), [views](Template-Views) and [template search](Template-Search) |
| Task execution | [Task history and output](Tasks), [Ansible summaries](Task-Summary), [Build/Deploy templates](Build-and-Deploy-Templates), [survey secrets](Survey-Variables) and [execution preflight](Execution-Review) |
| Scheduling and integration | [Cron/time-zone and one-time schedules](Schedules), [template integrations](Integrations), [API automation](API-Guide) and [task JWT issuance](Task-JWTs) |
| Project runners | [Registration](Project-Runner-Registration), [lifecycle](Project-Runner-Lifecycle), [health/history](Project-Runner-Health-History), [tag placement](Project-Runner-Placement), [reconciliation](Project-Runner-Reconciliation) and [secure mode](Project-Runner-Secure-Mode) |
| Executors | Host processes, [Docker](Docker-Executor), [Kubernetes](Kubernetes-Executor), [executor images](Project-Runner-Executor-Images) and their enforced policies |
| Workflows | [Graph editor, validation, versions and cross-project references](Workflows), [conditional/parallel execution](Workflow-Conditional-Parallel), [parameters/overrides](Workflow-Parameters-Overrides), [triggers](Workflow-Triggers), [approval quorum](Workflow-Approvals) and [reconciliation](Workflow-Reconciliation) |
| Workflow artifacts | [Typed values](Workflow-Artifacts), [files, access policy, retention and provenance](Workflow-File-Artifacts) |
| Local credentials | [Encrypted Key Store](Key-Store), [environment/file sources](Environment-and-File-Secrets), [generated SSH keys](Generated-SSH-Keys), task-scoped SSH identities and additional host-bound keys |
| External secrets | [Vault](Secrets-Hashicorp-Vault) and [OpenBao](Secrets-OpenBao) KV v2 runtime field references; optional [outbound synchronization from local keys](Secret-Synchronization) |
| Global credentials | [Versioned global credentials, explicit project grants, dispatch-time resolution and usage history](Global-Credential-Grants) |
| Authentication | [Local accounts](Local-Accounts), [TOTP lifecycle](TOTP-Capability-Lifecycle), [LDAP providers/lifecycle](LDAP-Capability-Lifecycle), [OIDC](OpenID-Connect) and [group mapping](OIDC-Group-Mapping) |
| Authorization | [Project membership and custom roles](Teams), [global/template roles](Global-Template-Roles), workflow-specific permissions and approval roles |
| Admission policy | [Deployment windows](Deployment-Windows), [policy guardrails](Policy-Guardrails), [reviewed execution](Execution-Review) and project/runner concurrency controls |
| Notifications | [Task email/chat alerts](Notifications), [governance and durable delivery](Notification-Governance), [PagerDuty](Notifications-PagerDuty), [Opsgenie](Notifications-Opsgenie) and [ServiceNow](Notifications-ServiceNow) |
| Audit and observability | [Structured logs](Logs), [debug filtering](Debug-Log-Filtering), [Prometheus metrics](Metrics), [SQL audit browser, downloads, TLS Syslog and HTTPS HEC](Audit-Log), [signed audit webhook export](Audit-Webhook-Export) and [signed webhooks](Signed-Webhooks) |
| Terraform state | [Encrypted HTTP state versions, alias credentials and durable backend locks](Terraform-State-Backend); task CLI limitations are documented separately in the execution guide |
| High availability | [Multiple server nodes, cluster status, coordinated ownership, recovery and operator runbooks](High-Availability) with shared SQL and Redis |
| Operations | [Backup-aware upgrades](Upgrading), [encryption key rotation](Security-Encryption), [configuration reference](Configuration-Reference), [CLI](CLI-Commands) and [reproducible product builds](Product-Builds) |

## Explicit limits

- AWS Secrets Manager, Azure Key Vault and Devolutions Server providers are not implemented; no setting enables them.
- Vault/OpenBao do not provide inbound subtree import or a local mirror; runtime references and outbound writes are distinct operations.
- SMTP email alerts are implemented; email MFA is only compatibility metadata and is not a sign-in method.
- Snap installs and default upstream Helm images are upstream distribution paths, not Semaphore EX artifacts.
- Historical [implementation slices](Implementation-Slices) and ADRs explain delivery and decisions. A plan alone does not establish runtime support.

<a id="how-editions-are-marked"></a>

## Feature availability

See [Feature flags](Feature-Flags) for implemented feature metadata, configuration switches and backend lifecycle controls.
The reported `enhanced` edition and the `pro` Go module path are compatibility identifiers, not selectable product tiers.
