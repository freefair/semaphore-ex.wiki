<a id="admin"></a>

Instance administration manages users, global resources and the operational state shared by projects.
Built-in administrators have full access; delegated global roles grant only their configured permissions.
Project roles remain separate from instance permissions.

| Operation | Guide |
|---|---|
| Create/update accounts, API tokens and TOTP recovery | [Manage users](Manage-Users), [CLI users](CLI-Users) |
| Delegate global permissions | [Global roles](Global-Template-Roles) |
| Configure startup values and feature controls | [Configuration](Configuration), [Feature flags](Feature-Flags) |
| Register runners and manage execution policy | [Manage runners](Manage-Runners), [Docker](Docker-Executor), [Kubernetes](Kubernetes-Executor) |
| Inspect server/task logs, metrics and audit delivery | [Logs](Logs), [Metrics](Metrics), [Audit webhooks](Audit-Webhook-Export) |
| Configure incident destinations and inspect delivery | [Notification governance](Notification-Governance) |
| Operate an HA cluster, drain nodes or investigate recovery | [High availability](High-Availability) |
| Rotate encryption keys and verify bounded CLI coverage | [Encryption](Security-Encryption), [CLI vaults](CLI-Vaults) |
| Back up/export a project or migrate a database | [CLI projects](CLI-Projects), [CLI migrations](CLI-Migrations) |

Use System Information for instance diagnostics and effective capability state.
Back up the shared database and required encryption keys before upgrades; project exports are not a substitute for a complete instance backup.
Keep the configuration and key material consistent across HA nodes, with a unique configured node ID for each process location.
