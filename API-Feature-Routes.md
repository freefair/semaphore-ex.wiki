<a id="api-feature-routes"></a>

This supplement locates implemented API route groups whose lifecycle details are documented in feature guides, including routes not described in the authored [endpoint reference](API-Endpoints).
It provides representative methods and paths, not a complete request/response schema for every registered operation.
Use the linked guide for payloads, state transitions, capability requirements, and authorization rules.

Paths below start at `/api`; prepend the configured web-root prefix when Semaphore runs under a subpath.
`{project_id}` and other brace-delimited names are route parameters.
Authenticated management calls use the [normal API authentication](API-Guide); public trigger and runner-protocol routes use the separate credentials stated below.
Read routes often also register `HEAD`; the tables show `GET` unless `HEAD` is relevant to the operation.

- [Identity and administration](#identity-and-administration)
- [Secrets and credentials](#secrets-and-credentials)
- [Workflows and template sharing](#workflows-and-template-sharing)
- [Runners and high availability](#runners-and-high-availability)
- [Notifications and execution governance](#notifications-and-execution-governance)
- [Integration and protocol routes](#integration-and-protocol-routes)
- [Source map](#source-map)

## Identity and administration

| Route group | Representative methods and paths | Access and guide |
|---|---|---|
| System information and options | `GET /api/info`; `GET /api/admin/info`; `GET /api/options`; `POST /api/options` | Authenticated system information; admin information requires a built-in administrator. Options require `global.system.manage`. [Instance administration](Instance-Administration), [global roles](Global-Template-Roles). |
| Global roles and assignments | `GET /api/roles/permissions`; `GET /api/roles/project-permissions`; `POST /api/roles`; `POST /api/users/{user_id}/global-roles`; `GET /api/users/{user_id}/global-permissions` | `global.roles.manage` and the role capability contract. [Global and template roles](Global-Template-Roles). |
| Project roles and template permissions | `GET /api/project/{project_id}/roles/permissions`; `POST /api/project/{project_id}/roles`; `GET /api/project/{project_id}/templates/{template_id}/permissions/effective`; `POST /api/project/{project_id}/templates/{template_id}/perms` | Project role management requires member-management permission. Template ACL administration requires base resource-management permission; effective permission reads require template visibility. [Project roles](Project-Roles), [global and template roles](Global-Template-Roles). |
| Capability lifecycle | `GET /api/capabilities/totp`; `PUT /api/capabilities/totp`; `GET /api/capabilities/totp/transitions`; `GET /api/capabilities/runtime-secrets`; `PUT /api/capabilities/runtime-secrets` | Built-in administrator plus the feature's lifecycle checks. [TOTP lifecycle](TOTP-Capability-Lifecycle), [runtime secrets](Runtime-Secrets), [capability lifecycle](Capability-Lifecycle). |
| LDAP lifecycle and mappings | `GET /api/capabilities/ldap`; `POST /api/capabilities/ldap/test`; `PUT /api/capabilities/ldap/state`; `POST /api/capabilities/ldap/group-mappings/preview`; `POST /api/capabilities/ldap/group-mappings/apply`; `POST /api/capabilities/ldap/group-mappings/reconcile` | Built-in administrator. [LDAP lifecycle](LDAP-Capability-Lifecycle), [LDAP group mapping](LDAP). |
| OIDC group mappings | `GET /api/capabilities/oidc/group-mapping/providers`; `PUT /api/capabilities/oidc/group-mappings/{mapping_id}`; `POST /api/capabilities/oidc/group-mappings/preview`; `GET /api/capabilities/oidc/group-mappings/assignments` | Built-in administrator; provider and mapping validation remain enforced. [OIDC group mapping](OIDC-Group-Mapping). |
| Account identities and TOTP | `POST /api/user/identities/ldap`; `GET /api/users/{user_id}/identities`; `POST /api/users/{user_id}/2fas/totp`; `POST /api/users/{user_id}/2fas/totp/{totp_id}/confirm` | User-management/own-account middleware plus enrollment and identity checks. [Your account](Your-Account), [authentication](Authentication), [TOTP lifecycle](TOTP-Capability-Lifecycle). |

Registration: [main router][router] and [identity capability routes][identity-routes].

## Secrets and credentials

| Route group | Representative methods and paths | Access and guide |
|---|---|---|
| External secret storages | `GET /api/project/{project_id}/secret_storages`; `POST /api/project/{project_id}/secret_storages`; `PUT /api/project/{project_id}/secret_storages/{storage_id}`; `POST /api/project/{project_id}/secret_storages/{storage_id}/test` | Project resource management, provider validation, and runtime-secret capability checks. [Runtime secrets](Runtime-Secrets), [Key Store](Key-Store). |
| Secret synchronization | `POST /api/project/{project_id}/secret_storages/{storage_id}/sync`; `GET /api/project/{project_id}/secret_storages/{storage_id}/sync/history`; `POST /api/project/{project_id}/environment/{environment_id}/sync` | Project resource management; provider sync mode and explicit operation validation apply. [Secret synchronization](Secret-Synchronization), [variable groups](Variable-Groups). |
| Generated SSH keys | `POST /api/project/{project_id}/keys/generate`; `POST /api/project/{project_id}/keys/{key_id}/rotate` | Project resource management and generated-key constraints. [Generated SSH keys](Generated-SSH-Keys). |
| Global credential grants | `GET /api/global-credentials`; `POST /api/global-credentials/{credential_id}/rotate`; `POST /api/global-credentials/{credential_id}/grants`; `POST /api/global-credentials/{credential_id}/grants/{grant_id}/revoke`; `GET /api/project/{project_id}/granted-credentials` | Separate metadata, rotate, grant, audit, and project-list permissions; listing does not expose credential values. [Global credential grants](Global-Credential-Grants). |
| Credential usage evidence | `GET /api/global-credentials/{credential_id}/usage`; `GET /api/project/{project_id}/tasks/{task_id}/credential-usage` | Global audit permission for global usage; project/task authorization for task-scoped evidence. [Global credential grants](Global-Credential-Grants). |

Registration: [main router][router] and [governance routes][governance-routes].

The retained environment `/sync` route is a compatibility surface; it does not implement remote subtree import. Use individual runtime references for Variable Group secrets and explicit local-key outbound mappings for managed writes.

## Workflows and template sharing

| Route group | Representative methods and paths | Access and guide |
|---|---|---|
| Immutable workflow definitions | `GET /api/project/{project_id}/workflows/{workflow_id}/versions`; `GET /api/project/{project_id}/workflows/{workflow_id}/versions/diff?from=1&to=2`; `POST /api/project/{project_id}/workflows/{workflow_id}/versions/{version_number}/restore` | View permission for history; edit for restoration, plus administer when policies change. [Definition validation and history](Workflow-Editor-Validation). |
| Cross-project template grants | `POST /api/project/{project_id}/templates/{template_id}/versions`; `POST /api/project/{project_id}/templates/{template_id}/cross-project-grants`; `POST /api/project/{project_id}/cross-project-template-grants/{grant_id}/accept`; `POST /api/project/{project_id}/cross-project-template-grants/{grant_id}/revoke` | Base project resource management; publishing also requires template edit. Source/destination ownership and grant state remain authoritative. [Template sharing](Task-Templates#cross-project-template-sharing). |
| Trigger management | `GET /api/project/{project_id}/workflows/{workflow_id}/triggers`; `POST /api/project/{project_id}/workflows/{workflow_id}/triggers`; `POST /api/project/{project_id}/workflows/{workflow_id}/triggers/{trigger_id}/test` | `workflow.administer`, visibility, capability access, and current start permission when firing. [Workflow triggers](Workflow-Triggers). |
| Approval decisions | `GET /api/project/{project_id}/workflow-approvals`; `POST /api/project/{project_id}/workflows/{workflow_id}/runs/{run_id}/approvals/{node_id}` | Current eligibility under the frozen approval role policy; the decision route does not require general workflow visibility. [Workflow approvals](Workflow-Approvals). |
| Run recovery | `POST /api/project/{project_id}/workflows/{workflow_id}/runs/{run_id}/stop`; `POST /api/project/{project_id}/workflows/{workflow_id}/runs/{run_id}/retry-reconcile` | Stop requires visibility and `workflow.stop`; retry requires `workflow.administer`. [Workflow reconciliation](Workflow-Reconciliation). |
| Typed and file artifacts | `GET /api/project/{project_id}/workflows/{workflow_id}/runs/{run_id}/artifacts`; `POST /api/project/{project_id}/workflows/{workflow_id}/runs/{run_id}/file-artifacts`; `GET /api/project/{project_id}/workflows/{workflow_id}/runs/{run_id}/file-artifacts/{artifact_id}/content` | Workflow-run visibility, artifact-specific role restrictions, and current assignment checks for uploads. [Typed artifacts](Workflow-Artifacts), [file artifacts](Workflow-File-Artifacts). |

Registration: [main router][router].

## Runners and high availability

| Route group | Representative methods and paths | Access and guide |
|---|---|---|
| Project runner lifecycle | `GET /api/project/{project_id}/runners/{runner_id}/health`; `GET /api/project/{project_id}/runners/{runner_id}/history`; `POST /api/project/{project_id}/runners/{runner_id}/registration-token`; `POST /api/project/{project_id}/runners/{runner_id}/active` | Project resource management. [Registration](Project-Runner-Registration), [lifecycle](Project-Runner-Lifecycle), [health and history](Project-Runner-Health-History). |
| Cluster diagnostics and drain | `GET /api/cluster`; `GET /api/cluster/nodes/{boot_id}`; `POST /api/cluster/nodes/{boot_id}/draining`; `GET /api/cluster/tasks` | Built-in administrator. [High availability](High-Availability). |
| Task assignment and recovery | `GET /api/project/{project_id}/tasks/{task_id}/runner-attempts`; `GET /api/project/{project_id}/tasks/{task_id}/recovery`; `POST /api/project/{project_id}/tasks/{task_id}/retry-recovery` | Task read/control authorization and workflow-task restrictions when applicable. [Runner reconciliation](Project-Runner-Reconciliation), [HA recovery](High-Availability). |
| Executor policy | `GET /api/runners/docker-policy`; `PUT /api/runners/docker-policy`; `POST /api/runners/docker-policy/test`; `PUT /api/runners/kubernetes-policies/{cluster_alias}` | Built-in administrator; executor capability/policy validation. [Docker executor](Docker-Executor), [Kubernetes executor](Kubernetes-Executor). |
| Executor reconciliation | `GET /api/runners/{runner_id}/docker-reconciliation/diagnostics`; `POST /api/runners/{runner_id}/docker-reconciliation/remediation`; `GET /api/runners/{runner_id}/kubernetes-reconciliation/diagnostics`; `POST /api/runners/{runner_id}/kubernetes-reconciliation/remediation` | Built-in administrator; operations still enforce their remediation contracts. [Docker executor](Docker-Executor), [Kubernetes executor](Kubernetes-Executor). |
| Ansible summary projections | `GET /api/project/{project_id}/tasks/{task_id}/ansible/summary`; `GET /api/project/{project_id}/tasks/{task_id}/ansible/summary/hosts`; `GET /api/project/{project_id}/tasks/{task_id}/ansible/summary/stages`; `GET /api/project/{project_id}/tasks/{task_id}/ansible/summary/errors` | Project/task visibility, including workflow visibility for workflow tasks. [Task summary](Task-Summary). |

Registration: [main router][router].

## Notifications and execution governance

| Route group | Representative methods and paths | Access and guide |
|---|---|---|
| Global audit and export | `GET /api/audit/events`; `GET /api/audit-webhook`; `POST /api/audit-webhook/test`; `POST /api/audit-webhook/signing-secret/stage`; `GET /api/audit-webhook/deliveries/{delivery_id}/attempts` | Global audit reads require `global.audit.read`; webhook administration requires a built-in administrator. [Audit webhook export](Audit-Webhook-Export). |
| Global notification governance | `POST /api/notification-governance/destinations`; `POST /api/notification-governance/rules`; `POST /api/notification-governance/routing/preview`; `GET /api/notification-governance/deliveries`; `POST /api/notification-governance/deliveries/{delivery_id}/retry` | Destination/rule management and retry require `global.system.manage`; preview/history require `global.audit.read`. [Notifications](Notifications). |
| Project notification governance | `POST /api/project/{project_id}/notification-governance/destinations`; `POST /api/project/{project_id}/notification-governance/rules`; `GET /api/project/{project_id}/notification-governance/events`; `POST /api/project/{project_id}/notification-governance/deliveries/{delivery_id}/retry` | Resource management for mutations; resource visibility for event/delivery history. [Notifications](Notifications). |
| Execution preflight | `POST /api/project/{project_id}/tasks/preflight`; `POST /api/project/{project_id}/workflows/{workflow_id}/preflight` | Read and start permissions for the target plus preflight capability read access. [Execution preflight](Execution-Preflight). |
| Deployment windows | `PUT /api/project/{project_id}/deployment-windows`; `POST /api/project/{project_id}/deployment-windows/preview`; `GET /api/project/{project_id}/deployment-windows/status?template_id=1` | Resource management for governance; target read/start access for status/preview, with capability checks. [Deployment windows](Deployment-Windows). |
| Policy guardrails | `PUT /api/policy-guardrails/draft`; `POST /api/policy-guardrails/publish`; `POST /api/project/{project_id}/policy-guardrails/rollback` | Scope-specific manage/rollback permissions and capability access. [Policy guardrails](Policy-Guardrails). |
| Artifact retention | `GET /api/workflow-artifact-retention`; `PUT /api/workflow-artifact-retention`; `PUT /api/project/{project_id}/workflow-artifact-retention` | Global system management for global policy; base project resource management for project policy. [File artifact retention](Workflow-File-Artifacts#retention-governance). |

Registration: [main router][router] and [governance routes][governance-routes].

## Integration and protocol routes

These routes have their own authentication contracts; a normal user API token is not a substitute for a trigger credential, runner token, signing key, or backend alias credential.

| Route group | Representative methods and paths | Contract |
|---|---|---|
| External workflow invocation | `POST /api/workflow-triggers/{project_id}/{workflow_id}/{trigger_id}/api`; `POST /api/workflow-triggers/{project_id}/{workflow_id}/{trigger_id}/webhook` | Opaque API-trigger bearer credential or signed webhook headers, respectively. [Workflow triggers](Workflow-Triggers), [signed webhooks](Signed-Webhooks). |
| Incoming integration aliases | `POST /api/integrations/{integration_alias}` | The integration's configured authentication and matcher/extraction rules. [Integrations](Integrations). |
| Runner registration and transport | `POST /api/internal/runners`; `GET /api/internal/runners`; `PUT /api/internal/runners`; `DELETE /api/internal/runners` | Registration uses the runner registration contract; later calls use runner authentication. These are runner-protocol routes, not project resource-management endpoints. [Project runner registration](Project-Runner-Registration), [Runners](Runners). |
| Terraform state protocol | `GET /api/terraform/{alias}`; `POST /api/terraform/{alias}`; `DELETE /api/terraform/{alias}`; `LOCK /api/terraform/{alias}`; `UNLOCK /api/terraform/{alias}` | Alias-scoped Basic authentication and exact lock identity. [Terraform HTTP state backend](Terraform-State-Backend). |

Registration: [main router][router].

## Source map

The route registration and inherited middleware are authoritative for methods, prefixes, and access entry points:

- [api/router.go][router]: public and authenticated roots; administration; project resources; workflows; runner transport; Terraform backend.
- [api/routes_identity_capabilities_ex.go][identity-routes]: administrator TOTP, LDAP, and OIDC lifecycle/mapping routes.
- [api/routes_governance_ex.go][governance-routes]: notification routing, global credentials, artifact retention, deployment windows, and policy guardrails.
- [api/router_ex.go][wiring]: selected service/controller wiring used by the main router.

For fork feature implementations, follow these interfaces into the module selected by [go.work](https://github.com/freefair/semaphore-ex/blob/develop/go.work), under [test/edition-contract/enhanced](https://github.com/freefair/semaphore-ex/tree/develop/test/edition-contract/enhanced).
Unwired compatibility stubs do not describe the product behavior.

[router]: https://github.com/freefair/semaphore-ex/blob/develop/api/router.go
[identity-routes]: https://github.com/freefair/semaphore-ex/blob/develop/api/routes_identity_capabilities_ex.go
[governance-routes]: https://github.com/freefair/semaphore-ex/blob/develop/api/routes_governance_ex.go
[wiring]: https://github.com/freefair/semaphore-ex/blob/develop/api/router_ex.go
