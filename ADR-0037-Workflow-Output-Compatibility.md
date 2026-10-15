## Status

Accepted

## Context

Upstream adds public task outputs, edge input mapping, and secret-safe Ansible extra-variable delivery.
Semaphore EX already provides declared, typed workflow artifacts with encrypted sensitive values, immutable definition versions, cross-project resource grants, and SQL-authoritative HA progression.
A compiling merge can silently lose input mappings or bypass those execution contracts.

## Decision

Preserve declared EX artifacts as their existing independent channel.
The public output collector excludes the reserved `semaphore_workflow_outputs` key in local capture and remote validation.
Public outputs are suitable only for non-secret values; sensitive declared artifacts retain their encrypted storage and value-free API metadata.

Persist edge input modes and mappings in definition SQL, immutable versions, run snapshots, and run presentation DTOs.
Workflow detail and mutation responses expose the immutable version identity through `current_version_id` and the compatibility alias `revision_id`. Output hints match this identity to completed runs; the per-workflow revision ordinal is not a globally unique version identity.
Canonical fingerprints include explicit mappings, with stable mapping order; absent and `by_name` defaults omit the new fields so existing version fingerprints remain valid.
An explicit empty mapping list disables transfer on that edge and therefore has a distinct fingerprint.

Resolve public inputs against the destination's frozen survey definition and selected, successful predecessor paths.
Declared EX artifact aliases retain priority, explicit mappings outrank matching names, and unresolved values use the established static/parameter values before survey defaults.
Public edge values outrank task values already populated from non-secret run parameters; operator-supplied run parameters are fallback values for those survey variables.
This follows the incoming edge-input precedence while retaining the higher-priority declared artifact and secret channels.
Use canonical edge order to resolve equal-priority contributions rather than numeric database edge identity, so restore and identity remapping do not change execution semantics.
Cross-project owner-controlled templates retain their existing input boundary: public edge mappings do not override their resources or variables.

An unresolved required public input fails the workflow node through the existing fenced SQL transition before execution.
It does not create an unfenced synthetic task row.
The failed node participates in the existing `on_failure` workflow behavior; no process was started.

Preserve shipped upstream migration `2.20.10` and its entire ledger entry unchanged.
The maintenance gate freezes ownership metadata as well as SQL checksums; its historical `upstream` classification records the shipped bytes, not equivalence to later upstream rewrites.
Migration `2.20.11-ex1.1` adds the later upstream edge input columns as an append-only compatibility delta after the current upstream schema head.
Future upstream migrations affecting these columns require a fresh semantic review to avoid duplicate schema additions.

Keep Ansible inputs as data: temporary YAML marks template-capable strings unsafe, and secret extra variables use a per-task Vault envelope. [ADR 0040](ADR-0040-Inventory-and-Ansible-Compatibility) refines the tagging rule to preserve ordinary scalar string types.
Task identity, credential redaction, container isolation and runner-generation fencing remain authoritative integration boundaries.
Persist outputs before terminal success becomes visible to workflow progression.

### Concurrent runner completion

Persist terminal status and validated public outputs in the same conditional SQL
write, guarded by runner identity and assignment generation. Validate outputs
without persistent effects before that write and record report logs only after
acceptance. A separate guard that rewrites unchanged data is unsuitable:
MySQL's default affected-row semantics report zero for that update even when the
assignment matches. Use the terminal write itself as the fence instead of
changing global connection options. A competing valid status
change for that same assignment is not proof that the runner has become stale.
Refresh and retry a bounded number of such conflicts, recomputing cancellation
and confirmation semantics from the authoritative state. A stopping task cannot
be turned into success by an older completion report, and non-success outcomes
do not publish success outputs.

Revoked or replaced assignments remain rejected. If valid conditional conflicts
exhaust the immediate retries, return HTTP 503 so the runner retains
its terminal report. A successful response must not make the runner discard a
completion solely because a valid SQL status change raced with it. Progress
batches retain their existing at-least-once log delivery: retrying a failed batch
can repeat log records for earlier jobs already processed in that batch.
Deterministic interleaving tests cover
persisted status and outputs as well as the runner response.

### Container completion boundary

Use a fixed Docker exec stage to transfer only the private output files before container cleanup.
Validate the bounded archive on the runner, so task images need no Python interpreter for output transfer. Docker task images that publish outputs must provide `tar`; this requirement is part of the executor contract.
The workspace remains a private tmpfs. Docker’s file-copy API does not support this mount type; the transfer uses the existing container tools without changing the storage boundary.
Kubernetes workflow Jobs add a restricted helper container using the configured immutable helper image.
It mounts the workspace read-only and has a separate control volume that the task container cannot mount.
The runner observes termination of the exact main task container through the Kubernetes API before collecting from the helper.
Every output exec remains bound to the expected Pod UID, Job ownership and labels.
The runner then acknowledges completion through the helper-only control path and waits for the original Job result.
The task Pod retains disabled service-account token automount and the existing restricted policy.

Bound private raw Terraform transfer separately at 4 MiB, sixteen times the public document limit. Sensitive values can then be discarded without losing unrelated public values solely because the unfiltered input exceeds 256 KiB.
The collector still enforces the 256 KiB public limit after filtering. The larger private bound remains finite and below the helper memory envelope; overflow emits only a generic capture diagnostic and preserves the original Terraform execution result.
Task-side capture uses the container’s existing shell tools without adding a Python dependency.
Capture is generated only for workflow tasks; ordinary Terraform tasks retain direct execution without the extra state read.
While a wrapper must remain alive for post-execution capture, it forwards Kubernetes termination (SIGTERM) to its active child and waits for termination. Cancellation exits before capture and cannot advance a plan into apply. The Kubernetes outer wrapper preserves the same forwarding boundary and uses direct exec for the final apply stage.

A completion marker in the task's writable workspace is insufficient: arbitrary task code can forge it before exiting.
The helper boundary preserves the full output-size contract without treating untrusted log lines or termination messages as a transport.
Runner identities need namespaced `create` on `pods/exec`; a SelfSubjectAccessReview verifies this before task resources are created. Workload identities receive no added permissions.
The helper uses a small fixed resource envelope, capped by each corresponding policy value. It adds bounded Pod overhead rather than duplicating the full task resource request.

Ansible extra-variable files are copied into the existing private task bundle and their generated host paths are remapped.
Template-capable open values retain unsafe YAML tags; secret values retain their per-task Vault encryption.
The Vault password uses a protected bundle credential file because container execution cannot reuse the host prompt session.
It does not enter task arguments or logs.

## Alternatives

Rewriting migration `2.20.10` would change a published schema identity and leave already-applied databases missing its new columns.
Replacing EX declared artifacts would lose their type, encryption, provenance and permission contracts.
Using upstream's direct failed-task insert would bypass EX admission and HA fencing.
Ignoring the new module factories would leave visible output controls without behavior.

## Verification contract

Retain regression evidence for mapping SQL round-trips, old and new fingerprints, frozen run views, input precedence and coercion, sensitive-channel isolation, current-run and generation scope, fenced failures, and all supported database migrations.
Verify the editor and output presentation at desktop and mobile widths and execute the complete retained product gates before publication.
