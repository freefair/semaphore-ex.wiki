## Decision

Status: accepted.

Resolve inventory membership inside the task execution context before each
normal Ansible playbook run. Offer the same operation explicitly through a
normal task with `params.inventory_refresh=true`, returning after resolution
without executing the playbook.

Refresh is discovery-only even when the selected template is a Build template.
It receives no build version and never starts autorun deployment tasks after local or remote completion.
Refresh tasks cannot be selected as deployment build sources. Build numbering and the deployment build selector skip refresh records, including older records carrying a version; paging preserves access to earlier real builds.

## Context and alternatives

Inventory files, scripts, plugins, vaults, and template variables are evaluated
by Ansible on the selected executor. Parsing only static configuration on the
API server cannot reproduce those inputs. Inferring membership from executed
hosts excludes never-executed hosts and hosts excluded by a playbook pattern or
limit. Both alternatives would make a host browser present incomplete data as
complete membership.

A bundled wrapper is shared by local execution and Docker/Kubernetes task
bundles. The wrapper invokes `ansible-inventory --list` with inventory-relevant
arguments and the playbook directory, captures raw output privately, and emits
bounded host/group records. Vault prompt responses are converted to private
temporary password files for inventory resolution; values are removed from the
environment before the inventory subprocess and playbook run.

The local resolver directory and script retain private permissions and are owned by the configured process user, allowing the Ansible subprocess to read them after changing user.

## Persistence and history

The independent EX migration `2.20.5-ex1.5` introduces assignment-scoped
inventory snapshots and host rows, plus the runner refresh capability field.
Snapshots become ready only after the expected number of distinct hosts has
arrived. Idempotent ingestion and transactional row locking support split,
replayed, and out-of-order runner reports. Ready and failed snapshots are
terminal and ignore later frames. Failures retain the last successful list.

History queries use normalized Ansible execution events. Inventory identity
comes from the snapshot captured for the run, or an older immutable reviewed
execution envelope. A template's current inventory selection cannot reassign
past execution. Task retention cascades to the associated snapshots.

## Boundaries

Host/group observations contain no hostvars or raw inventory diagnostics and
are not authorization inputs. Inventory and repository code retain the
existing task execution authority. HTTP consumers enforce project, template,
and workflow read access. Cross-project workflow inventories require a separate
provenance model before they can enter a consumer project's host view.

`X-Runner-Inventory-Refresh: 1` is an explicit capability, independent of release
version strings. Omission clears stored support. Placement rejects unsupported
runners, and dispatch rechecks support before emitting job data or resolving
credentials. This prevents legacy runners from ignoring the flag and running
the playbook during a refresh.

## API

- `GET /api/project/{project_id}/hosts` searches and pages current membership.
- `GET /api/project/{project_id}/hosts/tasks` pages actual execution history for
  an inventory and host.
- `GET /api/project/{project_id}/inventory/{inventory_id}/hosts/snapshots` returns
  recent resolution metadata.
- Existing task preview/start endpoints accept the Ansible boolean parameter
  `params.inventory_refresh`. Existing task log endpoints serve output.

See [Hosts](Hosts) for the user-facing flow.
