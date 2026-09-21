<a id="product-capabilities"></a>

Semaphore EX ships one full-featured product.
Implemented features are included without a license key, subscription, quota, or upgrade.
Configuration, project permissions, safety policies, and operational state still control access and execution.

<a id="feature-matrix"></a>

## Feature matrix

| Feature | Availability |
|---|---|
| [AWS Secrets Manager storage](User-Guide-Key-Store-Aws-Secrets-Manager) | Not implemented |
| [Devolutions Server storage](User-Guide-Key-Store-Devolutions-Server) | Not implemented |
| [Docker executor](User-Guide-Task-Templates#executor-image-docker-and-kubernetes-runners) | Included |
| [Environment and file secret sources](User-Guide-Key-Store-Env-And-File-Sources) | Included |
| [Extended RBAC and custom roles](User-Guide-Team#extended-rbac-enterprise) | Included |
| [External secret storages](User-Guide-Key-Store#secret-storages) | Included |
| [HashiCorp Vault storage](User-Guide-Key-Store-Hashicorp-Vault) | Included |
| [High availability](Admin-Guide-Ha) | Included |
| [Kubernetes executor](User-Guide-Task-Templates#executor-image-docker-and-kubernetes-runners) | Included |
| [OpenBao storage](User-Guide-Key-Store-Openbao) | Included |
| [Project runners](User-Guide-Projects-Runners) | Included |
| [Runner tags](Admin-Guide-Runners) | Included |
| [Secret sync from external storages](User-Guide-Key-Store-Secret-Sync) | Included |
| [Structured and syslog logging](Admin-Guide-Logs) | Included |
| [Task summary](User-Guide-Tasks#task-window) | Included |
| [Terraform HTTP state backend](User-Guide-Apps-Terraform-States) | Included |
| [Workflows](User-Guide-Workflows) | Included |

Vault and OpenBao are the supported managed secret-storage providers.
The [Terraform HTTP state backend](User-Guide-Apps-Terraform-States) supports encrypted versions and durable locks.
AWS Secrets Manager and Devolutions Server are not implemented in this product.

<a id="how-editions-are-marked"></a>

## Feature availability

An included feature may require an administrator to enable and configure it.
See the individual feature guide for its permissions and setup requirements.
