## Status

Accepted.

## Context

Upstream adds workflow action grants, project-wide read permission, backup format 4, and migrations `2.20.17` and `2.20.18`.
Its project bits `16`, `32`, `64`, and `128` already mean different things in Semaphore EX.
Its numeric role foreign keys also differ from the immutable EX role IDs and virtual built-in role references.
Copying the upstream masks would reinterpret existing privileges.

## Decision

### Stable permission identities

Preserve every shipped EX bit and role identity.
Use `1048576` for `project.read` and `2097152` for `workflow.approve`.
The upstream run-workflow name aliases the existing EX start bit `128`; edit remains `64`.
Existing task-group bits remain part of the known EX project mask; backup validation preserves these implemented privileges.
Template actions retain their separate read/run/edit/delete bits `1/2/4/8`, explicit denies, and revision checks.
The template editor submits zero in the legacy `permissions` field when using explicit allow/deny masks, so clearing every override restores inheritance rather than reviving an old compatibility projection. API clients using explicit masks follow the same rule.
Global permissions remain a separate authority.

Workflow grants are stored against one workflow and an immutable role ID.
They supply visibility, start, edit, or approval permission on that workflow.
The existing EX workflow access policy, immutable run policy, approval role snapshot, separation of duties, capability state, and lifecycle checks still restrict the result.
Only workflow administrators manage workflow grants; edit permission alone cannot change its own authorization.
Workflow grant mutation and approval submission serialize through the existing authorization lock order.

Project-wide read gates general resource collections; the existing resource-view, workflow-view and explicit template controls remain independent.
A project-read grant alone does not override a template deny or workflow policy.
A member without it can see explicitly granted templates or workflows, subject to EX denies and workflow policies.
An object grant does not grant access to the project's repository, inventory, environment, or settings collections. Reading a template's schedules also requires the member's base project-read permission.
Task details, lists, task-event entries, and live task updates retain the same template and workflow visibility boundaries.
Template and workflow content reads return not-found for hidden objects. Mutations retain their action-specific authorization errors. Template ACL management remains independently authorized, so a manager can read the grant revision needed to undo an explicit read-deny.
Task log/status recipients are checked at each delivery, including after a grant is revoked.
The SQL store batches current membership, role and object-grant reads for each delivery, then applies the same deny and workflow-policy rules. Managed LDAP/OIDC workflow assignments use the canonical resolver so stale provenance cannot regain access. This avoids a persistent authorization cache.
Task event feeds filter visibility before enrichment and the response count. Bounded requests scan descending event-ID pages of 200 rather than loading the full history. An inaccessible workflow identity hides that workflow task without failing otherwise-readable template-task lists; database transport errors still propagate.
A full-project backup is denied if its actor cannot read every included template and workflow; it is not an alternate route to hidden definitions.

### Canonical new migrations

Keep the new upstream IDs `2.20.17` and `2.20.18`, adapting their SQL before first publication.
The workflow grant table stores EX string role IDs; built-ins remain virtual, and application validation enforces role scope.
Migration 17 preserves existing approval-policy eligibility by adding the new explicit approval bit to existing roles.
Migration 18 preserves existing project visibility with the new read bit.
Neither migration writes upstream numeric bits into EX template allow/deny fields.
Previously shipped migrations and all EX migration identities remain unchanged.

### Backup provenance and round trips

New EX exports use `version: 4` and `permission_schema: semaphore-ex`.
They retain immutable role references, explicit template allow/deny masks, and workflow grants, remapping project role IDs on restore.
Their permission masks are already EX values and are not lifted or translated.
EX exports are intended for Semaphore EX destinations only; upstream import compatibility is one-way.
An upstream server does not understand the EX schema marker and must not be used to restore an EX export.
Workflow grants to existing instance roles resolve by exact immutable ID; an absent role is reported for explicit reassignment, never matched to a coincidental slug.
The pre-existing legacy EX template-global-role fallback remains as documented in ADR0042.

Legacy EX files omit the version.
Their original EX bits remain unchanged, while read and approval defaults receive the same additions as migration 17/18.
Upstream files explicitly identify versions 2, 3, or 4 and omit the EX schema marker.
Their project, template, and workflow masks are translated independently; version 2 receives historical workflow defaults and versions before 4 receive historical read defaults.
Unknown schemas and unsupported versions fail before persistence.
The explicit EX schema marker is valid only with version 4; it cannot invoke legacy defaults through a missing or older version.

Upstream slug references bind only to roles in that file or virtual built-ins.
A coincidental custom role slug in the destination instance never receives an automatic grant.
Unresolved grants appear in the restore result for explicit assignment.
Explicit template denies survive EX export and restore.

## Alternatives

Replacing the EX permission model with upstream numeric masks would change authorization and destroy existing role identity contracts.
Retaining only the old EX side would omit workflow grants and narrow object visibility.
Explicit translation at import boundaries and adapted new migrations preserve both feature sets.

### Polymorphic survey defaults

Survey defaults retain their string, string-array, or absent-value wire contract.
The Swagger 2 property remains untyped because that format cannot express the primitive union.
It omits `x-nullable`: the pinned Dredd parser converts that marker on an untyped property into a null-only constraint and rejects valid scalar and list defaults.
A scalar example `"3"` matches the integer-variable example and keeps generated API requests valid without narrowing the response schema.
The Go decoder and survey validator continue enforcing the actual accepted types and variable-specific rules.

## Verification contract

Test old and new backup schemas, actual SQL export/restore, permission-bit collisions, explicit template denies, immutable role remapping, workflow grant scope, approval policy and separation of duties, hidden task visibility, and concurrent authorization changes.
Run forward/rollback database checks, the complete retained local gates, independent reviews, desktop/mobile browser flows, and exact-published-commit CI.
