<a id="product-implementation-slices"></a>

These pages record the implementation sequence and acceptance contracts for Semaphore EX.
See [delivery status](Implementation-Status) for completed work and later additions.
Selection IDs are historical engineering references, not commercial plans.
[ADR 0010](ADR-0010-Single-Product) supersedes dual-edition release assumptions: this branch ships one full-featured product.
Ordinary configuration, permissions and capability lifecycle controls govern optional behavior.

## Table of Contents

- [Delivery Rules](#delivery-rules)
- [Upstream Maintenance](#upstream-maintenance)
- [UI Compatibility Checkpoint](#ui-compatibility-checkpoint)
- [Ordered Slice Index](#ordered-slice-index)
- [Selection Interpretation](#selection-interpretation)
- [Architecture Decisions](#architecture-decisions)
- [Release Gates](#release-gates)

## Delivery Rules

- Implement one slice at a time in the listed order, subject to explicit dependency edges.
- Begin each slice with a failing `/tmp/` reproduction or contract, then move the proven test into the repository.
- Preserve the upstream module seam, but build only the repository-contained full-feature implementation.
- Include every implemented feature without commercial entitlement checks; keep ordinary enablement, authorization, safety, and lifecycle controls.
- Treat SQL as durable authority; Redis coordination never replaces conditional SQL transitions.
- Enforce capabilities and permissions in the backend; UI gating is explanatory only.
- Run every test layer marked Required in the slice document.
- For visible behavior, retain browser evidence in addition to frontend unit tests.
- Port intent and focused tests from old branches; never merge a stale branch wholesale.
- Keep shared upstream views structurally close to their baseline. Put feature-specific
  rendering and API orchestration in focused components behind narrow host hooks.

## Upstream Maintenance

Use the [upstream maintenance runbook](Upstream-Maintenance) when merging upstream changes into this full-product fork from `semaphoreui/semaphore`.
The runbook maps every slice family to its implementation anchors, records conflict-sensitive invariants, and defines the required verification and guarded push sequence.

## UI Compatibility Checkpoint

After Slice 031, the accumulated UI diff was audited against the repository-contained
`origin/develop` baseline at `071b312b8993121a2ce4a34b84c0e12b73477729`.

- Visible surfaces were retained only when a Slice 001–031 interface or acceptance contract names
  them. Runner lifecycle, health, placement, executor-image, task-summary, observability, runtime
  secret, TOTP, LDAP, audit-webhook, and workflow interfaces remain required.
- Enhanced system diagnostics, required TOTP enrollment, runner-attempt details, and secret-storage
  synchronization history were moved into focused components. Their Community host views now
  contain only props, events, and component placement needed for integration.
- The optional responsive rewrite of the existing Task Details tables was removed. Existing
  Community markup and behavior remain the baseline around the retained runner identity and image
  fields.
- The runner page retains its lifecycle and policy hooks because its mutations and observable states
  are direct acceptance requirements; splitting those handlers further would add component seams
  without reducing integration logic in the host.
- Verification includes the host-structure regression contract, 64 focused UI tests, the production
  build, the full-suite baseline comparison, and credential-free browser rendering at desktop and
  mobile widths without horizontal overflow or console errors.

## Ordered Slice Index

| Order | Slice | Selection coverage | Depends on |
|---:|---|---|---|
| 001 | [Core contract](Slice-001-Core-Contract) | D02, F01 | — |
| 002 | [Historical build compatibility](Slice-002-Dual-Build) | F02 | 001 |
| 003 | [Capability lifecycle](Slice-003-Capability-Lifecycle) | F03, F04 | 001–002 |
| 004 | [Migration matrix](Slice-004-Migration-Matrix) | F05 | 001 |
| 005 | [Security and observability baseline](Slice-005-Security-Observability) | F06 | 003–004 |
| 010 | [Project runner registration](Slice-010-Project-Runner-Registration) | P01, P01a | 001–005 |
| 011 | [Runner lifecycle](Slice-011-Runner-Lifecycle) | P01 | 010 |
| 012 | [Runner health and history](Slice-012-Runner-Health-History) | P01b | 010 |
| 013 | [Runner reconciliation](Slice-013-Runner-Reconciliation) | P01c | 010–012 |
| 014 | [Tag placement](Slice-014-Tag-Placement) | P02 | 010–013 |
| 015 | [Executor image](Slice-015-Executor-Image) | P02a | 014 |
| 016 | [Runner secure mode](Slice-016-Runner-Secure-Mode) | P02b | 010, 014 |
| 020 | [Task summary](Slice-020-Task-Summary) | P04 | 001–005 |
| 021 | [Structured file logs](Slice-021-Structured-File-Logs) | P05 | 005 |
| 022 | [Audit webhook export](Slice-022-Audit-Webhook-Export) | P05a | 021 |
| 023 | [Debug log filtering](Slice-023-Debug-Log-Filter) | P05b | 021 |
| 024 | [Vault and OpenBao runtime secrets](Slice-024-Vault-OpenBao-Runtime) | P06 | 003, 005 |
| 025 | [Managed secret storage](Slice-025-Secret-Storage-Management) | P06 | 024 |
| 026 | [TOTP capability lifecycle](Slice-026-TOTP-Capability) | P07 TOTP | 003, 005 |
| 027 | [LDAP capability lifecycle](Slice-027-LDAP-Capability) | P07 LDAP | 003, 005 |
| 030 | [Workflow editor and validation](Slice-030-Workflow-Editor-Validation) | P08a, P08c | 003–005 |
| 031 | [Linear workflow run](Slice-031-Workflow-Linear-Run) | P08b, P08c | 030, 013 |
| 032 | [Conditional parallel workflow](Slice-032-Workflow-Conditional-Parallel) | P08b | 031 |
| 033 | [Workflow artifacts](Slice-033-Workflow-Artifacts) | P08d | 032 |
| 034 | [Workflow parameters and overrides](Slice-034-Workflow-Parameters-Overrides) | P08e, P08f | 031 |
| 035 | [Workflow triggers](Slice-035-Workflow-Triggers) | P08e | 031, 034 |
| 036 | [Workflow approvals](Slice-036-Workflow-Approvals) | P08g | 031 |
| 037 | [Workflow reconciliation](Slice-037-Workflow-Reconciliation) | P08 | 031–036 |
| 040 | [HA cluster dashboard](Slice-040-HA-Cluster-Dashboard) | E01, E01a | 001–005 |
| 041 | [Cross-node coordination](Slice-041-HA-Cross-Node-Coordination) | E01 | 040 |
| 042 | [HA task recovery](Slice-042-HA-Task-Recovery) | E01 | 013, 040–041 |
| 043 | [HA workflow progression](Slice-043-HA-Workflows) | E01 | 037, 040–041 |
| 044 | [HA resilience verification](Slice-044-HA-Resilience) | E01b | 040–043 |
| 045 | [Custom project roles](Slice-045-Project-Roles) | E02 | 003, 005 |
| 046 | [Global and template roles](Slice-046-Global-Template-Roles) | E02 | 045 |
| 047 | [LDAP group mapping](Slice-047-LDAP-Group-Mapping) | E03 | 027, 045–046 |
| 048 | [OIDC group mapping](Slice-048-OIDC-Group-Mapping) | E03 | 045–046 |
| 050 | [Docker executor](Slice-050-Docker-Executor) | E05 | 014–016 |
| 051 | [Docker executor hardening](Slice-051-Docker-Executor-Hardening) | E05 | 050 |
| 052 | [Kubernetes executor](Slice-052-Kubernetes-Executor) | E06 | 014–016 |
| 053 | [Kubernetes executor hardening](Slice-053-Kubernetes-Executor-Hardening) | E06 | 052 |
| 054 | [Workflow RBAC and role approvals](Slice-054-Workflow-RBAC-Approvals) | E07 | 036, 045–048 |
| 055 | [Workflow versions and cross-project references](Slice-055-Workflow-Versions-Cross-Project) | E07 | 037, 046, 054 |
| 056 | [Notification governance](Slice-056-Notification-Governance) | E09 | 022, 046 |
| 057 | [PagerDuty delivery](Slice-057-PagerDuty) | E09 | 056 |
| 058 | [Opsgenie delivery](Slice-058-Opsgenie) | E09 | 056 |
| 059 | [ServiceNow delivery](Slice-059-ServiceNow) | E09 | 056 |
| 060 | [Global credential grants](Slice-060-Global-Credential-Grants) | E10 | 025, 046 |
| 061 | [Credential resolution and audit](Slice-061-Credential-Resolution-Audit) | E10 | 005, 060 |
| 062 | [Server-generated SSH keys](Slice-062-Generated-SSH-Keys) | B04 | 005 |
| 063 | [Template search](Slice-063-Template-Search) | B14 | 005 |
| 064 | [Per-schedule timezones](Slice-064-Schedule-Timezones) | B24 | 004 |
| 070 | [Execution preflight](Slice-070-Preflight-Preview) | X01 | 014–016, 034, 061 |
| 071 | [Deployment windows](Slice-071-Deployment-Windows) | X02 | 035, 046, 064 |
| 072 | [Policy guardrails](Slice-072-Policy-Guardrails) | X03 | 070–071 |
| 073 | [Signed webhooks](Slice-073-Signed-Webhooks) | X09 | 022, 035, 056 |
| 074 | [Artifact retention and provenance](Slice-074-Artifact-Retention) | X10 | 033, 046, 061 |

## Selection Interpretation

The checked E03 parent includes both LDAP and OIDC group mapping because its selected label explicitly names both mechanisms.
The original selection distinguished OIDC login from group mapping. Those historical selection IDs do not impose an OIDC edition gate in the current product.
The unchecked P06b SOPS entry is not planned.
Foundation items lost their checkboxes in the edited selection but remain mandatory because D02 explicitly depends on them.

## Architecture Decisions

- [ADR 0001: Preserve the Replaceable Enhanced Module Boundary](ADR-0001-Module-Boundary)
- [ADR 0002: Make Capabilities Backend-Authoritative](ADR-0002-Backend-Capabilities)
- [ADR 0003: Keep SQL Authoritative and Use Redis for HA Coordination](ADR-0003-SQL-and-Redis)
- [ADR 0005: Snapshot and Reconcile Workflow Runs](ADR-0005-Workflow-Snapshots)
- [ADR 0006: Resolve Secret References at Execution Time](ADR-0006-Runtime-Secrets)
- [ADR 0007: Generate Executor Workloads from Policy](ADR-0007-Executor-Policy)
- [ADR 0008: Use IANA Schedule Timezones and Backend Occurrences](ADR-0008-Schedule-Timezones)
- [ADR 0009: Store Initial Bounded Artifacts in SQL](ADR-0009-Artifact-Storage)

[ADR 0004](ADR-0004-Terraform-State) covers the Terraform state backend added with provider integration.

## Release Gates

A slice enters Ready only after its source branch, database matrix, deployment target, and capability rollout state are recorded.
A slice is Done only when its acceptance criteria and every Required test layer are green in a current run, the relevant UI path has browser evidence, documentation is updated, and a focused diff review finds no unrelated changes.
