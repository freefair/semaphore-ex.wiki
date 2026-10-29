<a id="execution-preflight"></a>

Execution preflight gives an authorized Enhanced user a short-lived view of the task or workflow plan that the server will recompute immediately before enqueue. The preview explains the definition, effective input names and sources, resource and credential references, command shape, executor image, and provisional runner placement without returning input or credential values.

## Contract

The shared contract lives in `pro_interfaces`. `ExecutionPreflightPlan` is an explicit response allowlist; persistence models are never serialized through the endpoint. `WorkflowExecutionPreflightPlanner` lets the selected workflow implementation reuse the task planner through the shared interface.

The planner is read-only. It may inspect bounded database metadata, but it does not:

- create a task, workflow run, event, usage record, survey-secret record, lock, assignment, or runner reservation;
- decrypt an access key, environment secret, vault value, or global credential;
- contact a runner webhook, secret provider, Git server, image registry, or container control plane; or
- call the secret-populating task-runner path.

Each [Infisical PAM](Infisical-PAM) storage that routes hosts appears as one `secret_storage` reference whose binding target lists its routes as `ssh: <host> → <account>, …`, or the host count when the list exceeds the display string bound; cross-project workflow nodes omit the routes. Routing the task runner would reject becomes an `infisical_pam_invalid` denial with its validation reason; a template with a container executor image gets an `infisical_pam_skipped` warning. The planner reads the storage configuration and the credential record, but never decrypts the client secret.

Placement candidates use stable reason codes such as `offline`, `capacity_exhausted`, `tag_mismatch`, and `executor_image_unsupported`. Existing human-readable placement explanations remain compatible.

## Preview and start

| Operation | Endpoint |
|---|---|
| Task preview | `POST /api/project/{project_id}/tasks/preflight` |
| Task start | `POST /api/project/{project_id}/tasks` |
| Workflow preview | `POST /api/project/{project_id}/workflows/{workflow_id}/preflight` |
| Workflow start | `POST /api/project/{project_id}/workflows/{workflow_id}/run` |

Preview accepts the same bounded input body and requires the same project, template or workflow, and start permissions as the corresponding start route. Task preview also requires template read permission because its plan contains definition and reference metadata; a run-only caller receives the same not-found response as any other hidden template. Preview additionally requires read access to the `execution_preflight` capability. The unwired upstream compatibility implementation reports that capability as unavailable; it is not a supported product build.

The task dialog requests its preview automatically after initial input loading and after input changes. It discards responses for older input states and disables Run until the current review is ready. A user Run action submits exactly that payload with the displayed review. A genuine stale-plan response still requires another explicit Run action. Workflow dialogs retain their existing two-step interaction.

The UI sends the reviewed `fingerprint` and opaque `review_token` in these headers:

```text
X-Semaphore-Preflight-Fingerprint
X-Semaphore-Preflight-Token
```

Existing API clients may omit both headers. Their start remains compatible, while the server still runs the planner before entering the existing enqueue path. Supplying only one header is invalid.

## Freshness and authority

The review token is not execution authority. Every start request passes the normal authorization middleware again and rebuilds the plan from current data. The stateless token is bound to the actor, project, intent, target definition, fingerprint, issue time, and expiry time. Its maximum lifetime is five minutes.

Private component digests cover definition, input, reference, placement, permission, capability, and policy decisions. Runner liveness is represented by the effective online state at planning time, using the same timeout semantics as dispatch. Heartbeat timestamps are not review dependencies; refreshing an online runner heartbeat leaves the binding unchanged, while an offline transition, capacity change, or placement/policy change remains detectable. Value-derived digests are HMAC-blinded before entering the readable token envelope. A changed dependency returns HTTP `409` with `stale_execution_preflight`, a bounded list of stable change codes, and a fresh value-free plan. The UI displays that plan and requires confirmation again.

After a reviewed task or workflow passes this check, the server persists the exact private, versioned execution snapshot that produced the accepted plan. Direct tasks hydrate from the task snapshot; workflow nodes carry their own snapshots so delayed nodes do not re-read mutable template, inventory, repository, or environment configuration. Snapshot fields are private database data and never enter API, audit, or token responses. Credential material is not copied into the snapshot: the pinned credential identities are resolved through the existing protected credential service at dispatch, preserving immediate rotation and revocation behavior.

A current denial returns HTTP `409` with `execution_preflight_denied`. Typical denial findings include a hidden reference, unavailable capability, policy denial, exceeded plan bound, or no eligible runner. Hidden references use a generic message and disclose no object name, owner, provider path, or underlying storage error.

## Bounds

The contract rejects or fails closed when a plan exceeds its fixed limits: 128 inputs, 256 references, 128 commands, 128 placements, 100 candidates per placement, 128 findings, 16 stale change codes, 2 KiB per display string, a 2 KiB review token, and a 1 KiB token payload. Preview performs no external metadata calls.

## Audit

Preview and reviewed start are distinct audit actions. Audit records contain only target identity, intent, canonical fingerprint, bounded reason/change codes, candidate count, and selected runner identity. Review tokens, request bodies, command arguments, URLs, paths, webhooks, and credential or input values are excluded.

Task-review refresh timing uses the server HTTP Date and review expiry, so browser clock skew cannot create a rapid retry loop. Background refresh keeps the prior review visible and disables Run until the new response is ready. See [ADR 0025](ADR-0025-Automatic-Task-Execution-Review).
