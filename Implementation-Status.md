<a id="current-slice"></a>

The frontend uses the upstream Vue 3, Vuetify 4, Vite and Vitest stack. See [ADR 0057](ADR-0057-Upstream-Frontend-Toolchain). LDAP group-to-role mapping uses immutable IDs through [managed LDAP](LDAP#group-to-role-mapping).

Runner authentication and heartbeat compatibility follow [ADR 0058](ADR-0058-Runner-Authentication-and-Heartbeat). [Local accounts](Local-Accounts#change-a-local-password) documents password confirmation on both API routes.

Inventory file paths follow [ADR 0067](ADR-0067-Inventory-Path-Validation). Direct project secret reads and confirmed credential deletion follow [ADR 0065](ADR-0065-Direct-Project-Secret-Reads); fork dialogs follow [ADR 0066](ADR-0066-Upstream-Dialog-Frame).

## Delivery history

- [x] UX overhaul — usable administration, authentication and permissions
  - [x] Administration area with its own sections; settings moved out of System information
  - [x] LDAP setup in five numbered steps with presets, per-stage diagnostics and directory group search
  - [x] Directory sign-in only through an enabled group mapping; lost mappings revoke roles, sessions and API tokens
  - [x] Project permissions per resource type and action, with a migration that keeps every role's access
  - [x] Permission ID lists in the API for browsers; role matrix, grouped summaries and effective permissions in the UI
  - [x] User deactivation, password changes that end sessions, truthful test alerts, safe schedule defaults
  - [x] Task summary names why a task failed before any host ran; activity filter by person
  - [x] WCAG 2.2 AA on the overhauled pages (axe-core scan without violations, light theme)
  - [x] Seven-task usability rerun with first-time participants
  - See [Project roles](Project-Roles), [LDAP](LDAP), [Administration](Administration), [ADR 0061](ADR-0061-Usable-UX-Over-Minimal-UI-Change), and [ADR 0062](ADR-0062-Fork-Owned-Frontend).

- [x] Maintenance — Workflow grants and read permissions
  - [x] Preserve EX permission bits, immutable role identities, template denies and workflow policies
  - [x] Add workflow-scoped grants, project read and explicit workflow approval eligibility
  - [x] Apply object visibility consistently to task history, events, live delivery and backup exports
  - [x] Import upstream backup formats 2–4 through explicit translation and retain EX allow/deny round trips
  - [x] Adapt the new canonical migrations without changing shipped migration identities
  - See [Project roles](Project-Roles), [Workflows](Workflows#workflow-permissions), [Projects](Projects#backup-and-restore), and [ADR 0056](ADR-0056-Workflow-Grants-and-Read-Permissions).

- [x] Maintenance — Configurable session inactivity
  - [x] Apply configurable inactivity alongside absolute session lifetime in both authentication paths
  - [x] Preserve bounded durations, missing-auth defaults and the legacy maximum-lifetime environment fallback
  - [x] Keep the exported default and LDAP identity profile policy compatible
  - See [Local accounts](Local-Accounts#session-lifetime), [Configuration reference](Configuration-Reference), and [ADR 0055](ADR-0055-Session-Inactivity-Compatibility).

- [x] Maintenance — Backup format 2, String secrets and API client
  - [x] Import Semaphore UI format 2 backups while keeping versionless EX exports and immutable role IDs
  - [x] Grant imported slug permissions only to roles of the same file or built-in roles and report the rest for manual assignment
  - [x] Delete a project again when its restore or setup fails, and refuse a second permission entry per role and template
  - [x] Accept String keys as integration secrets and reject unknown key types
  - [x] Add the `semaphore client` REST API command line
  - See [Projects](Projects#backup-and-restore), [Integrations](Integrations#auth-secrets), [CLI: Client](CLI-Client), and [ADR 0052](ADR-0052-Upstream-Backup-Format-2-Compatibility).

- [x] Maintenance — HTTP listen-port compatibility
  - [x] Accept integer and string ports in YAML/JSON while retaining environment overrides and defaults
  - [x] Normalize server binding and fallback public URLs through the upstream port type
  - [x] Reject unsupported port types without logging their contents
  - See [Configuration](Configuration-File#server-example) and [ADR 0049](ADR-0049-Listen-Port-Compatibility).

- [x] Maintenance — Initial API loading compatibility
  - [x] Load identity, system metadata and saved preferences concurrently without publishing partial authentication state
  - [x] Reuse task JWT policy in create/edit/copy forms while preserving task groups and permissions
  - [x] Keep Ansible probing in administrator diagnostics and align both general-info API schemas
  - See [ADR 0048](ADR-0048-Initial-API-Loading-Compatibility).

- [x] Maintenance — Redis Sentinel compatibility
  - [x] Discover promoted Redis primaries with separate Sentinel/data-node credentials and shared per-node connection ownership
  - [x] Preserve SQL task/schedule/workflow authority, stable node IDs and bounded audit leases
  - [x] Retain standalone Redis configuration and expose the selected backend in administrator diagnostics
  - See [High availability](High-Availability#redis-sentinel) and [ADR 0047](ADR-0047-Redis-Sentinel-Compatibility).

- [x] Maintenance — Release binary SBOM compatibility
  - [x] Generate a CycloneDX report for each release executable with the actual linked modules, build settings and hashes
  - [x] Install the pinned generator in both package workflows
  - [x] Preserve the existing Go and npm SPDX inventory and human-readable license workflow
  - See [Product builds](Product-Builds#cyclonedx-release-reports) and [ADR 0046](ADR-0046-Release-SBOM-Compatibility).

- [x] Maintenance — Integration branches and project entry permissions
  - [x] Apply the reserved template webhook branch parameter through existing EX validation and admission
  - [x] Preserve workflow survey semantics and shared-checkout policy
  - [x] Hide project creation and restore controls without permission and return HTTP 403 for denied writes
  - [x] Keep the login form within desktop and mobile viewports
  - [x] Adopt the upstream server-image password-hash library replacement
  - See [Integrations](Integrations), [Projects](Projects), and [ADR 0045](ADR-0045-Integration-Branch-and-Project-Access-Compatibility).

- [x] Maintenance — Global roles and workflow integration compatibility
  - [x] Preserve one EX role authority, immutable IDs, revision checks and protected administrator boundaries
  - [x] Align canonical and alias role APIs with the EX wire contract and full permission catalog
  - [x] Bind workflow integrations to the authenticated editor and recheck that principal on every delivery
  - [x] Preserve target and run provenance while clearing restored execution authority
  - [x] Keep published migration `2.20.14` immutable and verify the anchored EX delta on supported databases
  - See [Global and template roles](Global-Template-Roles), [Integrations](Integrations), and [ADR 0044](ADR-0044-Global-Role-and-Workflow-Integration-Compatibility).

- [x] Maintenance — Workflow surveys and OIDC mapping compatibility
  - [x] Preserve survey definitions and bindings in immutable versions and answers in run snapshots
  - [x] Bind execution review to answers, reject secret/cross-project survey bindings and retain existing typed parameters
  - [x] Adapt administrator mappings to the existing OIDC ownership authority with atomic revocation and protected administrators
  - [x] Keep published migrations immutable and add the anchored EX survey delta
  - [x] Adopt phased runner timeouts and the five-second job polling default
  - See [Workflow surveys](Workflow-Parameters-Overrides#workflow-surveys), [OIDC mappings](OIDC-Group-Mapping), and [ADR 0043](ADR-0043-Upstream-Survey-and-Mapping-Compatibility).

- [x] Maintenance — Multiple project-role compatibility
  - [x] Assign multiple project roles with revision checks and atomic last-administrator protection
  - [x] Preserve immutable identities, directory ownership, workflow role references and template deny precedence
  - [x] Retain canonical migrations `2.20.12` and `2.20.13` with additive EX-compatible schema and guarded rollback
  - [x] Preview role deletion impact and retain canonical audit metadata
  - See [Teams](Teams), [Project roles](Project-Roles), and [ADR 0042](ADR-0042-Multiple-Role-Compatibility).

- [x] Maintenance — Audit browser, filters and downloads
  - [x] Preserve canonical upstream migration `2.20.11` and independent EX identities
  - [x] Browse retained events with administrator access, cursor paging and included filters
  - [x] Download complete CSV/JSONL envelopes with explicit resource bounds and safe failure behavior
  - [x] Preserve the legacy EX audit endpoint and its delegated permissions at the existing path
  - See [Audit log](Audit-Log) and [ADR 0036](ADR-0036-Audit-Browser-Compatibility).

- [x] Maintenance — Audit retention and repository path suggestions
  - [x] Preserve canonical migration `2.20.10` and database-clock retention with explicit unexported-event deletion semantics
  - [x] Expose real Enhanced Syslog/HEC backlog and failed-send metrics through the shared registry
  - [x] Preserve manual template paths and confined application-specific file/directory suggestions
  - See [Audit log](Audit-Log), [Task templates](Task-Templates), and [ADR 0035](ADR-0035-Retention-and-Repository-Picker-Compatibility).

- [x] Maintenance — HEC audit export and repository browse compatibility
  - [x] Deliver canonical audit events over verified HTTPS HEC with durable destination cursors and HA ownership
  - [x] Preserve Syslog alongside HEC and reject conflicting destination IDs
  - [x] Recover incomplete repository checkouts with serialized, cancellable browse access
  - [x] Redact repository and host-mapping credentials in debug output
  - See [Audit log](Audit-Log), [Repositories](Repositories), and [ADR 0034](ADR-0034-HEC-and-Repository-Compatibility).

- [x] Maintenance — Resource, task and runner audit compatibility
  - [x] Record active EX resource and task paths with trusted actor and trigger provenance
  - [x] Preserve preflight/admission policy, conditional HA transitions and graceful-stop evidence
  - [x] Delete secret storages and dependent credentials atomically
  - [x] Carry task/workflow identity through local, remote and container execution
  - See [Audit log](Audit-Log), [task environment](Environment-Variables#task-and-workflow-identity), and [ADR 0033](ADR-0033-Resource-and-Task-Audit-Compatibility).

- [x] Maintenance — Private Galaxy dependency authentication
  - [x] Reuse repository credentials alongside project host mappings
  - [x] Preserve task-scoped SSH selection and quoted host-policy paths
  - [x] Apply the shared authentication policy to container dependency bootstrap
  - [x] Mask repository secrets and URL-encoded forms at the task-log boundary
  - See [Ansible requirements](Ansible#galaxy-requirements) and [ADR 0032](ADR-0032-Galaxy-Credential-Compatibility).

- [x] Maintenance — Upstream audit logging and TLS Syslog compatibility
  - [x] Preserve canonical migration 2.20.9 and independent EX history
  - [x] Record authentication, identity and role-definition events through active EX handlers while preserving MFA, permissions and CAS
  - [x] Deliver the canonical envelope over verified TLS with durable cursors and bounded HA lease handling
  - [x] Preserve the existing signed webhook stream independently
  - [x] Correct SQLite WAL transaction entry for atomic task status and notification writes
  - See [Audit log](Audit-Log), [ADR 0030](ADR-0030-Audit-Logging-Compatibility) and [ADR 0031](ADR-0031-SQLite-Write-Transactions).

- [x] Maintenance — Upstream workflow editor and revision compatibility
  - [x] Adopt the canvas controls, quick-add, keyboard navigation and undo/redo while retaining EX authoring controls
  - [x] Project revision reads onto immutable EX versions, retaining CAS, permissions and run snapshots
  - [x] Preserve canonical migration 2.20.8 with independent EX history and portable rollback
  - [x] Retain both workflow-start routes and protect active runs from project deletion
  - See [ADR 0029](ADR-0029-Workflow-Revision-Compatibility) and [Workflow editor](Workflow-Editor-Validation).

This checklist records earlier delivery and verification work. It is not the current operator runbook: references below to rebases, documentation sites or former pipelines describe historical work.
Use [Product capabilities](Product-Capabilities), [Product builds](Product-Builds), [Wiki maintenance](Editing-the-Wiki) and [Upstream maintenance](Upstream-Maintenance) for current behavior.

- [x] Managed task groups and Terraform graceful stop — [v2.20.0-ex.2.1.1](https://github.com/freefair/semaphore-ex/releases/tag/v2.20.0-ex.2.1.1)
  - [x] Project-owned groups, explicit grants and owner-scoped mutation permissions
  - [x] Template group selection, runner intersections and atomic HA admission
  - [x] Docker execution checks with two server nodes, real runners and delayed Terraform unlock
  - [x] Provider resource/data source, template bindings, import and lifecycle acceptance
  - [x] Complete final product gates and publish the signed release
  - See [Task groups](Task-Groups) and [ADR 0023](ADR-0023-Task-Groups-and-Terraform-Shutdown).

- [x] Maintenance — Effective feature-flag documentation
  - [x] Distinguish parsed configuration, persisted lifecycle, and authorization controls
  - [x] Document boolean defaults and named application/provider flags in the configuration reference
  - [x] Verify all twelve audit findings, rendered reference, and locale fallbacks

- [x] Maintenance — Upstream generated SSH key compatibility
  - [x] Preserve dedicated generation and confirmed rotation, encrypted persistence, and public metadata
  - [x] Adopt image-only dependency installation while retaining product build metadata
  - [x] Complete focused, browser, Terra, and retained full-product gates
  - [x] Publish verified documentation and application commits after approval

- [x] Maintenance — Git SSH command construction
  - [x] Emit one SSH executable and share host-key options across both Git command builders
  - [x] Use the documented known-hosts fallback while preserving the configured verification mode
  - [x] Verify command arguments and retain task-scoped identity regressions ([ADR 0017](ADR-0017-SSH-Host-Policy))

- [x] Maintenance — Deterministic audit retry regression
  - [x] Separate service retry outcomes from TLS scheduling and transport timeout classification
  - [x] Retain signed HTTPS delivery, stable event identity, authorization, and durable attempt assertions
  - [x] Preserve production deadlines and retry behavior ([ADR 0016](ADR-0016-Audit-Retry-Tests))

- [x] Maintenance — Upstream process cancellation compatibility
  - [x] Preserve synchronized cancellation, process-group cleanup, and graceful-stop finalization
  - [x] Keep SQL-authoritative task admission and task-scoped SSH cleanup
  - [x] Adapt cancellation fixtures to the fork's waiting-state and public stop contracts
  - [x] Retain the generated frontend placeholder and translated quickstart video

- [x] Maintenance — Independent release image caches
  - [x] Keep cache metadata with each published server or runner image
  - [x] Avoid Docker writes to the shared Actions cache quota
  - [x] Preserve cold-cache fallback and fatal build/push errors
  - [x] Keep manual Beta dry runs import-only

- [x] Task-scoped Repository SSH identity
  - [x] Offer Repository and Inventory SSH identities through one task agent
  - [x] Preserve Inventory host authentication and Repository clone behavior
  - [x] Cover requirements, all task apps, remote runners and container execution
  - [x] Verify nested Git authentication and cleanup after failure or cancellation
  - [x] Support project defaults, always-included keys and template/run overrides
  - [x] Route explicit hosts and require mappings from five distinct identities
  - [x] Publish documented behavior and signed EX release [v2.20.0-ex.2](https://github.com/freefair/semaphore-ex/releases/tag/v2.20.0-ex.2)

- [x] Terraform provider integration
  - [x] Persist environment storage bindings and accept Terragrunt inventories
  - [x] Provide stable API-token references and revision-guarded trigger deletion
  - [x] Expose the template permission catalog and normalize JWT audiences
  - [x] Implement encrypted HTTP state, alias credential bindings, and durable locks
  - [x] Document explicit legacy state rekey/check and append migration 2.20.70
  - [x] Complete provider acceptance and final server regression gates

- [x] Maintenance — Upstream reference and navigation compatibility
  - [x] Merge source-driven reference generation and upstream logging/lint updates
  - [x] Preserve full-product behavior, security guidance, and canonical locale fallbacks
  - [x] Retain upstream documentation navigation and moved-page redirects
  - [x] Publish verified documentation and application commits, then verify their workflows

- [x] Maintenance — First production-ready fork release
  - [x] Build with Go 1.26.8 everywhere and clear reachable govulncheck findings
  - [x] Point module requirements at the synced upstream revision so Dependabot stops reporting fixed advisories
  - [x] Apply non-breaking frontend dependency updates and pin vuetify-loader to a working line
  - [x] Tag scheme `vX.Y.Z-ex.N`, gated release workflows, ghcr.io images, `semaphore-ex` packages
  - [x] Release notes from CHANGELOG.md, signed checksums with the committed public key
  - [x] Fork identity: README, SECURITY.md, issue templates, package and image metadata, third-party licenses
  - [x] Documentation published from the docs fork through GitHub Pages
  - [x] Release procedure in `maintenance/RELEASING.md`

- [x] Maintenance — Upstream session, template, and runner compatibility
  - [x] Map unique template names and error-alert suppression to local migrations 2.20.68 and 2.20.69
  - [x] Preserve error-alert suppression in immutable template versions and fingerprints
  - [x] Resolve task template names before enforcing template-specific permissions
  - [x] Preserve HA runner assignment, finalization, and redacted diagnostics
  - [x] Retain negative temporary workflow IDs and authored public Swagger fragments

- [x] Maintenance — Repeatable upstream merges for the long-lived fork
  - [x] Preserve shipped migration IDs with an append-only ownership ledger
  - [x] Inventory exported seams and detect inherited placeholders with behavioral coverage
  - [x] Retain exact-ref assessments, conflict previews, and verification evidence
  - [x] Adopt Enhanced-module and focused-UI boundaries for future changes
  - [x] Measure serial and bounded parallel docs builds and verify canonical security fallbacks
  - [x] Codify regular merges, ordinary pushes, and explicit recovery-point cleanup

- [x] Maintenance — Upstream delay-node and working-directory compatibility
  - [x] Rebase application and documentation histories while preserving every fork commit
  - [x] Preserve shipped migration IDs and append upstream schema additions
  - [x] Publish multilingual full-product documentation and verify canonical security fallbacks
  - [x] Verify durable delay transitions, immutable template directories, and local release gates
  - [x] Assess [future update options](Upstream-Update-Options) without changing the maintenance strategy

- [x] Maintenance — Rebase full-product fork onto upstream `develop`
  - [x] Diagnose and fix the pre-existing red Full Product Build and Dev pipelines
    - [x] Generate the embedded frontend before clean-checkout Go compilation
    - [x] Pass complete VCS metadata into the gitless HA image build
    - [x] Update Dredd workflow fixtures to current atomic interfaces
  - [x] Register and verify the official root and documentation upstream remotes
  - [x] Rebase the 224-commit product stack onto current `semaphoreui/semaphore`
    - [x] Preserve upstream UI, logging, runner, IAM, and dependency updates during conflict resolution
    - [x] Add the new fail-closed `StorageRequiresSecret` Enhanced seam and regression coverage
  - [x] Document the feature map, conflict invariants, verification gates, and guarded push procedure
  - [x] Create and validate the reusable `semaphore-upstream-sync` Codex skill
  - [x] Complete final product build, browser, and Terra security verification
    - [x] Build the full product and run root plus Enhanced Go verification
    - [x] Verify Vault/OpenBao and workflow editor behavior in Chromium at desktop and mobile widths
    - [x] Confirm the three remaining frontend failures reproduce on the exact upstream base
    - [x] Complete the Terra security diff scan with full changed-file coverage and no reportable findings
  - [x] Repair post-push pipeline regressions
    - [x] Make MySQL and MariaDB forward/rollback migrations portable
    - [x] Supply required Dredd query examples
    - [x] Fix HA approval setup and PostgreSQL integer-boolean bindings
    - [x] Recover concurrent idempotent workflow starts across HA nodes
    - [x] Re-run the complete local release gates
    - [x] Reproduce and repair the full-product Dredd contract fixtures locally
    - [x] Make project-role locking portable across MySQL and MariaDB
    - [x] Make workflow graph inserts independent of `LONGTEXT` defaults and reserved identifiers
    - [x] Diagnose and repair HA node recovery after a Docker network partition
      - [x] Confirm the failure boundary from the GitHub report artifact
      - [x] Reproduce the exact fault sequence with retained container diagnostics
      - [x] Prevent stale task generations from releasing the current control lease
      - [x] Bound cluster SQL operations so broken connections can be replaced
      - [x] Hydrate SQL-authoritative runner assignments on every HA node
      - [x] Start the recovery runner only after the old assignment is revoked
      - [x] Verify partition and later dependency recovery inside each node instead of through Docker's transient host-port forwarding
      - [x] Keep rolling-replacement drain and readiness checks independent of stale published node ports
      - [x] Verify the root-cause fix through the complete HA resilience gate
  - [x] Push root `develop` with an exact force-with-lease and verify required GitHub pipelines

<a id="all-slices"></a>

- [x] 001 — Core contract
- [x] 002 — Dual-build verification
- [x] 003 — Capability lifecycle
- [x] 004 — Migration matrix
- [x] 005 — Security and observability baseline
- [x] 010 — Project runner registration
- [x] 011 — Runner lifecycle
- [x] 012 — Runner health and history
- [x] 013 — Runner reconciliation
- [x] 014 — Tag placement
- [x] 015 — Executor image
- [x] 016 — Runner secure mode
- [x] 020 — Task summary
- [x] 021 — Structured file logs
- [x] 022 — Audit webhook export
- [x] 023 — Debug log filtering
- [x] 024 — Vault and OpenBao runtime secrets
- [x] 025 — Managed secret storage
- [x] 026 — TOTP capability lifecycle
- [x] 027 — LDAP capability lifecycle
- [x] 030 — Workflow editor and validation
- [x] 031 — Linear workflow run
- [x] 032 — Conditional parallel workflow
- [x] 033 — Workflow artifacts
- [x] 034 — Workflow parameters and overrides
- [x] 035 — Workflow triggers
- [x] 036 — Workflow approvals
- [x] 037 — Workflow reconciliation
- [x] 040 — HA cluster dashboard
- [x] 041 — Cross-node coordination
- [x] 042 — HA task recovery
- [x] 043 — HA workflow progression
- [x] 044 — HA resilience verification
- [x] 045 — Custom project roles
- [x] 046 — Global and template roles
- [x] 047 — LDAP group mapping
- [x] 048 — OIDC group mapping
- [x] 050 — Docker executor
- [x] 051 — Docker executor hardening
- [x] 052 — Kubernetes executor
- [x] 053 — Kubernetes executor hardening
- [x] 054 — Workflow RBAC and role approvals
- [x] 055 — Workflow versions and cross-project references
- [x] 056 — Notification governance
- [x] 057 — PagerDuty delivery
- [x] 058 — Opsgenie delivery
- [x] 059 — ServiceNow delivery
- [x] 060 — Global credential grants
- [x] 061 — Credential resolution and audit. Variable Groups pass granted global credentials to every task as extra or environment variables; schedules and integrations consume them through a fenced credential principal. Global Infisical connections supply values within administrator scopes and PAM routes for selected projects. Connections are tested and browsed by name; global connections are Infisical, Vault or OpenBao; project Infisical storages supply Key Store values. See [ADR-0063](ADR-0063-Global-Secrets-For-Tasks) and [ADR-0064](ADR-0064-Browse-Secret-Stores). DVLS, AWS Secrets Manager and Azure Key Vault storages are not browsable. Reading from a licensed Infisical instance is verified against a protocol fake, not a live instance.
- [x] 062 — Server-generated SSH keys
- [x] 063 — Template search
- [x] 064 — Per-schedule timezones
- [x] 070 — Execution preflight. Task reviews load automatically and refresh after input changes; one Run action submits the displayed signed review. Runner heartbeat refreshes preserve unchanged online placement bindings.
- [x] 071 — Deployment windows
- [x] 072 — Policy guardrails
- [x] 073 — Signed webhooks
- [x] 074 — Artifact retention and provenance
- [x] 075 — Infisical PAM SSH routing for local-executor tasks. The execution review lists routed hosts. Container tasks and a run against a licensed Infisical instance are open.
- [x] 076 — Task-private SSH control path for every local task. See [ADR-0051](ADR-0051-Task-Private-SSH-Control-Path).
