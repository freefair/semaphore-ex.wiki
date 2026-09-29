<a id="workflow-editor-and-definition-validation"></a>

Semaphore EX provides a project-scoped workflow authoring and execution contract. Authorized project users can create, connect, move, validate, save, reopen, and edit a graph. SQL remains the durable authority, and the backend validates every definition before persistence.

## Definition contract

A workflow definition has `definition_version: 1` and a monotonically increasing `revision`. The definition contains metadata plus nodes and directed edges:

- Node and edge `id` values are stable after the first save. The editor uses negative temporary IDs for unsaved elements; the server returns positive persisted IDs.
- Workflow metadata includes `max_parallel_tasks`, with a default of 4 and an accepted range of 1 through 32.
- Nodes store their kind, optional display name, task template reference (local or an approved cross-project version), join and approval settings, task parameters, note text, and canvas coordinates.
- Edges store source and destination node IDs, execution condition, an optional typed condition expression, and an optional display label.
- Note nodes are annotations. They do not participate in the executable graph and cannot have edges.

The current size bounds are 200 nodes and 1,000 edges per workflow.

## Persistence and concurrency

Create and update operations persist workflow metadata, nodes, edges, and task parameters in one SQL transaction. An error in any graph mutation rolls the complete operation back.

Updates use compare-and-swap semantics on `revision`. A successful update increments the revision. A request with a stale revision returns HTTP `409` with code `WORKFLOW_REVISION_CONFLICT` and, when it is still readable, the current server definition. The editor keeps local changes until the user explicitly reloads the server version.

Migration `v2.20.14` adds the definition version and revision to workflow templates and display metadata to nodes and edges. Existing definitions receive schema version 1 and revision 1.

Migration `v2.20.16` adds the bounded parallelism setting, explicit join mode, compiled condition storage, and immutable node result storage.
Existing workflows receive parallelism 4 and `all-successful` joins.

## Validation

The backend normalizes safe defaults and then validates:

- supported definition version and required name;
- node and edge count limits;
- non-zero, unique node and edge IDs;
- supported node kinds, join modes, edge conditions, and the parallelism bound;
- typed condition expressions over the allow-listed immutable result fields;
- existing edge endpoints, self-edges, cycles, exactly one executable root, and disconnected executable nodes;
- note-node edge restrictions and approval-node field rules; and
- local task template ownership and explicitly granted, versioned cross-project references.

Validation issues are stable API data with `code`, human-readable `message`, and a `path`. Issues tied to a graph element also include `node_id` or `edge_id`. Examples include `WORKFLOW_CYCLE`, `WORKFLOW_DISCONNECTED`, `WORKFLOW_EDGE_SOURCE_MISSING`, and `WORKFLOW_TEMPLATE_NOT_IN_PROJECT`.

Client validation mirrors the structural rules for immediate feedback, but it is advisory. The server result remains authoritative, and invalid definitions are never written by create or update endpoints.

## HTTP contract

All paths are scoped below `/api/project/{project_id}`. Reads require `workflow.view`; create, validate, and ordinary updates require `workflow.edit`; delete and changes to access or approval-role policies require `workflow.administer`. Workflow-specific view and start policies further narrow the matching base permissions.

| Method and path | Purpose | Success |
|---|---|---|
| `GET /workflows` | List project workflow definitions | `200` |
| `POST /workflows/validate` | Validate without persistence | `200` with `{ valid, issues }` |
| `POST /workflows` | Validate and create atomically | `201` |
| `GET /workflows/{workflow_id}` | Read one complete definition | `200` |
| `PUT /workflows/{workflow_id}` | Validate and update with revision CAS | `200` |
| `DELETE /workflows/{workflow_id}` | Delete the definition | `204` |

Create and update return `422 WORKFLOW_VALIDATION_FAILED` with located issues when the graph is invalid. Project scoping is derived from the authenticated route context; request body IDs cannot move a workflow or template reference across projects.

Create, validate, and update accept workflow definition bodies up to 8 MiB. Larger requests are rejected before JSON decoding with HTTP `413` and code `WORKFLOW_DEFINITION_TOO_LARGE`; the 200-node and 1,000-edge semantic limits remain a separate validation boundary.

## Canvas interactions

Use the palette or the canvas quick-add control to insert nodes. The canvas provides zoom, fit, tidy-up, and keyboard navigation. Undo and redo apply to graph edits; saving, discarding, reloading, or restoring a definition starts a new editing history. Leaving with unsaved changes requires confirmation.

Expression edges retain their expressions and labels when moved, reconnected, or saved. EX node properties remain available in the side panel, including artifacts, parameters, approval policies, and pinned cross-project references.

## Editor lifecycle

The editor keeps the last loaded or saved definition as its baseline. **Discard** restores that baseline, including layout. **Validate** calls the authoritative validation endpoint. **Save** first validates, then replaces the local graph with the server response so temporary IDs and the new revision are adopted. A revision conflict leaves the local graph untouched and exposes an explicit action to reload the current server definition.

The execution semantics for conditions, joins, branch skips, and parallel scheduling are documented in [Conditional Parallel Workflows](Workflow-Conditional-Parallel).
Typed downstream values and their value-free provenance contract are documented in [Workflow Artifacts](Workflow-Artifacts).
[Triggers](Workflow-Triggers), [approvals](Workflow-Approvals), and
[granted cross-project references](Task-Templates#cross-project-template-sharing)
are implemented. Saved definitions also have immutable version history:

| Method and path | Purpose |
|---|---|
| `GET /workflows/{workflow_id}/versions` | List saved versions. |
| `GET /workflows/{workflow_id}/versions/{version_number}` | Read one saved definition. |
| `GET /workflows/{workflow_id}/versions/diff?from=N&to=N` | Compare two versions. |
| `POST /workflows/{workflow_id}/versions/{version_number}/restore` | Create a new revision from a saved definition. |

History reads require workflow visibility. Restore requires edit permission and
also administer permission when the restored access or approval policy changes.
A version message is optional and limited to 512 bytes. A restore revalidates
current references and permissions; it does not rewrite existing runs.

## Revision API compatibility

`GET /workflows/{workflow_id}/revisions` lists immutable definition revisions, newest first, using the existing bounded `count` and `before` pagination contract. `GET /workflows/{workflow_id}/revisions/{revision_id}` returns a readable historical definition. The public revision ID is the immutable EX version ID, not the ordinal version number or the physical upstream graph-revision ID.

Semaphore EX retains all saved revisions. `has_runs` indicates whether a run references that exact version. Both endpoints enforce current workflow visibility and historical-definition access through the existing version service. See [ADR 0029](ADR-0029-Workflow-Revision-Compatibility).
