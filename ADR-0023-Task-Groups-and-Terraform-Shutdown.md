## Status

Accepted for v2.20.0-ex.2.1.1.

## Context

Terraform state locking protects concurrent writers, but abruptly killing Terraform can leave a backend lock behind. Semaphore EX also needs to coordinate templates that share a state or another limited resource, including templates in different projects and tasks dispatched by different server nodes.

## Decision

Projects own managed task groups. Templates select existing group IDs; individual task requests cannot replace those bindings. A group defines a positive maximum number of concurrent executions and an optional set of allowed runners. Explicit project grants make a group available to other projects. There is no global group flag.

Group read, create, update, delete and share permissions are separate. A shared group can be used by the receiving project, but mutations require the corresponding permission in its owner project. Revision checks prevent overwriting concurrent group edits.

All selected groups apply. Runner restrictions intersect with each other and with template or inventory placement tags. A definition with no compatible runner is rejected. An allowed runner that is temporarily inactive, offline or busy causes the task to wait; it does not permit a fallback to a forbidden runner. Explicit runner selections do not require the runner to be marked as the ordinary default.

SQL admission checks every group and transitions a task from waiting to starting in one transaction under a dispatcher guard. Starting, running, confirmation and stopping tasks retain capacity. A waiting task holds no partial group reservation. This prevents circular waits between group reservations and applies across server nodes and shared projects. Capacity is counted from durable task snapshots rather than process-local counters.

Terraform commands retain normal backend locking. Stop sends a graceful interrupt and waits for command exit and cleanup; elapsed time alone never authorizes SIGKILL. A stopping task retains its group slots until the executor confirms completion. Runner reports are fenced by assignment generation; a success report that races a stop is finalized as stopped. A runner timeout or missing runner is not evidence that the process exited.

## Consequences

- Templates can belong to several groups without acquiring one group while waiting for another.
- Group edits are validated against referencing templates. Removing a group or an owner project is blocked while external references or active execution snapshots require it.
- Operators must investigate an unreachable runner before assuming its execution has ended. Unknown execution state intentionally retains capacity.
- External Terraform invocations do not participate in Semaphore EX task groups. Backend locking remains necessary.
- Import and restore reject templates with managed group bindings when no explicit group remapping is available. They do not silently remove the restrictions.
- PUT replaces the complete group configuration, including project grants. Clients send the last observed revision on update and delete.

## Alternatives

Free-text group names cannot reliably express ownership, permissions or project grants. Per-process semaphores cannot enforce limits across HA nodes. Sequential acquisition of group slots introduces partial reservations and circular waits. Disabling Terraform locking removes the final protection against writers outside Semaphore EX.

## Verification

Regression coverage includes concurrent SQL admission, runner intersections, owner-project permissions, revision conflicts and stop/finalization races. Disposable Docker scenarios exercise two server nodes and two real runners, limits greater than one, multiple groups, shared projects, inventory tags and temporarily inactive runners. Real Terraform scenarios use an isolated HTTP state backend with a delayed unlock and verify that the following apply succeeds only after the previous execution releases its lock.
