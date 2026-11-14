<a id="full-product-upstream-maintenance"></a>

This runbook defines how to merge upstream into the `freefair/semaphore-ex` full-product fork from `semaphoreui/semaphore` without silently dropping selected feature behavior or current upstream fixes.
It is written for maintainers and coding agents that have the repository but no access to a separate commercial module.

## Table of Contents

- [Source of Truth](#source-of-truth)
- [Product Invariants](#product-invariants)
- [Feature and Implementation Map](#feature-and-implementation-map)
- [Conflict-Sensitive Contracts](#conflict-sensitive-contracts)
- [Merge Procedure](#merge-procedure)
- [Verification Gates](#verification-gates)
- [Publication and Pipeline Verification](#publication-and-pipeline-verification)

## Source of Truth

The [ordered slice index](Implementation-Slices#ordered-slice-index) is the complete selected feature inventory.
Each linked slice document is the canonical behavioral specification, dependency declaration, and acceptance-test contract for that feature.

LDAP account linking retains EX's explicit directory profile match when incorporating upstream changes. See [ADR 0054](ADR-0054-Upstream-LDAP-Link-Compatibility).
LDAP group-to-role grants remain managed by EX using immutable directory IDs. Legacy upstream group-search settings are recognized but reject legacy login and linking; use the managed LDAP capability instead. See [ADR 0043](ADR-0043-Upstream-Survey-and-Mapping-Compatibility).
[ADR 0010](ADR-0010-Single-Product) supersedes the older dual-edition assumptions contained in historical slices.
[STATUS.md](Implementation-Status) records whether the complete backlog and any current maintenance work are finished.

Do not reconstruct a feature from memory or from an inaccessible commercial repository.
When a conflict touches a feature path, read the corresponding slice documents and their required tests before choosing a resolution.
When upstream introduces a new function in the replaceable `pro` seam, implement that contract in the repository-contained Enhanced module rather than bypassing the caller or restoring an external module dependency.

## Product Invariants

- The repository builds one full-featured product from the root workspace and the clean-room Enhanced module under `test/edition-contract/enhanced`.
- Implemented features have no commercial subscription, user-count, quota, trial, billing, edition, or upgrade gate.
- Ordinary configuration can disable optional or noisy behavior.
  An `enabled` flag controls deployment behavior; it never represents a commercial entitlement.
- Backend capability and permission decisions remain authoritative.
  The UI can explain or hide unavailable actions but cannot grant access.
- SQL is durable authority for lifecycle transitions.
  Redis and in-memory state coordinate work but do not replace conditional database writes.
- Secret values remain write-only or execution-local.
  APIs, logs, task summaries, audit records, notifications, artifacts, and diagnostics expose references or fingerprints, never resolved plaintext.
- The frontend is fork-owned ([ADR 0062](ADR-0062-Fork-Owned-Frontend)).
  Views are reworked where usable UX needs it ([ADR 0061](ADR-0061-Usable-UX-Over-Minimal-UI-Change)); upstream frontend changes are ported, not merged textually.
- Unselected capabilities remain absent even though the product has no editions.
  This includes Terraform state, SOPS, the separate P07 OIDC edition gate, and unimplemented external cloud secret providers.

## Feature and Implementation Map

The table covers every slice in the ordered index and routes conflicts to the right specifications and implementation areas.

| Slice family | Specifications | Primary implementation anchors |
|---|---|---|
| Foundation and build | [001–005](Implementation-Slices#ordered-slice-index) | `pro_interfaces/`, `go.work`, `Taskfile.yml`, `.github/workflows/product_*.yml`, `tools/buildmeta/`, `tools/frontendmaps/`, `api/capabilities.go`, `services/capabilities/`, migration-matrix tests |
| Runners and placement | [010–016](Implementation-Slices#ordered-slice-index) | `api/runners/`, `services/runners/`, `services/tasks/`, runner tables and migrations, `web/src/views/Runners.vue`, focused runner components |
| Task diagnostics and secrets | [020–027](Implementation-Slices#ordered-slice-index) | task-summary storage, structured log services, audit webhooks, debug filters, runtime-secret references, Enhanced Vault/OpenBao clients, TOTP and LDAP controllers/components |
| Workflow execution | [030–037](Implementation-Slices#ordered-slice-index) | workflow models and migrations, Enhanced workflow services/controllers, `WorkflowEditor.vue`, `WorkflowGraph.vue`, focused workflow dialogs, reconciliation tests |
| HA and roles | [040–048](Implementation-Slices#ordered-slice-index) | cluster and lease repositories, `services/ha`, HA harness, role repositories/controllers, LDAP/OIDC mapping services and panels |
| Container executors | [050–053](Implementation-Slices#ordered-slice-index) | `services/tasks/container_task_plan.go`, Enhanced Docker/Kubernetes executors, execution-policy APIs, runner diagnostics and remediation UI |
| Workflow governance and delivery | [054–059](Implementation-Slices#ordered-slice-index) | approval/RBAC snapshots, immutable versions, cross-project grants, notification outbox and provider clients, governance components |
| Credentials and focused additions | [060–064](Implementation-Slices#ordered-slice-index) | global credential grants, dispatch-time resolution and redaction, generated SSH keys, template search, schedule timezone persistence and UI |
| Advanced policy controls | [070–074](Implementation-Slices#ordered-slice-index) | execution preflight, deployment-window and guardrail admission, signed webhook lifecycle, artifact retention/provenance repositories, APIs, workers, and focused panels |

The root `pro/` directory is the upstream-compatible null or Community-side seam.
The selected implementation is the module at `test/edition-contract/enhanced`, selected by the committed workspace.
Calls imported as `github.com/semaphoreui/semaphore/pro/...` therefore need matching exported contracts in both module implementations when upstream extends the seam.

## Conflict-Sensitive Contracts

### Upstream Schema and Module Extensions

The development migration layout separates upstream and EX completely. This is a fresh-database development change, not an adoption procedure for released databases with the earlier mixed history.

| Scope | Registry | SQL source | Database history |
|---|---|---|---|
| Upstream | `db.GetMigrations` | `db/sql/migrations` | `migrations` |
| EX | `db.GetEXMigrations` | `db/sql/migrations_ex` | `ex_migrations` |

Upstream keeps its canonical identities. EX identities declare their upstream anchor, for example `2.20.2-ex2.2.1`. The execution plan runs `2.20.2`, its EX steps in numeric suffix order, then `2.20.3`. Missing anchors and duplicate identities are rejected before execution. Rollback reverses the same dependency order; asset preflight detects missing rollback scripts before undoing earlier steps. PostgreSQL and MySQL/MariaDB hold one database migration lock across the complete plan. HA schema identity includes both sequence heads.

The format-2 ownership ledger records qualified paths and enforces the namespace boundary. New upstream migrations are never assigned an EX tail ID. Existing mixed-history database conversion is explicitly outside this development scope; no automatic history adoption or database reset is included. See [the architecture decision](ADR-Independent-Migration-Histories).

The duplicate-template normalizer remains attached to canonical upstream `2.20.4`. Its MySQL/MariaDB rollback preserves a supporting project foreign-key index before dropping the unique index. EX retains the immutable workflow-run snapshot foreign key through an explicit delta after upstream `2.20.2`; it does not replace upstream's migration identity. The PostgreSQL credential Boolean correction is a separate EX migration.

Delay rows reference the immutable workflow-run node through the pair
`(workflow_run_id, workflow_node_id)`. Definition edits must not delete an active
wait. Database time controls the deadline and completion predicate; atomic SQL
transitions and HA fencing control completion and stop. A waiting node consumes
no task worker slot. Durations are whole seconds from 1 through 2147483647.

Template-version snapshots include `working_directory`, copy its pointer value,
and include it in the execution fingerprint. Running a pinned version preserves
its directory even after the live template changes.

Enhanced stores embed upstream null implementations. A newly added interface
method can therefore compile while silently inheriting a placeholder. Review
new exported methods explicitly and test their observable persistence behavior;
interface conformance alone does not prove the Enhanced contract is implemented.

### HMAC-SHA512 and cleanup migration

The SHA-512 integration mode requires a configured signature header and a nonempty resolved login/password secret.
Keep its fail-closed checks when merging authentication changes; invalid configuration must not start a task.
Upstream migration `2.20.6` removes the obsolete event backup table and retains its intentionally empty rollback.
See [ADR 0024](ADR-0024-Upstream-HMAC-and-Migration-Compatibility) for the merge decisions and verification contract.

Local task execution inherits the service identity. Preserve rejection of active legacy process restrictions, owner-only SSH sockets and task-private control directories. See [ADR 0059](ADR-0059-Local-Task-Process-Identity).

### Project host mappings and task SSH routing

Preserve project host/URL credential mappings together with EX task-scoped SSH identity selection.
Refresh mapped credentials after the SQL task-start claim and include their values in local and runner redaction.
An incompatible explicit route fails preparation rather than silently changing the selected credential.
Compose SSH configuration with OpenSSH's first-value-wins semantics: specific mapping blocks must be evaluated before generic task-agent defaults.
Docker and Kubernetes require mappings inside the protected task bundle, with container-local identities and paths; constructor fields alone do not implement the behavior.
See [ADR 0027](ADR-0027-Host-Credential-Mapping-Compatibility) and [Host config](Host-Config).

The upstream host-config table belongs to canonical migration `2.20.7`.
Keep inventory host snapshots separately in EX migration `2.20.5-ex1.5`.

### Private Galaxy dependency authentication

Keep repository Git authentication during Galaxy installation alongside project host mappings and EX task-scoped SSH selection.
Repository HTTP(S) rewrites match the exact scheme, host and port; merge all `GIT_CONFIG_PARAMETERS` entries so a mapping does not erase the repository rule.
Preserve quoted SSH configuration paths and configured host-key policies.

Local and remote runners use the same installation path.
Container bootstrap has a separate execution path and must consume the shared rewrite policy from a mode-0600 credential file used only for dependency installation.
The normal playbook environment must not inherit the repository-wide rewrite.
Register repository secret values and their URL-encoded forms at both local and remote log boundaries before commands execute.
Tests using real Git must isolate credential helpers; cached fixture credentials can invalidate an unauthenticated control.
See [ADR 0032](ADR-0032-Galaxy-Credential-Compatibility) and [Ansible requirements](Ansible#galaxy-requirements).

### Workflow revision compatibility

Preserve the EX version projection behind upstream revision endpoints. Public `revision_id` identifies an EX immutable version; nullable upstream graph-revision foreign keys reference a different table and remain internal. Runs continue to execute and authorize against their full EX snapshots. Keep the definition `revision` CAS token and adopt returned server IDs after saves.

Canonical migration `2.20.8` belongs to upstream. Its post-apply hook does not attach EX runs to the upstream revision table; their immutable EX version IDs remain authoritative. Its reviewed rollback drops foreign keys before supporting indexes and uses table-qualified MySQL/MariaDB `DROP INDEX`. Preserve every existing EX migration identity and checksum. Both `/runs` and legacy `/run` start routes require the same execution review and workflow permissions. Keep the project deletion lock and active-run guard. See [ADR 0029](ADR-0029-Workflow-Revision-Compatibility).

### Audit logging and TLS export

Keep canonical upstream migration `2.20.9` and the columnar audit event schema. Integrate recording around EX authentication, permission and durable mutation boundaries. The selected Enhanced exporter must send configured TLS Syslog events, resume SQL cursors, and stop when HA ownership is lost; a compiling null exporter is not implemented delivery. Keep the signed webhook's separate schema and transactional outbox. New destinations start at the current sequence before `audit.lifecycle/start`. See [ADR 0030](ADR-0030-Audit-Logging-Compatibility) and [Audit log](Audit-Log).

### HEC export and repository debug output

Keep HEC functional in the selected Enhanced exporter when merging audit configuration changes.
Preserve distinct destination IDs, durable per-destination cursors, HA ownership, HTTPS validation, bounded requests and redirect rejection.
A failed or unacknowledged HEC delivery must remain pending.
Syslog and the EX signed webhook remain independent channels.

Retain upstream repository checkout validation and per-checkout browse serialization.
Process debug output is a credential boundary: register repository and project-mapping values before child output can reach it.
Keep the shared task executor's lifecycle and SSH behavior intact.
See [ADR 0034](ADR-0034-HEC-and-Repository-Compatibility).

### Retention and repository path suggestions

Keep canonical upstream migration `2.20.10`, the database-clock cutoff and per-row retention predicate. Retention is optional and intentionally independent of export cursors; preserve its disabled default and document deletion of unexported events. The Enhanced audit factory receives the shared metrics registry and exposes both Syslog and HEC backlog/error collectors. Preserve authenticated metrics access and bounded destination labels.

The template path field accepts manually typed values outside the capped suggestion list. Directory applications list one level at a time; `os.Root` confines directory traversal to the repository. Remote access decrypts keys after permission checks, while local listings do not need an unused remote key. See [ADR 0035](ADR-0035-Retention-and-Repository-Picker-Compatibility).

### Audit browser, filters and downloads

Keep the admin-only audit read middleware, same-origin browser checks and explicit `can_read_audit_log` user field.
Preserve upstream cursor paging, retry/error states, detailed event cards and responsive layout.
The selected Enhanced audit controller implements filtering and CSV/JSONL export; the root null controller remains unselected compatibility scaffolding.
Neither the controller nor its factory receives a subscription service, and the selected UI contains no upgrade notice or edition gate.
Keep SQL-bound filter values, cancellation, download safety and observable filter/export tests when the seam changes.
Canonical migration `2.20.11` remains upstream-owned, including reversible filter and timestamp indexes.
See [ADR 0036](ADR-0036-Audit-Browser-Compatibility) and [Audit log](Audit-Log).

### Resource and task audit integration

Preserve task audit recording at the active EX creation and persisted lifecycle boundaries, including preflight, automatic admission and workflow starts. Keep trusted actor/trigger provenance separate from caller-supplied task fields. SQL status changes and assignment-generation fences remain authoritative; a stop request does not prove process termination. Resource audit hooks must follow the selected Enhanced handler and custom role-permission mask, with partial-success metadata when a later step fails.

The task's workflow template ID is resolved from its project-scoped run. Carry identity variables through shared local/container preparation and remote task payloads. See [ADR 0033](ADR-0033-Resource-and-Task-Audit-Compatibility).

### Inventory isolation and Ansible data types

Repository browsing uses shallow scratch clones; task checkouts retain full history.
Preserve EX redaction, cancellable browse locks and task SSH routing around these
Git operations. Static inventory files are task-scoped. Static type takes precedence
over a legacy repository association in both container bundle creation and command
path rewriting; the destination is `inventory/hosts`.

Ansible extra-variable strings stay double-quoted. Only template-capable strings
carry `!unsafe`, including Jinja delimiters and leading `#jinja2:` headers. Verify
with the real Ansible loader as well as the Go tests, retaining Vault transport for
secret values. See [ADR 0040](ADR-0040-Inventory-and-Ansible-Compatibility).

### Scoped execution and repository boundaries

Template-scoped readers and runners can use authorized templates without reading
the repository collection. Preserve that endpoint's explicit resource-view guard
and the existing project-member read rules for inventory, environment and views.
Keep template-enabled inventory overrides usable for scoped runners.

Only file inventories resolve separate repository credentials. Preserve execution
copy normalization for historical snapshots, preflight, automatic guardrails and
runner transport. Shared-checkout jobs clear legacy branch and commit overrides
before reaching older runners. Local filesystem repositories cannot enable the
Git shared-checkout option. Intentional preparation cancellation retains confirmed
termination checks without a generic launch-failure message.
See [ADR 0041](ADR-0041-Scoped-Execution-and-Repository-Boundaries).

### Redis Sentinel and shared connection ownership

Preserve `ha.engine` selection and separate Sentinel/data-node authentication in the selected Enhanced module.
Create one server-owned Redis client before workers start; borrowers must not close its pool.
Retain explicit stable node IDs, standalone hostname default-port compatibility and fail-closed startup.
SQL remains authoritative for task state, schedule occurrences and workflow/task fencing.
Audit lease operations retain bounded contexts and atomic renewal/release checks.
Run real authenticated Sentinel failover and cluster browser checks alongside factory regressions; miniredis alone cannot prove discovery or promotion.
See [High availability](High-Availability#redis-sentinel) and [ADR 0047](ADR-0047-Redis-Sentinel-Compatibility).

### Session timeout configuration

Preserve nil-safe, bounded duration access and startup validation for both absolute
session lifetime and inactivity. Keep the legacy maximum-lifetime environment key
as a fallback; the canonical key wins even when explicitly zero. Authentication
must use the configured inactivity timeout in both the API and session service.
Keep the deprecated exported default constant for compatibility, not enforcement.
See [ADR 0055](ADR-0055-Session-Inactivity-Compatibility) and
[Local accounts](Local-Accounts#session-lifetime).

### SQLite transaction entry

Preserve immediate SQLite transaction entry through the driver connection option. Deferred WAL read-modify-write transactions can fail promotion after a concurrent writer commits; increasing the busy timeout cannot fix that snapshot. Keep status and notification writes atomic. See [ADR 0031](ADR-0031-SQLite-Write-Transactions).

### Initial API loading and template JWT policy

Keep user, system-info and user-options requests parallel, with state published only after all succeed. Read preferences from the Axios response body and attach rejection handlers immediately through `Promise.all`. Template create/edit/copy forms inherit task JWT settings through route and dialog props; they do not refetch `/api/info`. Preserve EX capability/global permission metadata, task-group controls and opaque browser sessions. Ansible diagnostics remain administrator-only at `/api/admin/info`; the general info payload no longer probes Ansible. See [ADR 0048](ADR-0048-Initial-API-Loading-Compatibility).

### HTTP listen-port decoding

Keep the upstream `ListenPort` type and its shared address normalization for server binding and the fallback public host.
YAML/JSON accept integer and string ports; defaults and `SEMAPHORE_PORT` retain string-compatible reflection loading.
Unsupported port types must produce a fixed diagnostic without copying their contents into startup logs.
See [ADR 0049](ADR-0049-Listen-Port-Compatibility).

### Generated Frontend

`api/router.go` embeds `api/public/*`.
A clean checkout must run the frontend build before any Go test or build that compiles the router.
Local success with an ignored `api/public` directory is not evidence that CI can compile a clean checkout.

### Gitless Container Builds

The HA clean-room context deliberately excludes `.git`.
Every nested Task invocation in the Docker build must receive all revision-derived variables it might otherwise calculate with Git, including `CORE_REVISION`, `ENHANCED_REVISION`, and `SOURCE_DATE_EPOCH`.
Do not fix a missing variable by copying `.git` into the image context.

### Fork Source Boundaries

Task-summary persistence lives in the selected Enhanced SQL module and its factory.
The selected UI uses `EnhancedTaskSummary.vue`; the upstream `AnsibleStageView.vue` remains unwired compatibility source.
Fork-only root declarations use focused same-package `_ex.go` files when moving modules would change public type identity or introduce dependency cycles.
Keep existing authorization, SQL transaction, admission, fencing, and redaction calls at their authoritative integration points.
The frontend under `web/` is fork-owned ([ADR 0062](ADR-0062-Fork-Owned-Frontend)). Views and components are reworked wherever usable UX needs it ([ADR 0061](ADR-0061-Usable-UX-Over-Minimal-UI-Change)); fork messages live under `web/src/lang/enhanced`.
Fork build tasks live in `Taskfile.ex.yml`, included with their original task names.

### Dredd Fixtures

Fork-only paths and definitions live in `api-docs-ex.yml` and are referenced from `api-docs.yml`.
Run `go run ./tools/openapibundle` before direct Dredd invocations; Task targets perform this step automatically.
The ignored `.dredd/api-docs.bundled.yml` is the standalone contract for Dredd 13.1.2, which cannot resolve the authored external schema references.
The bundler preserves internal references and rejects unsupported external paths and authored-source overwrites.

The Dredd hooks compile against the selected workspace implementation.
Workflow fixtures must create durable workflow-run nodes and use current atomic store methods such as `OpenWorkflowApproval`; they must not restore removed persistence shortcuts.
Feature API calls must use the current replaceable-module signature.
Collection and singleton `PUT` routes do not have a trailing object ID and must not be forced through item-route ID injection.
Multi-step full-product state machines are identified by exact path families in `tools/dreddhooks`; Dredd parses their OpenAPI contracts while focused Go integration tests own their stateful execution coverage.

### Global Roles and Workflow Integrations

EX keeps one role authority with immutable string IDs, distinct project and global permission masks, revision checks, directory provenance and last-administrator protection. The `/global-roles` alias follows the same EX contract as `/roles`; it does not expose the upstream integer-role wire format. Both routes share schema definitions and executable fixtures. Delegated system-management permission applies only to explicitly scoped routes; diagnostics and executor-policy administration retain their built-in administrator boundary.

Workflow integrations bind the authenticated creator or updater as their execution principal. Every delivery reloads that user and passes through current workflow authorization, capability and execution-policy checks. Preserve integration provenance on the workflow run and root task. Backup restore clears the principal and requires an authorized save before execution; it never substitutes a project owner.

Published migration `2.20.14` remains immutable. The anchored EX `2.20.14-ex1.1` migration adds workflow targets and provenance, while canonical `2.20.16` is an explicit compatibility bridge over the existing EX role tables. SQLite foreign-key suspension belongs to the actual EX table-rebuild step; preserve child rows and test forward and rollback paths on every supported database.

See [ADR 0044](ADR-0044-Global-Role-and-Workflow-Integration-Compatibility), [Global and template roles](Global-Template-Roles) and [Integrations](Integrations).

### HA Task and Dependency Recovery

SQL remains authoritative for runner assignments; each node's `TaskStateStore` is only a process-local cache.
In HA mode every runner poll therefore loads unfinished assignments for that runner from SQL and hydrates any missing or stale local `TaskRunner` before producing `new_jobs` or `current_jobs`.
Do not replace this recovery path with sticky routing or a durable Redis task cache.

Task-control release carries the task's runner and assignment-generation identity.
A delayed cleanup from an older generation must not release the currently tracked lease for a replacement generation.
Cluster-node repository operations carry `context.Context`, and registry, readiness, diagnostics, and drain calls bound dependency access so a black-holed SQL connection cannot permanently stop heartbeats or HTTP readiness recovery.

The partition gate checks recovered readiness from inside the reconnected node.
Docker's host-published port can remain temporarily unavailable after `docker network disconnect` followed by `docker network connect`, even when the service has already restored SQL and Redis readiness; peer API availability remains a separate proxy assertion.
The later rolling-replacement gate must follow the same boundary: send the authenticated drain request through the stable proxy, but verify the targeted node's drained and recovered readiness from inside that service container.

### Project Role Mutation Locks

Project-role mutations serialize on the project row.
PostgreSQL, MySQL, and MariaDB use `SELECT ... FOR UPDATE`; do not infer row existence from a no-op update's affected-row count because MySQL-compatible drivers report zero when the matched value is unchanged.
The external migration matrix creates a real project membership so this remains covered on every supported SQL dialect.

### Workflow Graph SQL Portability

Workflow-node inserts provide neutral `[]` values for artifact input and output JSON before the second persistence phase writes the fully mapped declarations.
They do not rely on defaults for `LONGTEXT` columns, which MariaDB deliberately creates without defaults.
Workflow-edge statements quote the `condition` identifier because it is reserved by MariaDB.

### Local Process Cancellation

Preserve the upstream `StopCh` contract and synchronized, single-use local executor.
Application commands own process-group termination and waiting; keep the fork's
SQL-authoritative start claim before dispatch and its task SSH cleanup after
execution returns. A cancelled command that exits successfully still finishes
as stopped, and a cancelled Terraform plan must not proceed to apply.
Fixtures that exercise dispatch must create tasks in the `waiting` state.
See [ADR 0015](ADR-0015-Process-Cancellation).

### Task Logging and Credential Redaction

Upstream owns command-local output finalization in `TaskRunner.LogCmd` and `runningJob.LogCmd`.
Do not restore an obsolete runner-level `sync.WaitGroup` when resolving logging conflicts.
The full-product layer adds a `taskredaction.Redactor`, configures it immediately after dispatch-time credential resolution, and redacts before every websocket, database, structured-result, and listener sink.
Tests must exercise credential output through `LogCmd` and its returned finalizer, not only direct calls to `Log`.

### Secret-Storage Credential Classification

`StorageRequiresSecret` is part of the replaceable Enhanced server contract.
It returns `false` only for `aws_sm` with a literal boolean `params.use_iam_role` value of `true`.
Missing, false, malformed, unsupported, Vault, and OpenBao configurations default to requiring a credential.
This compatibility classifier does not enable AWS or another unselected provider in the Enhanced provider list.

### UI Conflict Resolution

Generated SSH keys use the dedicated generation and confirmed-rotation APIs from Slice 062.
Keep the Ed25519/RSA-3072 policy, encrypted persistence, validated public metadata, fingerprints, audit, and permission checks.
Upstream's generic `generate_ssh_key` create/update flag is not a second product generation path.
Review automatically merged access-key model, SQL, encryption, and UI changes together; retain the focused generated-key controls instead of duplicating them in shared hosts.
See [ADR 0019](ADR-0019-SSH-Key-Contracts).

Upstream frontend changes are requirements, not text to splice ([ADR 0062](ADR-0062-Fork-Owned-Frontend)).
Build new upstream fields, loading states, and permission handling into the fork's views; resolve a `web/` conflict with the fork's version that carries the upstream behavior.
For the workflow editor, upstream navigation and responsive/collapsible behavior must coexist with version, parameter, RBAC, and validation controls.
For task details, keep upstream schedule/integration origin rendering while runner-attempt orchestration stays in `TaskRunnerDetails`.

<a id="documentation-submodule"></a>

### Wiki documentation

Update the relevant Wiki pages when a merge changes documented product behavior.
Use [Editing the Wiki](Editing-the-Wiki) for publication; product maintenance does not require a local documentation checkout.

## Merge Procedure

Routine updates merge the newest final upstream release tag (`vX.Y.Z`) into the long-lived root
`develop`, not upstream `develop`; Wiki changes are committed directly on `master`
branches. See [ADR 0060](ADR-0060-Release-Based-Upstream-Sync). Both published histories remain intact. Rebases and force-pushes are
exceptions requiring a separate explicit request. Older personal skill instructions
that prescribe rebasing do not override this repository policy.

The `semaphore-ex-full-sync` automation runs with standing explicit autonomous
authorization. A full-sync-and-push request covers assessment, compatible fixes,
reviews, local disposable QA fixtures, verification, related Wiki updates, commits,
ordinary publication, and in-scope CI repair. Preserve this authority across resume
and later scheduled runs until revoked; repeat approval only for an action outside
that authority or an explicit tool-level requirement. Assessment-only requests stay
read-only. See [ADR 0039](ADR-0039-Autonomous-Upstream-Sync).

1. Verify the repository, worktrees, remotes, and branch names. Preserve unrelated
   tracked and untracked work; review unpublished commits before including them.
2. Check for a new upstream release and run the repository-owned assessment
   against it. Retain its output:

   ```bash
   GIT_SSH_COMMAND='ssh -o IdentitiesOnly=yes' git fetch --tags upstream
   go run ./tools/releaseline -mode latest -head develop
   bash tools/upstream-sync/preflight.sh --fetch --output /tmp/semaphore-assessment .
   ```

   `merged: true` means there is nothing to integrate; the sync ends without changes.
   The preflight assesses the newest final release tag unless `--upstream-ref` names another.

3. Read the exact ref records, seam/schema diffs, incoming migration decisions,
   and product conflict previews. Confirm ancestry and expected origin tips.
   If local and origin tips differ, reconcile that explicitly before the sync.
4. Create a clearly named local recovery branch at each pre-merge head. Keep
   recovery points until cleanup is explicitly authorized.
5. Review incoming documentation changes and adapt relevant English content directly
   in the Wiki checkout. Verify, commit and publish its `master` branch once
   authorized; do not merge the retired docs fork.
6. Merge the recorded upstream release tag into `develop` with
   `git merge --no-ff --no-commit vX.Y.Z`. Release branches carry backports of
   upstream `develop` work the fork may already contain; `git log --cherry-mark
   --right-only --no-merges develop...vX.Y.Z` marks them with `=`. Keep the fork
   version for conflicts that come only from such backports and integrate the
   commits marked `>` deliberately.
7. Resolve each conflict against the relevant slice specs and current upstream
   behavior. Keep permissions, configured enablement, credentials, and durable
   lifecycle transitions authoritative. Before committing the merge, work through
   every line of the preflight's `root/upstream-web-commits.txt` (`>` commits,
   `=` hints to confirm, `M` upstream merge resolutions), decide each as ported,
   adapted, present or rejected, record one line per entry in the merge commit
   message, and verify adapted areas task-based in the browser
   ([ADR 0062](ADR-0062-Fork-Owned-Frontend)).
8. Preserve the separation of upstream and EX registries, SQL directories and
   history tables. Keep upstream identities canonical, declare each EX upstream
   anchor, and update the format-2 ownership ledger. Verify the interleaved plan
   and reverse rollback order on every supported database.
9. Inventory new/changed exported seams, implement required Enhanced behavior,
   and add behavioral regressions before updating the reviewed contract inventory.
10. Run focused verification for conflict resolutions and the complete retained
    gate runner. Inspect the resulting diff against both pre-merge parents before
    committing the merge and any separate compatibility changes.
11. Apply the existing publication authorization, verify the recorded origin tip again, push
    normally, read back the exact remote SHA, and wait for the required workflows.
12. Release: add the CHANGELOG section for `go run ./tools/releaseline -mode next -head develop`,
    push it, wait for green Dev and Full Product Build on that commit, then tag and publish
    the release as described in `maintenance/RELEASING.md`. The scheduled automation does
    this without a manual step.

When merging upstream Dev changes, omit jobs that select a commercial edition or fetch the private PRO module to publish separate images. Keep server and runner builds on the committed Go workspace, as specified in [ADR 0010](ADR-0010-Single-Product). The EX Full Product Build workflow smoke-tests both images.

The merge preview never chooses a semantic resolution. Avoid blanket side selection,
automatic placeholder approval, and unrelated refactoring. Implement future backend
behavior in the existing Enhanced module; shared backend files receive only the
smallest necessary integration. The frontend is fork-owned
([ADR 0062](ADR-0062-Fork-Owned-Frontend)).

See [maintenance tooling](Upstream-Maintenance-Tooling) and the application
repository's `maintenance/README.md` for executable checks and inventory updates.

## Verification Gates

Run all gates on the final merged source after the last compatibility change.
The repository-owned runner retains command logs, exit codes, source fingerprints,
and checksums: `bash tools/upstream-sync/verify.sh --output /tmp/semaphore-gates`.

```bash
go test ./... -count=1
(cd test/edition-contract/enhanced && go test ./... -count=1)
(cd .dredd/hooks && go build -o /tmp/semaphore-dredd-hooks .)
npm --prefix web run test:unit
go run github.com/go-task/task/v3/cmd/task@v3.53.1 build:edition
docker build --check --file deployment/docker/server/Dockerfile .
docker build --check --file deployment/docker/runner/Dockerfile .
```

Run Go vet for both modules and lint every manually merged frontend file.
Treat a local ignored frontend build as contaminated evidence for clean-checkout tests.
If the full frontend suite has failures, reproduce each failure on the exact upstream base before classifying it as an upstream baseline failure.
Do not convert a new failure into an accepted baseline.

Perform browser verification for every visible path changed during conflict resolution.
Check desktop and mobile widths, browser-console errors, permissions, disabled capabilities, and absence of commercial upgrade surfaces.

Security-sensitive conflicts and the final tracked diff require a dedicated Terra security review.
The primary agent integrates the evidence and runs the non-security release gates.

## Source Separation Outside Syncs

Use focused components in `web/src/components/enhanced` for fork-only rendering and
explicit option/state spreads in `web/src/lib/enhanced`. Preserve update ordering,
keyboard focus, disabled controls and the host's network/lifecycle responsibilities.
Place a control where its users look for it, even when that moves it out of its
upstream host ([ADR 0061](ADR-0061-Usable-UX-Over-Minimal-UI-Change)). A complete fork-owned transaction can live in a same-package helper
when its locks, error handling and caller order remain intact.

The root API and embedded Swagger surface each retain their own public entry and
fork fragment. Verify expanded contracts and the shipped Swagger resolver; these
surfaces intentionally expose different sets of endpoints. Keep configuration
schema references self-contained until a fork schema identity and its consumers
are explicitly reviewed. Consult `maintenance/source-boundaries.md` in the root
repository for the ownership table and integration rules.

## Publication and Pipeline Verification

Fetch `origin` again immediately before pushing. Require its branch tip to match
the assessment's recorded tip. If it advanced, incorporate the new work and repeat
relevant verification before proceeding. A full-sync-and-push request and the scheduled
automation already authorize publication. If publication was not requested, obtain
approval for the concrete reviewed result. Push the merged history normally:

```bash
git push origin develop:develop
```

Wiki publication is independent of the product push.

Read the remote branch SHA after the push and require exact equality with the local
head. Wait for every required push-triggered workflow. Inspect failed job logs and
fix root causes before declaring the update complete. Dependabot update failures
are separate work unless they break the selected build or are explicitly included.

Retain verification evidence. Remove only this run's generated artifacts, and delete
recovery branches or restored stashes only with explicit cleanup authorization.

### Workflow public outputs and edge inputs

Keep public task outputs separate from declared, possibly sensitive EX artifacts.
Exclude `semaphore_workflow_outputs` from the public collector and validate runner output before publishing terminal success.
Preserve runner generations, task redaction, container isolation and the existing structured artifact callback.

Persist edge mappings through definition SQL, canonical fingerprints, immutable versions and run presentation.
Default `by_name` fields remain omitted from the fingerprint to preserve historical versions; explicit empty mappings remain meaningful.
Use the frozen destination survey and canonical graph order for deterministic, permission-aware resolution.
Unresolved public inputs fail through fenced workflow-node persistence rather than an unfenced synthetic task insert.

Upstream subsequently changed migration `2.20.10` to add edge mapping columns.
The shipped EX copy remains immutable; `2.20.11-ex1.1` supplies these columns through the independent EX namespace.
Review future upstream schema changes for duplicate additions rather than rewriting this history.
See [ADR 0037](ADR-0037-Workflow-Output-Compatibility).

### Monorepo checkout policy

Keep shipped upstream `2.20.11` unchanged. Upstream's later `monorepo` column belongs to
EX compatibility delta `2.20.11-ex1.3`; do not replace the ledger's historical checksums.
Preserve single-branch execution, policy-sensitive preflight fingerprints, safe template
response projection and legacy backup round trips. Protect shared checkouts through local
execution or container bundle copying, retaining cancellation and cleanup behavior.
See [ADR 0038](ADR-0038-Monorepo-Compatibility).

### Multiple project roles

Canonical upstream `2.20.12` uses an EX adaptation that retains immutable role IDs, membership revisions, and directory provenance while adding plural assignments.
Canonical `2.20.13` remains upstream-owned.
Keep every previously shipped migration unchanged.
Project grants combine across current roles; template denies apply after all grants and overrides are combined.
Workflow identity excludes global-role references while preserving valid project roles in the same membership.
Membership and role deletion retain the last effective administrator even for system administrator actors.
Force deletion has explicit impact confirmation and protects directory ownership and project/global scope boundaries.
See [ADR 0042](ADR-0042-Multiple-Role-Compatibility) for the retained legacy-slug contract and rollback safeguards.

### Workflow survey and role-mapping seams

Survey declarations and node bindings must survive immutable definition versions,
list/get projections, direct store import/restore, and run snapshots. Exercise
required multiple selection, default validation, actual task dispatch and stale
execution-review tokens rather than relying only on dialog rendering.

Upstream role-mapping entry points must use the existing EX OIDC reconciliation
and ownership authority. Test scoped role resolution, provider-owned revocation,
manual-grant preservation and protected administrators through the selected
Enhanced module. Incoming canonical `2.20.14` uses immutable EX string role IDs;
virtual built-in roles are validated by the service. Published `2.20.13` remains
unchanged; its later survey columns belong to `2.20.13-ex1.1`.
See [ADR 0043](ADR-0043-Upstream-Survey-and-Mapping-Compatibility).

### Integration branch and project entry permissions

Keep the reserved template integration `git_branch` parameter ahead of the existing EX admission call.
Apply it only when branch prompting is enabled, remove it from app-specific parameters, and retain branch validation and shared-checkout policy.
Workflow extractors retain survey semantics and current-principal authorization.
Project create/restore navigation and entry forms use `can_create_project`; denied API writes return 403 with the existing audit denial.
See [ADR 0045](ADR-0045-Integration-Branch-and-Project-Access-Compatibility).

### Release SBOM compatibility

Preserve the full-product workspace, human-readable license report and its generator when merging upstream packaging changes.
CycloneDX application analysis misidentifies the local compatibility-module replacement; use its supported binary mode to inventory the actual linked modules.
Build the `./cli` package to retain application module identity, and pass GOOS/GOARCH to give package URLs the correct target.
Keep the existing Go/npm SPDX inventory and license workflow alongside these Go-only binary reports, and install the same pinned generator in both package workflows.
See [ADR 0046](ADR-0046-Release-SBOM-Compatibility).

### Workflow grants, visibility and backup schemas

Preserve the stable EX permission bits when merging upstream workflow/read changes.
Upstream bits `16/32/64/128` collide with EX view-resource/view-workflow/edit/start privileges.
Use the EX aliases and new read/approve bits, and translate external backup masks by source schema.
Canonical migrations `2.20.17` and `2.20.18` are adapted to immutable EX role IDs; shipped SQL and template allow/deny masks remain unchanged.
Keep workflow policies, approval snapshots, separation of duties, administrator-only grant management and authorization transaction locks around the new grant authority.
Task lists, direct logs, events and live updates require the same visibility decisions.
See [ADR 0056](ADR-0056-Workflow-Grants-and-Read-Permissions).

### Frontend stack and build artifacts

Port shared and EX components to the same Vue and Vuetify versions. Verify Vite production assets, hidden debug maps and Vitest component behavior together. See [ADR 0057](ADR-0057-Upstream-Frontend-Toolchain).
