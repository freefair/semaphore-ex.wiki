## Status

Accepted

## Context

Upstream extends SQL audit recording to resource mutations, task lifecycle and runner operations, and exposes workflow identity to application commands. Semaphore EX routes several of these operations through different active implementations: execution preflight, policy and deployment-window admission, immutable workflow snapshots, scoped secret storage, and conditional HA lifecycle transitions.

Recording only in the ordinary upstream handlers would miss active EX operations. Replacing EX mutation paths would discard authorization, admission and concurrency contracts.

## Decision

Integrate audit recording at the active EX mutation boundaries while preserving upstream event names and allowlisted metadata. A refused or stale mutation emits no successful mutation event. Task create events derive the trigger from the server-side caller rather than request-supplied source IDs. Keep completion and approval recording behind authoritative persisted transitions; retain graceful-stop evidence and assignment-generation fencing.

Keep recording best effort, independently configured, and separate from the existing signed audit webhook. Completion reasons are optional process-local observations; they may be absent after HA hydration. A queued task stopped before execution need not have a completion event. For already-started local tasks, the owning executor records completion; another node requesting the stop does not eagerly duplicate that event. Record successful partial resource operations with their bounded reason instead of claiming complete failure or exposing secrets. Preserve custom permission masks and selected secret-storage behavior. Historical edition metadata must not exclude implemented EX features from the catalog.

Delete a secret storage and its dependent credential rows in one SQL transaction. Reference refusal, missing storage or a credential-delete error rolls back the complete operation. Preserve project scoping and explicitly check references whose historical inline foreign-key declarations are ignored by MySQL. Source-backed credentials are removed with their storage only when storage-level sync is enabled; otherwise their references prevent deletion. A lost task-status CAS does not count as an action performed by the current requester.

Resolve workflow template identity from the task's project-scoped run. A failed optional metadata lookup leaves its workflow template identity absent and cannot fail or stop an executing task. Pass task and workflow variables through the shared execution preparation used by local, remote and container executors. Keep consuming-project identity for tasks executing approved cross-project templates.

Keep the Wiki as the only maintained English documentation. No migration renumbering, database history conversion, docs submodule, entitlement gate or new external service is introduced.

## Alternatives

Recording only in upstream entry points would omit real EX starts and resource changes. Duplicating task creation to add logging would bypass admission or transaction semantics. Emitting events before persistence would describe unsuccessful operations as completed.

## Verification contract

Exercise resource partial-success behavior, denied and stale mutations, custom permissions, task start attribution, approval and stop idempotency, completion actor and reason, runner reports and registration. Preserve concurrency and graceful-stop regressions. Exercise workflow variables through actual preparation and generated container environment scripts. Complete the retained full gates, dedicated Terra security review and independent Claude review before ordinary publication.

## Related decisions

- [Audit logging and TLS export](ADR-0030-Audit-Logging-Compatibility)
- [Workflow revision compatibility](ADR-0029-Workflow-Revision-Compatibility)
- [Task groups and Terraform shutdown](ADR-0023-Task-Groups-and-Terraform-Shutdown)
