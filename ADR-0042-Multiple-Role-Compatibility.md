## Status

Accepted.

## Context

Upstream introduces multiple roles per project member, numeric role keys, and canonical migrations `2.20.12` and `2.20.13`.
Its table replacement removes columns that Semaphore EX already uses for immutable role identities, optimistic concurrency, global delegation, explicit template denies, and directory-managed assignment ownership.
Adopting that replacement directly would change authorization contracts beyond the scope of a compatibility merge.

## Decision

Keep the incoming migration identities in the upstream registry and adapt their new implementation to the EX schema.
Preserve every shipped upstream and EX migration and its checksum.
Retain the existing immutable string role IDs, role and membership revisions, global assignments, and template override records.
Legacy slugs remain globally unique internal compatibility keys; project custom roles use generated immutable IDs rather than independently editable scoped slugs.
Distinct projects may reuse display names while their immutable identities and legacy keys remain distinct.
Represent multiple project-role assignments with an additional relation, including ownership information for managed grants.
The maintenance inventory records the incoming migrations' adaptations explicitly.
Rollback converts valid built-in template role IDs back to canonical slug references while preserving their allow and deny masks; mismatched built-in references stop rollback before mutation.
Migration preflight rejects unresolved or out-of-scope legacy membership references before changing schema. Those references must be corrected before upgrading; the migration does not invent a replacement grant. Valid legacy global-role memberships resolve to their immutable role IDs.

Project permissions combine grants from all current assigned roles.
Template evaluation combines applicable allows and then applies explicit denies, which take precedence over grants from any role. The effective-permission explanation uses the same aggregate masks and omits an arbitrary role attribution for a combined result.
Global permissions remain independently delegated and do not confer project membership.
Workflow policies retain immutable role references and evaluate current assignment ownership without rewriting run snapshots.
Valid global-role references do not become project workflow identities or contribute implicit workflow grants.
A separately assigned project role remains eligible; missing or invalid references still fail closed.

Membership mutation uses the observed revision and the existing serialized last-effective-administrator checks.
The EX invariant applies to system administrators as well; the incoming upstream exception allowing them to remove the last Owner is not adopted.
A surviving custom administrative role satisfies the EX invariant, so the safety rule is based on effective permissions rather than the Owner label alone.
A role set may not be empty; removing a member remains a separate action.
The Team UI captures each chosen role set and submits rapid edits in order, advancing the observed revision only after a successful save.
Role edit and deletion routes continue using immutable IDs and revisions.
Explicit project force deletion removes manual membership references and template grants transactionally, while retaining the final effective administrator and refusing directory-owned references.
Global force deletion may remove ordinary global assignments but refuses roles referenced by project membership or directory mappings, preserving the boundary between global role administration and project membership administration.
The UI presents the affected counts before a force request.
The role table computes its initial action visibility directly from authorization inputs because Vue initializes data before installing computed getters. The assignable-role endpoint returns project custom roles and the four virtual built-ins; it retains the existing restriction on exposing global custom role definitions to project members. Force deletion records its actual impact in the canonical audit metadata, including direct global assignments. Historical audit reason values remain readable and valid. New membership audit metadata uses role arrays; old stored envelopes retain their original shape. Force deletion emits one canonical bulk-operation event with transactional impact rather than deriving per-member events from a separate read.

The API adds slug-based `roles` arrays while retaining immutable custom IDs in the singular `role` field for single-role compatibility. Built-in names resolve first; plural input prefers scoped slugs and singular input prefers custom immutable IDs, preserving their respective round-trip contracts. The singular `role_id` is omitted for multiple assignments.
Requested references resolve within the permitted scope, and ambiguous, missing or cross-project references fail.
The existing single-role Go store entry points remain source-compatible and use the same atomic plural assignment mutation after the new migration; explicit methods provide the multi-role contract.
Directory reconciliation reprojects surviving assignments and their provider ownership when it removes a managed role, so legacy readers cannot retain a revoked grant or treat a managed role as manual. Apply-time checks preserve the last effective administrator and reject a new manual membership that conflicts with the reviewed directory assignment.
Global role mutation and project membership mutation use a consistent lock order. Membership creation persists the complete role set atomically.
Project restore generates fresh immutable role IDs and maps backup references to them, allowing a backup to be restored into its source instance without identity collisions. The instance exporter regenerates custom legacy slugs as well because their uniqueness is instance-wide. Built-in and reusable global template overrides retain their scoped references. Legacy slug-only imports resolve exact aliases across the source project and global scopes before accepting a unique case-insensitive alias. Ambiguity stops restoration rather than selecting an unrelated destination role; an absent alias may use the existing global-role fallback.

## Alternatives

Replacing all EX identities with upstream numeric keys would require rewriting directory, workflow and authorization references and would enlarge the migration risk.
Retaining only one role would lose the upstream feature.
A separate additive assignment relation preserves the existing contracts while supporting multiple roles.

## Consequences

Future upstream role changes require review against both the upstream behavior and EX authorization invariants.
The new migration implementation is fork-adapted, while its public identity remains canonical.
Migration verification covers forward execution and rollback on SQLite, PostgreSQL, MySQL and MariaDB, including loss-prevention behavior when multiple assignments cannot be represented by an older schema.
The Wiki remains the sole maintained documentation source; the upstream docs gitlink stays absent.
