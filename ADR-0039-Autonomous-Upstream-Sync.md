Status: Accepted

## Context

The scheduled upstream sync is explicitly requested as a complete sync followed by
push. A blanket publication-approval rule and plan-specific QA authorization caused
already authorized work to stop at routine steps. Resumed runs then treated those
unanswered questions as missing authority.

## Decision

The repository rules, canonical sync skill, and existing automation prompt carry the
same standing explicit autonomous authorization. It covers assessment, recovery refs,
upstream merges, scope-preserving fixes, required reviews and gates, task-owned local
QA infrastructure and synthetic data, related Wiki updates, commits, ordinary pushes
to product `develop` and Wiki `master`, and in-scope CI repair. It survives compaction,
resume, and later scheduled runs until revoked. Claude CLI consultation is included.

Validate task ownership and loopback endpoints before fixture mutations. Generate
ephemeral QA authentication material at runtime, keep its values out of source and
evidence, and clean up the task's infrastructure afterward. Investigate technical
failures rather than treating them as missing consent. For guard false positives,
retain the denial and identify the exact trigger without reading protected secrets;
prefer correcting command or fixture structure.

Concurrent remote advancement triggers inspection, compatible integration and repeated
affected verification under the existing publication authority. Routine publication
covers branch pushes, not release tags or deployments. Secondary working directories
are read-only references unless explicitly included in the task.

Assessment-only requests remain read-only. History rewrites, force-pushes, unrelated
user data, shared or remote environment changes, and scope expansion still require
their own authority. Explicit tool-level approval requirements remain effective.

## Alternatives

Repeated step approvals do not add authority after the complete workflow has been
requested and make unattended execution unreliable. Globally disabling safeguards
would exceed the project scope. Scoped persistent authorization addresses the actual
workflow contradiction while retaining environment and data boundaries.

## Verification contract

Read back the saved automation and preserve schedule, model, project and status.
Validate the skill metadata and compare entry points against resumed QA, ordinary
publication, assessment-only work, concurrent remote advancement, and unrelated
destructive-action scenarios. Product publication still requires the complete sync
gates, browser checks where applicable, remote SHA equality and exact-head CI.
