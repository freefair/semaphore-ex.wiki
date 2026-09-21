<a id="product-capabilities"></a>

Semaphore EX ships one full-featured product.
Implemented features are included without a license key, subscription, quota, or upgrade.
Configuration, project permissions, safety policies, and operational state still control access and execution.

<a id="feature-matrix"></a>

## Feature matrix

| Feature | Availability |
|---|---|
| [AWS Secrets Manager storage](Secrets-AWS-Secrets-Manager) | Not implemented |
| [Devolutions Server storage](Secrets-Devolutions-Server) | Not implemented |
| [Docker executor](Task-Templates#executor-image-docker-and-kubernetes-runners) | Included |
| [Environment and file secret sources](Environment-and-File-Secrets) | Included |
| [Extended RBAC and custom roles](Teams#extended-rbac-enterprise) | Included |
| [External secret storages](Key-Store#secret-storages) | Included |
| [HashiCorp Vault storage](Secrets-Hashicorp-Vault) | Included |
| [High availability](High-Availability) | Included |
| [Kubernetes executor](Task-Templates#executor-image-docker-and-kubernetes-runners) | Included |
| [OpenBao storage](Secrets-OpenBao) | Included |
| [Project runners](Project-Runners) | Included |
| [Runner tags](Runners) | Included |
| [Secret sync from external storages](Secret-Synchronization) | Included |
| [Structured and syslog logging](Logs) | Included |
| [Task summary](Tasks#task-window) | Included |
| [Terraform HTTP state backend](Terraform-State-Backend) | Included |
| [Workflows](Workflows) | Included |

Vault and OpenBao are the supported managed secret-storage providers.
The [Terraform HTTP state backend](Terraform-State-Backend) supports encrypted versions and durable locks.
AWS Secrets Manager and Devolutions Server are not implemented in this product.

<a id="how-editions-are-marked"></a>

## Feature availability

An included feature may require an administrator to enable and configure it.
See the individual feature guide for its permissions and setup requirements.
