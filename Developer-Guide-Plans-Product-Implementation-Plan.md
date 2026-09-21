<a id="product-implementation-plan"></a>

Semaphore EX ships one full-featured product. Implemented features are included without commercial plans, activation or subscription quotas.
Configuration, authorization and operational readiness determine whether a feature can run.

This page replaces the initial delivery-model comparison. The implementation record is maintained in the [slice index](Developer-Guide-Plans-Implementation-Slices) and [delivery status](Developer-Guide-Plans-Implementation-Slices-STATUS).

## Architecture

The committed Go Workspace selects the repository-contained implementation behind the existing `pro_interfaces` contracts.
Shared types, routes and migrations remain in the root module; feature implementations remain behind that module boundary.
The `pro/` import path and disabled upstream implementation are compatibility details, not separate supported products.
SQL is the durable authority; Redis supports coordination where configured.

See [the product build model](Developer-Guide-Product-Builds), [module contracts](Developer-Guide-Enhanced-Module-Contract), and [ADR 0010](Developer-Guide-Adr-0010-Ship-One-Full-Featured-Product).

## Capabilities and delivery

Use [Product capabilities](Product-Capabilities) for the supported feature overview and the [configuration reference](Reference-Configuration) for configuration parameters.
The [implementation slices](Developer-Guide-Plans-Implementation-Slices) retain detailed acceptance criteria and dependencies for runners, workflows, roles, secrets, high availability, auditing and execution policy.
The [delivery status](Developer-Guide-Plans-Implementation-Slices-STATUS) records later additions and completed work; old selection checkboxes are not an availability matrix.

## Maintenance

Follow the [upstream maintenance runbook](Developer-Guide-Plans-Implementation-Slices-Upstream-Maintenance) for contract changes and merges.
Preserve shipped migrations, backend permissions and configured feature controls.
Edit the [Wiki documentation](Developer-Guide-Documentation) directly when behavior changes.

<a id="table-of-contents"></a>
<a id="outcome"></a>
<a id="evidence-snapshot"></a>
<a id="feasibility-conclusion"></a>
<a id="delivery-options"></a>
<a id="target-architecture"></a>
<a id="decisions-required-before-implementation"></a>
<a id="delivery-sequence"></a>
<a id="foundation-plan"></a>
<a id="f01--executable-communityenhanced-contract-suite"></a>
<a id="f02--reproducible-build-and-test-matrix"></a>
<a id="f03--backend-authoritative-capability-service"></a>
<a id="f04--disabled-upgrade-and-downgrade-semantics"></a>
<a id="f05--database-compatibility-and-migration-policy"></a>
<a id="f06--security-and-observability-baseline"></a>
<a id="pro-capability-plans"></a>
<a id="p01-and-p02--project-runners-registration-and-placement"></a>
<a id="p03--terraformopentofu-http-backend"></a>
<a id="p04--task-execution-summaries"></a>
<a id="p05--file-and-structured-log-export"></a>
<a id="p06--vault-and-openbao-secret-storage"></a>
<a id="p07--authentication-capability-enforcement"></a>
<a id="p08--project-workflows"></a>
<a id="p09--usage-accounting-and-configurable-limits"></a>
<a id="enterprise-capability-plans"></a>
<a id="e01--active-active-high-availability"></a>
<a id="e02-and-e03--custom-roles-and-identity-mapping"></a>
<a id="e04--aws-azure-and-devolutions-secret-providers"></a>
<a id="e05-and-e06--docker-and-kubernetes-executors"></a>
<a id="e07--enterprise-workflow-controls"></a>
<a id="e08--air-gapped-and-multi-instance-entitlements"></a>
<a id="e09-and-e10--governance-notification-and-secret-audit"></a>
<a id="existing-backlog-plans"></a>
<a id="additional-capability-plans"></a>
<a id="testing-and-verification-strategy"></a>
<a id="migration-and-rollout-strategy"></a>
<a id="risks"></a>
<a id="definition-of-ready"></a>
<a id="definition-of-done"></a>
<a id="source-map"></a>
