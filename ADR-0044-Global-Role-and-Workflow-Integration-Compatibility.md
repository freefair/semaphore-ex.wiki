## Status

Accepted

## Context

Upstream adds instance roles and workflow targets for project integrations. Semaphore EX already persists instance permissions and assignments with immutable role identities, revisions, directory ownership and last-administrator protection. The incoming instance-role model uses a separate integer identity and a second assignment store. Adopting both would make authorization and revocation depend on which API or UI was used.

The integration changes also modify upstream migration `2.20.14`, which Semaphore EX has already published. Incoming migration `2.20.16` creates role-assignment tables whose responsibility already belongs to EX. Published migration identities and checksums remain immutable.

## Decision

### One role authority

Keep the existing EX role and assignment repositories authoritative. Global, project and template grants remain distinct typed permissions. Preserve compare-and-swap revisions, directory provenance, explicit template denies and last-effective-administrator checks. A delegated user manager cannot modify an administrator.

The canonical `/roles` contract retains string IDs, `global_permissions` for instance grants, `permissions` for the legacy project mask, and revision checks. The `/global-roles` compatibility alias follows that same EX contract; it does not promise the separate upstream integer-role wire format. Both names must use the same OpenAPI definitions and executable API fixtures. Existing clients must distinguish the two permission fields rather than treating project bits as instance grants.

Retain the existing built-in administrator boundaries for application and global-runner administration, cluster operations, diagnostics and executor policy. Their UI controls follow those same boundaries. Delegated `global.system.manage` remains available on the explicitly scoped EX system routes, including options and cache; importing the upstream blanket system-router guard would broaden unrelated administrative operations.

Reuse the existing **Roles** page and the **Global roles** tab in the user dialog. The upstream `/users/roles` location redirects to `/roles`. Creating a user keeps the dialog open and, when the editor can manage global roles, opens that user's role assignment tab. The full EX permission catalog remains available, including credential and policy administration.

The shared role list retains its read-only built-in project roles; those entries do not become assignable global grants. Existing canonical role audit events remain authoritative rather than introducing duplicate event names that no active handler emits. Upstream exported role-audit metadata declarations and the permission-name helper remain available for Go source compatibility; they do not create another event stream or role authority.

The incoming duplicate role components are represented by the existing EX components and their behavioral tests. Subscription flags and upgrade dialogs do not control role or integration availability. Ordinary capability, permission and lifecycle checks remain authoritative.

### Independent migration histories

Keep the published forward and rollback scripts for `2.20.14` unchanged. Record workflow-integration target, responsible-user and run-provenance columns in EX migration `2.20.14-ex1.1`. Register incoming `2.20.16` under its canonical upstream identity with an explicit EX compatibility adaptation, preserving the existing role-assignment authority.

### Workflow targets in project integrations

Retain both template and workflow targets in the existing integration form. An integration selects exactly one target. Template-only task parameters are cleared when switching to a workflow. A user without workflow-list permission can continue to view and edit template integrations; a denied workflow list is not a failure of the whole integration page.

Workflow integrations use the existing EX workflow start and planning path, including current authorization, capability and policy checks, validated declared inputs, immutable snapshots and durable execution. Integration authentication alone is not permission to execute as an arbitrary administrator. The authenticated creator or updater is persisted as `workflow_user_id`; each invocation reloads that exact user. The workflow run and root task retain the integration identity. Restoring a backup clears the execution principal, so an authorized user must save the restored integration before it can execute.

Treat alias URLs as bearer credentials. Per-integration alias reads and mutations, matcher changes and extractor changes require current view/start authority for the requesting user and the persisted principal. Project-wide alias reads and mutations check all searchable workflow targets reached by the alias. Template-only aliases retain their existing resource boundary. The UI handles an alias permission denial separately from loading template integrations and disables protected workflow input editing.

Alias authority follows the mutable integration or project, not an immutable historical template. An editor with current workflow view/start authority and trigger capability explicitly delegates the selected workflow through the authorized save or Global alias change. Existing matching bearer URLs retain access; historical recipients are not identified by a current local user session. The form and documentation disclose this effect and identify alias removal/recreation as the revocation mechanism.

Mandatory rotation before every template-to-workflow retarget or searchable workflow addition is not part of this contract. Such a policy would change existing mutable-alias behavior and would need an atomic store operation serialized with alias creation; a controller-only existence check would have a race between the check and the write. Current alias guards protect issuance and disclosure after a workflow target exists, while privileged reconfiguration remains the explicit authority-granting operation.

Workflow integration starts use the integration source and origin in deployment-window admission. Policy guardrails classify them with the existing `webhook` source, preserving policy vocabulary while preventing external deliveries from being treated as manual actions.

Restore applies resources and templates, then workflows, then integrations and their aliases, so each target is available before its reference is resolved.

Existing workflow triggers retain their owner, credentials, input mappings and replay semantics. Project integrations are an additional entry point, not a replacement trigger store.

## Alternatives considered

- Import the separate upstream integer global-role store: rejected because existing assignments, directory ownership and revision guarantees would split across two authorities.
- Replace EX roles and migrations with the upstream schema: rejected because it would change shipped identities and remove existing full-product contracts.
- Keep a second role-management page: rejected because both pages would edit the same EX roles and increase the chance of diverging mutation safeguards.
- Discard workflow integration targets: rejected because their matcher and extractor entry point complements the existing workflow trigger interface.
- Execute workflow integrations as an arbitrary project owner: rejected because an external credential must not inherit an unrelated user's authority.

## Verification contract

Verify role creation and assignment with full EX permissions, stale mutations, protected administrators, delegated-user escalation attempts and unchanged directory ownership. Verify integration target exclusivity, template compatibility, current workflow execution authority, declared input validation, immutable run provenance and disabled capability behavior. Check forward and rollback migrations on supported SQL databases.

The full maintenance gates, independent security and compatibility reviews, desktop/mobile browser flows, and exact-published-commit CI remain required before publication is complete.

See [Global and template roles](Global-Template-Roles), [Integrations](Integrations), [Workflow triggers](Workflow-Triggers), and [Independent migration histories](ADR-Independent-Migration-Histories).
