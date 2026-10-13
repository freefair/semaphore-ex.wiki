Feature availability and feature enablement are separate. An included feature can still require configuration, permissions or an administrator-controlled lifecycle state.

- [Reported feature flags](#reported-feature-flags)
- [Startup enable switches](#startup-enable-switches)
- [Authentication and security options](#authentication-and-security-options)
- [Runner and process options](#runner-and-process-options)
- [Compatibility flags](#compatibility-flags)
- [Logger options](#logger-options)
- [Backend capabilities](#backend-capabilities)
- [Other activation controls](#other-activation-controls)

## Reported feature flags

`GET /api/info` returns these twelve fields in `features` for the current Semaphore EX implementation.
They describe included functionality and are not editable configuration keys or environment variables.
`true` does not mean the feature is configured or active on the instance.

| Flag | Reported value | Feature and effective control |
|---|---|---|
| `audit_log_filters` | `true` | [Audit browser filters and CSV/JSONL export](Audit-Log#browse-and-export-events): built-in administrator access to retained canonical events. |
| `project_runners` | `true` | [Project runners](Project-Runners): registration, runner enabled state and project permissions. |
| `terraform_backend` | `true` | [Terraform HTTP state backend](Terraform-State-Backend): state aliases, credentials and permissions. |
| `task_summary` | `true` | [Task summaries](Tasks#task-window): results from supported task execution. |
| `secret_storages` | `true` | [External secret storage](Key-Store#secret-storages): configured storage and the runtime-secret lifecycle. |
| `secret_storage_management` | `true` | [Secret synchronization](Secret-Synchronization): Vault/OpenBao storage configuration and write permissions. |
| `secret_storage_management_ex` | `false` | [Secret-storage providers](Key-Store#secret-storages): AWS Secrets Manager, Azure Key Vault and Devolutions management are not implemented; no setting enables them. |
| `custom_roles_management` | `true` | [Roles and permissions](Roles-and-Permissions): role definitions, assignments and administrator/project permissions. |
| `high_availability` | `true` | [High availability](High-Availability): activate with `ha.enabled` and configure SQL, Redis and node identity. |
| `workflows` | `true` | [Workflows](Workflows): definitions, permissions, triggers and execution policy. |
| `docker_executor` | `true` | [Docker executor](Docker-Executor): runner executor selection and delivered execution policy. |
| `k8s_executor` | `true` | [Kubernetes executor](Kubernetes-Executor): runner executor selection and cluster configuration. |

The administrator's System Information dialog reads `GET /api/admin/info` instead.
Its `features.non_admin_can_create_project` is the current startup setting of that name, documented below; it is not an additional member of `/api/info.features`.

## Startup enable switches

Change these in the [configuration file](Configuration-File) or through the listed [environment variable](Environment-Variables), then restart the relevant server or runner.
The default column describes an omitted setting, not the current value on an existing installation.

| Configuration key | Environment variable | Default | Feature and effect |
|---|---|---|---|
| `tls.enabled` | `SEMAPHORE_TLS_ENABLED` | `false` | [HTTPS](Security-Network): enable the server TLS listener; configure certificate and key. |
| `ha.enabled` | `SEMAPHORE_HA_ENABLED` | `false` | [High availability](High-Availability): enable cluster coordination. |
| `audit.enabled` | `SEMAPHORE_AUDIT_ENABLED` | `false` | [Audit log](Audit-Log): record SQL events and start configured TLS Syslog and HTTPS HEC exporters; requires an instance ID. |
| `metrics.enabled` | `SEMAPHORE_METRICS_ENABLED` | `false` | [Metrics](Metrics): expose the Prometheus endpoint. |
| `jwt.enabled` | `SEMAPHORE_JWT_ENABLED` | `false` | [Task JWTs](Task-JWTs): publish JWKS and permit issuance for templates that also enable JWTs. |
| `ldap_enable` | `SEMAPHORE_LDAP_ENABLE` | `false` | [LDAP](LDAP): enable the legacy flat LDAP configuration; database-managed providers have separate lifecycle controls. |
| `password_login_disable` | `SEMAPHORE_PASSWORD_LOGIN_DISABLED` | `false` | [Local accounts](Local-Accounts): disable ordinary password login when `true`. Managed LDAP recovery-administrator rules remain separate. |
| `non_admin_can_create_project` | `SEMAPHORE_NON_ADMIN_CAN_CREATE_PROJECT` | `false` | [Projects](Projects): permit project creation by non-administrators. |
| `teams.invites_enabled` | `SEMAPHORE_TEAMS_INVITES_ENABLED` | `false` | [Teams](Teams): show invitation controls; backend authorization still applies. |
| `apps.<id>.active` | Member of `SEMAPHORE_APPS` | `false` for an explicit entry | [Applications](Applications): make the configured application available in the UI. Automatically discovered installed applications are added as active. |
| `runner.enabled` | `SEMAPHORE_RUNNER_ENABLED` | `false` | [Runner registration](Project-Runner-Registration): initialize the registered runner's enabled state; does not start or stop its process. |
| `email_alert` | `SEMAPHORE_EMAIL_ALERT` | `false` | [Email notifications](Notifications-Email): enable the channel; SMTP configuration and alert selection are also required. |
| `telegram_alert` | `SEMAPHORE_TELEGRAM_ALERT` | `false` | [Telegram notifications](Notifications-Telegram): enable the channel with its configured bot and chat. |
| `slack_alert` | `SEMAPHORE_SLACK_ALERT` | `false` | [Slack notifications](Notifications-Slack): enable the channel with its configured webhook. |
| `rocketchat_alert` | `SEMAPHORE_ROCKETCHAT_ALERT` | `false` | [Rocket.Chat notifications](Notifications-RocketChat): enable the channel with its configured webhook. |
| `microsoft_teams_alert` | `SEMAPHORE_MICROSOFT_TEAMS_ALERT` | `false` | [Microsoft Teams notifications](Notifications-Microsoft-Teams): enable the channel with its configured webhook. |
| `dingtalk_alert` | `SEMAPHORE_DINGTALK_ALERT` | `false` | [DingTalk notifications](Notifications-DingTalk): enable the channel with its configured webhook. |
| `gotify_alert` | `SEMAPHORE_GOTIFY_ALERT` | `false` | [Gotify notifications](Notifications-Gotify): enable the channel with its configured URL and application credential. |
| `syslog.enabled` | `SEMAPHORE_SYSLOG_ENABLED` | `false` | [Syslog](Logs): send records to the configured syslog destination. |
| `log.events.enabled` | `SEMAPHORE_EVENT_LOG_ENABLED` | `false` | [Event logs](Logs): enable file export; requires `format: json` and a logger filename. |
| `log.tasks.enabled` | `SEMAPHORE_TASK_LOG_ENABLED` | `false` | [Task logs](Logs): enable file export; requires `format: json` and a task or result logger destination. |
| `log.debug.enabled` | `SEMAPHORE_DEBUG_LOG_ENABLED` | `false` | [Debug logs](Debug-Log-Filtering): enable export; requires JSON format and a destination. `log.debug_filter` selects sources. |

## Authentication and security options

These boolean options change the behavior of an enabled feature; they do not select a product edition.
For `<id>` entries, set the member in the configuration file or in the parent JSON environment value. There is no individual environment variable for that member.

| Configuration key | Environment variable | Default | Feature and effect |
|---|---|---|---|
| `ldap_needtls` | `SEMAPHORE_LDAP_NEEDTLS` | `false` | [LDAP](LDAP): use TLS for the legacy LDAP connection. |
| `ldap_tls_skip_verify` | `SEMAPHORE_LDAP_TLS_SKIP_VERIFY` | `false` | [LDAP](LDAP): skip certificate verification for legacy LDAP when `true`. |
| `ldap_providers.<id>.need_tls` | Member of `SEMAPHORE_LDAP_PROVIDERS` | `false` | [LDAP](LDAP): TLS for a legacy configured provider; does not activate a database-managed provider. |
| `ldap_providers.<id>.tls_skip_verify` | Member of `SEMAPHORE_LDAP_PROVIDERS` | `false` | [LDAP](LDAP): skip certificate verification for the legacy configured provider when `true`. |
| `oidc_providers.<id>.group_claim_case_insensitive` | Member of `SEMAPHORE_OIDC_PROVIDERS` | `false` | [OIDC group mapping](OIDC-Group-Mapping): normalize group claims to lowercase before matching. |
| `oidc_providers.<id>.return_via_state` | Member of `SEMAPHORE_OIDC_PROVIDERS` | `true` | [OpenID Connect](OpenID-Connect): carry the return path in OAuth state. Default loading treats `false` as unset, so an explicit `false` is replaced by `true`. |
| `oidc_providers.<id>.require_verified_email` | Member of `SEMAPHORE_OIDC_PROVIDERS` | `false` | [OpenID Connect](OpenID-Connect): require `email_verified=true` for email matching. With `false`, an absent claim is accepted but an explicitly false claim is rejected. |
| `email_secure` | `SEMAPHORE_EMAIL_SECURE` | `false` | [Email notifications](Notifications-Email): select authenticated SMTP; email_tls chooses direct TLS versus the SMTP/STARTTLS path. |
| `email_tls` | `SEMAPHORE_EMAIL_TLS` | `false` | [Email notifications](Notifications-Email): use direct TLS when email_secure is also true. |
| `ha.redis.tls` | `SEMAPHORE_HA_REDIS_TLS` | `false` | [High availability](High-Availability): TLS for Redis. |
| `ha.redis.tls_skip_verify` | `SEMAPHORE_HA_REDIS_TLS_SKIP_VERIFY` | `false` | [High availability](High-Availability): skip Redis certificate verification when `true`. |

## Runner and process options

| Configuration key | Environment variable | Default | Feature and effect |
|---|---|---|---|
| `runner.one_off` | `SEMAPHORE_RUNNER_ONE_OFF` | `false` | [Runners](Runners): use one-off runner execution and exit behavior. |
| `runner.connection.skip_tls_verify` | `SEMAPHORE_RUNNER_SKIP_TLS_VERIFY` | `false` | [Runner connections](Runners): skip server certificate verification when `true`. |
| `runner.executor.docker.tls_verify` | `SEMAPHORE_RUNNER_DOCKER_TLS_VERIFY` | `false` | [Docker executor](Docker-Executor): verify TLS certificates for a TCP Docker connection. |
| `process.no_new_privs` | `SEMAPHORE_PROCESS_NO_NEW_PRIVS` | `false` | [Process isolation](Security): prevent wrapped processes from gaining new privileges. |
| `process.app_namespaces.user` | `SEMAPHORE_PROCESS_APP_NS_USER` | `false` | [Process isolation](Security): isolate user and group identities. |
| `process.app_namespaces.mount` | `SEMAPHORE_PROCESS_APP_NS_MOUNT` | `false` | [Process isolation](Security): isolate mounts. |
| `process.app_namespaces.pid` | `SEMAPHORE_PROCESS_APP_NS_PID` | `false` | [Process isolation](Security): isolate process IDs. |
| `process.app_namespaces.ipc` | `SEMAPHORE_PROCESS_APP_NS_IPC` | `false` | [Process isolation](Security): isolate IPC. |
| `process.app_namespaces.uts` | `SEMAPHORE_PROCESS_APP_NS_UTS` | `false` | [Process isolation](Security): isolate hostname and domain. |

## Compatibility flags

These accepted parameters do not all control the current implementation. Their effect is stated individually.

| Configuration key | Environment variable | Default | Feature and current behavior |
|---|---|---|---|
| `mfa.totp.enabled` | `SEMAPHORE_TOTP_ENABLED` | `false` | [TOTP](TOTP-Capability-Lifecycle): compatibility field; the persisted TOTP lifecycle controls enrollment and enforcement. |
| `mfa.totp.allow_recovery` | `SEMAPHORE_TOTP_ALLOW_RECOVERY` | `false` | [TOTP recovery](TOTP-Capability-Lifecycle): compatibility field; recovery follows the enrollment lifecycle. |
| `mfa.email.enabled` | `SEMAPHORE_EMAIL_2TP_ENABLED` | `false` | [Authentication](Authentication): exposed as compatibility metadata; email MFA is not wired in this implementation. |
| `mfa.email.allow_login_as_external_user` | `SEMAPHORE_EMAIL_2TP_ALLOW_LOGIN_AS_EXTERNAL_USER` | `false` | [Authentication](Authentication): no runtime effect. |
| `mfa.email.allow_create_external_user` | `SEMAPHORE_EMAIL_2TP_ALLOW_CREATE_EXTERNAL_USER` | `false` | [Authentication](Authentication): no runtime effect. |
| `mfa.email.disable_for_oidc` | `SEMAPHORE_EMAIL_2TP_DISABLE_FOR_OIDC` | `false` | [Authentication](Authentication): no runtime effect. |
| `teams.members_can_leave` | `SEMAPHORE_TEAMS_MEMBERS_CAN_LEAVE` | `false` | [Teams](Teams): accepted for compatibility; no current runtime consumer. |
| `runner.executor.docker.privileged` | `SEMAPHORE_RUNNER_DOCKER_PRIVILEGED` | `false` | [Docker executor](Docker-Executor): privileged execution is rejected; `false` is the only supported value. |
| `use_remote_runner` | `SEMAPHORE_USE_REMOTE_RUNNER` | `false` | [Runners](Runners): deprecated fallback for effective global-runner selection when `runners.default_global_runners_mode` does not select `disable`, `prefer` or `require`. |

`SEMAPHORE_RECAPTCHA_ENABLED` is declared in an unused type, but is not a supported startup input. It cannot enable reCAPTCHA. See [unwired declarations](Configuration-Schemas#unwired-source-declarations).

## Logger options

The external logger schema adds these boolean fields, all defaulting to `false`. They have no individual environment bindings; supply them in the parent logger object.

| Configuration key | Feature and effect |
|---|---|
| `log.events.logger.localtime` | [Event logs](Logs): local time in rotated filenames. |
| `log.events.logger.compress` | [Event logs](Logs): gzip rotated files. |
| `log.tasks.logger.localtime` | [Task logs](Logs): local time in rotated filenames. |
| `log.tasks.logger.compress` | [Task logs](Logs): gzip rotated files. |
| `log.tasks.result_logger.localtime` | [Task result logs](Logs): local time in rotated filenames. |
| `log.tasks.result_logger.compress` | [Task result logs](Logs): gzip rotated files. |
| `log.debug.logger.localtime` | [Debug logs](Debug-Log-Filtering): local time in rotated filenames. |
| `log.debug.logger.compress` | [Debug logs](Debug-Log-Filtering): gzip rotated files. |

See [logger objects](Configuration-Schemas#logger-objects) for the complete schema.

## Backend capabilities

These ten IDs are returned in the capability snapshot on `/api/info`. They are not startup keys and have no generic `SEMAPHORE_<CAPABILITY>_ENABLED` environment variable.
The listed initial states apply when no feature-specific saved configuration overrides them. Permissions and resource policies still apply.

| Capability ID | Initial state | Feature and control |
|---|---|---|
| `project_runners` | `active` | [Project runners](Project-Runners): runner registration, enabled state, project scope and permissions. |
| `runtime_secrets` | `active` | [Runtime secrets](Runtime-Secrets): administrator configuration at `/api/capabilities/runtime-secrets`. `active` allows read/write/execute; `read_only` allows read/execute; `disabled` or expiry retains read only. |
| `totp` | `disabled` | [TOTP lifecycle](TOTP-Capability-Lifecycle): administrator rollout states `disabled`, `shadow`, `optional`, `required_selected` and `required`. |
| `ldap` | `active`; new managed providers start `disabled` | [LDAP lifecycle](LDAP-Capability-Lifecycle): provider states `disabled`, `shadow`, `selected_users` and `active`. |
| `workflow_triggers` | `active` | [Workflow triggers](Workflow-Triggers): trigger configuration, lifecycle and permissions. |
| `project_roles` | `active` | [Project roles](Project-Roles): role and membership rules. |
| `execution_preflight` | `active` | [Execution review](Execution-Review): execution authorization and reviewed plans. |
| `deployment_windows` | `active` | [Deployment windows](Deployment-Windows): project schedules and admission policy. |
| `policy_guardrails` | `active` | [Policy guardrails](Policy-Guardrails): configured policy rules. |
| `lifecycle_test` | `disabled` | [Lifecycle contract fixture](Capability-Lifecycle): administrator-only test capability, not a product feature switch. |

## Other activation controls

Some features use configured objects or modes instead of boolean startup flags:

| Control | Feature |
|---|---|
| `runner.executor.type`: `local`, `docker`, `k8s` | [Runner execution](Runners): choose the executor; configure its infrastructure and policy separately. |
| `runners.default_global_runners_mode`: empty, `disable`, `prefer`, `require` | [Runner selection](Runners): control default remote execution. prefer and require both enable it; eligible project runners still precede global runners. |
| `oidc_providers` | [OpenID Connect](OpenID-Connect): configure providers; there is no global OIDC enable boolean. |
| Audit export endpoint, signing credential and `paused` state | [Audit webhook export](Audit-Webhook-Export): configured and paused/resumed through the administrator UI/API. |
| Per-template JWT enablement | [Task JWTs](Task-JWTs): required in addition to `jwt.enabled`. |
| Per-project/template/task alert selection | [Notifications](Notifications): channel enablement alone does not select which tasks send alerts. |
| Project resource state, trigger state and execution policy | [Workflows](Workflows), [deployment windows](Deployment-Windows), [guardrails](Policy-Guardrails) and [runners](Project-Runners): managed through their respective UI/API. |
| `encryption.keys_poll_interval: '0'` | [Encryption key rotation](Security-Encryption): disable polling; SIGHUP can still request a reload. |

CLI action flags and container setup/migration switches are documented in [CLI commands](CLI-Commands) and [container bootstrap settings](Configuration-Schemas#container-bootstrap-settings).

## Source references

- [Feature response schema](https://github.com/freefair/semaphore-ex/blob/develop/pro_interfaces/featues.go) and [selected feature implementation](https://github.com/freefair/semaphore-ex/blob/develop/test/edition-contract/enhanced/pkg/features/features.go).
- [Startup configuration](https://github.com/freefair/semaphore-ex/blob/develop/util/config.go), [authentication metadata](https://github.com/freefair/semaphore-ex/blob/develop/util/config_auth.go) and [debug logging configuration](https://github.com/freefair/semaphore-ex/blob/develop/util/config_ex.go).
- [Capability IDs](https://github.com/freefair/semaphore-ex/blob/develop/pro_interfaces/capabilities.go), [runtime-secret ID](https://github.com/freefair/semaphore-ex/blob/develop/pro_interfaces/runtime_secret.go) and [capability resolution](https://github.com/freefair/semaphore-ex/blob/develop/test/edition-contract/enhanced/pkg/features/capabilities.go).
