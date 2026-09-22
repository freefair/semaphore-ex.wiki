<a id="workflow-approvals"></a>

An approval node pauses a workflow after all selected predecessors have completed and before it creates any downstream task.
The request is a durable snapshot of the node configuration, so later edits to the workflow definition cannot change who may decide an already pending approval.

## Node Configuration

Approval nodes do not reference a task template.
The workflow editor exposes the following configuration, and the backend validates the same fields before a definition is stored.

| Field | Meaning |
|---|---|
| Approval message | Prompt shown to eligible members. |
| Eligible roles | Built-in or custom project roles allowed to contribute. |
| Role mode | `any_of` accepts contributions from selected roles; `all_of` additionally requires coverage of every selected role. |
| Minimum distinct approvers | Positive number of different users required. For `all_of`, at least the number of selected roles. |
| Approval timeout | Optional positive number of seconds before expiry. |
| Timeout outcome | Reject (default) or approve when the deadline expires. |
| Separation of duties | Prevents the run initiator from contributing. |

The API stores role settings in `approval_role_policy` (`revision`, `mode`,
`role_ids`, `minimum_distinct_approvers`, `initiator_separation`). The service
freezes that policy for the request, while checking current role eligibility on
each contribution. Editing a role assignment can remove future eligibility;
the snapshot itself does not grant permission. Existing legacy permission-based
nodes are normalized to the current role policy when needed.

Changing the role policy requires `workflow.administer`.

## Request Lifecycle

Each approval node opens exactly one immutable request per workflow run node attempt.
The request begins in `pending` and has one terminal outcome: `approved`, `rejected`, `expired`, or `canceled`.
Each eligible user contributes at most once. An approval contribution can leave the request pending until the distinct-user count and role coverage are satisfied; a rejection resolves it immediately. Contributions and the final conditional transition are persisted atomically, so concurrent requests cannot produce conflicting terminal outcomes.

The durable request records the prompt, deadline, frozen role policy, separation-of-duties setting, run actor, timeout outcome, correlation ID, and final decision. Individual contributions retain the deciding user, role provenance, optional comment, and decision time.
Resolved requests cannot be edited.

| Outcome | Source | Run-node result | Downstream work |
|---|---|---|---|
| `approved` | User | Succeeded | May continue |
| `rejected` | User | Blocked | Never created |
| `expired` with reject outcome | Timeout worker | Blocked | Never created |
| `expired` with approve outcome | Timeout worker | Succeeded | May continue |
| `canceled` | Run stop | Canceled | Never created |

The worker reconciles every active workflow run, so a process restart catches a deadline that elapsed while the service was unavailable.

## Authorization and APIs

The approval inbox is capability-gated and returns only pending requests that the current user may decide according to the frozen role policy, current role eligibility, previous contributions, and separation-of-duties setting.
The service repeats the authorization check when an approval is resolved; the inbox is a convenience, not an authorization boundary.

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/api/project/{project_id}/workflow-approvals` | List pending approvals the authenticated user can decide. |
| `GET` | `/api/project/{project_id}/workflows/{workflow_id}/runs/{run_id}/approvals` | List immutable approval records for one run. |
| `POST` | `/api/project/{project_id}/workflows/{workflow_id}/runs/{run_id}/approvals/{node_id}` | Conditionally approve or reject a pending request. |

The resolve body is strict JSON with no unknown fields or trailing values.

```json
{
  "status": "approved",
  "comment": "Reviewed the production change.",
  "source": "user"
}
```

`status` accepts only `approved` or `rejected`, `source` must be `user`, and comments are limited to 1024 bytes.
An ineligible user, the requester when separation of duties applies, a malformed body, or a stale decision is rejected without changing the request.

## UI and Compatibility Boundary

The workflow list adds one approval-inbox action that opens a focused dialog and links to the existing run view.
The run view displays pending and resolved request snapshots and provides approve/reject controls to eligible contributors, with the current contribution count and required distinct-approver count.
The workflow editor adds configuration controls only within the existing approval-node properties panel.

The inbox and run controls are integrated into the existing workflow views.
The backend remains authoritative for every capability, permission, and conditional state transition.
