<a id="workflows"></a>

Workflows let you chain multiple task templates into a directed graph (DAG) with
branching, approvals, and timed pauses. A workflow run progresses automatically
as each step finishes — you design the graph once in the visual editor, then
launch runs from the Workflows page.

> **Info**
>
> Workflows are included in Semaphore EX. Configuration and project permissions control
> access to the Workflows menu.

<a id="overview"></a>

## Overview

A workflow consists of:

- **Nodes** — steps in the graph (run a template, wait for approval, pause for a
  delay, or annotate with a note).
- **Edges** — connections between nodes, each labeled with a **condition** that
  controls when the downstream node starts.

When you start a workflow, Semaphore creates a **workflow run**. The server
drives progression: as tasks complete, approvals are resolved, or delays expire,
downstream nodes are launched according to the edge conditions.

## Workflow permissions

A workflow administrator can open **Permissions** to grant a project or built-in role access to that workflow.
The available grants are view, run, edit, and approve.
An action grant includes visibility; removing visibility clears its actions.
Project-wide workflow rights and workflow-specific grants combine, then the EX access policy narrows what the member may do.
Editing a workflow does not itself permit changing its grants.

Approval still requires the frozen approval role policy and separation-of-duties rules.
An approval grant alone cannot override either rule.
Members without project-wide read see only the templates and workflows they are allowed to read, and hidden build templates do not break the task dialog.

See [ADR 0056](ADR-0056-Workflow-Grants-and-Read-Permissions) for the API bit values and migration contract.

<a id="creating-a-workflow"></a>

## Creating a workflow

1. Open your project and go to **Workflows**.
2. Click **New Workflow**.
3. In the graphical editor:
   - Drag nodes from the palette onto the canvas, or use quick-add.
   - Use canvas zoom, fit, tidy-up, and undo/redo controls as needed.
   - Connect nodes by dragging from one node's output handle to another.
   - Click a node or edge to edit its properties in the side panel.
4. Set a **name** (and optionally a **start version** for run versioning).
5. Fix any problems listed in the **Problems** panel, then click **Save**.

![Workflow editor](https://raw.githubusercontent.com/wiki/freefair/semaphore-ex/static/assets/workflow-editor.webp)

The editor validates the graph before saving. A valid workflow must have at least
one node, exactly one starting node (no incoming edges), no cycles, and complete
configuration on every executable node.

<a id="node-kinds"></a>

## Node kinds

| Kind | Purpose |
|------|---------|
| **Task** | Runs a task template. You can override template parameters (inventory, environment, Ansible limit, extra CLI arguments) per node via **task params**. |
| **Approval** | Pauses the run until a user with permission approves or rejects. Optionally set a timeout (seconds) and an approval message. |
| **Delay** | Waits for a configured number of seconds before continuing to downstream nodes. Useful for cooling-off periods, maintenance windows, or spacing out dependent steps. |
| **Note** | Free-form annotation on the canvas. Note nodes do not execute and are not connected by edges — they are for documentation only. |

<a id="convergence"></a>

### Convergence

Use **Join mode** in the node property panel:

| Mode | Readiness |
|---|---|
| `all-successful` (default) | Every selected predecessor must succeed. |
| `all-complete` | Every selected predecessor must finish, regardless of result. |
| `any-successful` | One selected predecessor must succeed. |

Edge conditions select predecessors. A branch with no selected predecessor becomes
`skipped`; `always` does not reactivate skipped branches. Independent ready task
nodes can run concurrently, up to **Max parallel tasks** (default 4, range 1–32).
See [Conditional parallel workflows](Workflow-Conditional-Parallel).

<a id="delay-nodes"></a>

### Delay nodes

A delay node pauses the workflow run for the configured duration (minimum 1
second, maximum 2147483647 seconds). The deadline survives server restarts and
does not occupy a task worker slot. While waiting:

- The run stays in **running** status.
- The run view shows a live countdown on the delay node.
- Downstream nodes connected via edges are not started until the delay completes.

If the workflow run is **stopped** while a delay is active, the delay is
canceled and the run ends in **canceled** status after stop reconciliation.

<a id="approval-nodes"></a>

### Approval nodes

When the run reaches an approval node, status changes to **approval** until
someone approves or rejects. Approve/Reject controls appear on the run view.
The approval remains pending until its role policy and distinct-approver requirement are satisfied. A rejection blocks the approval node. See [Workflow approvals](Workflow-Approvals) for role coverage, separation of duties, and timeout outcomes.

<a id="edge-conditions"></a>

## Edge conditions

Each edge has a condition that determines when the downstream node becomes ready:

| Condition | Downstream starts when the upstream node… |
|-----------|-------------------------------------------|
| **On success** | Finishes successfully (default). |
| **On failure** | Ends `failed`, `canceled`, or `stopped`. |
| **Always** | Finishes in a terminal state other than `skipped`. |
| **Expression** | Its immutable result satisfies a typed boolean expression. |

Use **On failure** branches for compensating actions or notifications. Use
**Always** when the next step should run regardless of outcome.

<a id="running-and-monitoring"></a>

## Running and monitoring

- **Run workflow** — starts a new run from the Workflows list.
- **Run view** — full-screen graph with live status on each node (running, success,
  failed, approval, delay countdown).
- **Stop** — users with workflow visibility and `workflow.stop` request a durable
  stop. The run enters `stopping`; reconciliation stops active tasks, cancels
  pending approvals, and finishes the run as `canceled`.
- **Retry reconciliation** — users with `workflow.administer` can recover a
  quarantined run. This repairs progression; it does not rerun finished tasks.

Current run statuses are `pending`, `queued`, `running`, `approval`, `stopping`,
`succeeded`, `failed`, `blocked`, and `canceled`. Older stored runs can also carry
`success` or `stopped`. See [Workflow reconciliation](Workflow-Reconciliation).

<a id="run-versioning"></a>

## Run versioning

Set **Start version** on the workflow (for example `1.0.0`) to enable version
labels on each run. Semaphore increments the version on successive runs, similar
to build templates.

<a id="workflow-artifacts-set_stats"></a>

## Workflow artifacts (set_stats)

Declare typed outputs on the producing node and explicit input references on
reachable downstream nodes. Ansible publishes those declared outputs under
`semaphore_workflow_outputs` using `ansible.builtin.set_stats` with
`per_host: false`. Arbitrary `set_stats` values are not copied into later tasks.

The server persists values and attempt provenance; supported remote runners send
the same structured output events to the server. Handoffs are scoped to the
workflow run and producing attempt, not the machine that executed the task.
Missing or invalid required values block downstream execution.
See [Workflow artifacts](Workflow-Artifacts) for a complete example.

Downloadable files use the separate [file artifact API and retention
policy](Workflow-File-Artifacts).

<a id="permissions"></a>

## Permissions

| Action | Permission |
|---|---|
| View definitions, runs, and artifacts | `workflow.view` |
| Create and edit definitions | `workflow.edit` |
| Start runs | `workflow.start`, with visibility |
| Stop runs | `workflow.stop`, with visibility |
| Change access/approval policies, manage triggers, delete definitions, retry reconciliation | `workflow.administer` |

Workflow-specific view and start role lists can further narrow project permissions.
Approval decisions use the frozen role policy and the approver's current eligible
role; permission to run project tasks alone is not sufficient.

## Parameters and execution review

Declare typed run parameters and allowed node overrides in the editor. At launch,
supply values in the run dialog, then review the resolved execution plan and
choose **Confirm run**. See [Parameters and overrides](Workflow-Parameters-Overrides)
and [Execution review](Execution-Review).

## Definition history

**Version history** lists immutable saved definitions. Compare two versions to
inspect their changes, or preview and confirm **Restore**. Restoration creates a
new revision and retains the original history. Each run remains bound to its
saved definition version. These definition versions are separate from the
optional run version labels above. The run view labels the saved definition revision and keeps its frozen graph visible after later definition edits.

## Cross-project template references

A source project can publish a task-template version and grant a destination
project permission to reference or execute it. The destination must accept the
grant. A workflow node then selects that approved, pinned version; it does not
copy arbitrary resources from another project. Reference permission permits
authoring, while execution also requires an active execute grant. Revocation
prevents later execution through the grant. See
[Template sharing](Task-Templates#cross-project-template-sharing).

## Triggers

Use the workflow's **Triggers** action to manage manual, scheduled, API, and
signed-webhook triggers. Trigger owners must retain permission to start the
workflow. See [Workflow triggers](Workflow-Triggers) for authentication,
idempotency, and scheduled occurrence behavior.

<a id="api"></a>

## API

Workflow templates and runs are available under
`/api/project/{project_id}/workflows`. See the
[API documentation](API-Guide) for request and response schemas, including
`delay` node fields (`delay_seconds`) and the stop endpoint
(`POST …/runs/{run_id}/stop`).

Start runs with `POST …/workflows/{workflow_id}/runs`. The previous `/run` path remains supported with the same permission and execution-review requirements. Revision read endpoints project the existing immutable version history; see [Editor and revision contracts](Workflow-Editor-Validation#revision-api-compatibility).

A project with active workflow runs cannot be deleted. Stop those runs and wait for reconciliation to finish before deleting the project.

## Workflow survey fields

Add non-secret survey fields in the editor and bind them to selected task-node
survey fields. The run dialog collects required answers before execution review;
the run view shows the frozen answers. Definitions, bindings and answers retain
version and run boundaries. See [Workflow surveys](Workflow-Parameters-Overrides#workflow-surveys)
for types, explicit bindings, API fields and credential restrictions.
