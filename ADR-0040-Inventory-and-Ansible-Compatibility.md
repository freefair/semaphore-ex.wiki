Status: Accepted

## Context

Upstream introduces shallow repository browsing, task-scoped static inventory files,
inventory repository validation, and selective Ansible unsafe tagging. The fork also
materializes inventories into isolated container bundles and retains execution
snapshots, task-specific SSH routing, redacting Git logs and cancellable checkout locks.

## Decision

Enable shallow clones for repository browsing only. Preserve complete history in
task checkouts and existing branch/commit rules. Retain the fork's redacting logger,
cancellable browse locks, task SSH identity selection and Git command ownership.

Accept upstream per-task static inventory paths and clear repository associations
when saving non-file inventories. Existing snapshots and restored records may still
carry an inactive repository association. Static inventory semantics take precedence
when writing a container bundle and rewriting its command paths, so both use
`inventory/hosts`. File inventories retain their repository path and locking behavior.

Write strings double-quoted. Add `!unsafe` only for strings containing Jinja2 opening
delimiters or a leading `#jinja2:` header, recursively through lists and maps. This
keeps expressions literal while preserving scalar string values such as `00123`
and `true` under Ansible's loader. Secret values retain the per-task Vault envelope;
container transport and runner redaction remain unchanged.

Keep the full-product README and independent Markdown Wiki. The incoming docs gitlink
remains absent. Adapt English documentation to implemented fork behavior; upstream
edition gates and divergent role/audit contracts are not documentation for this fork.

## Alternatives

Tagging every scalar can coerce strings into other YAML types in modern Ansible.
Dropping all unsafe tags would allow expressions to be evaluated. Selective tagging
preserves both data types and the existing injection boundary.

Clearing associations only during saves cannot repair already captured task data.
Consistent type-first handling preserves legacy snapshots without a data migration.
Sharing one static inventory file allows task cleanup to disrupt another task.

## Verification contract

Exercise shallow and complete clones, static inventory isolation and cleanup,
cross-project repository validation, legacy static container path rewriting, and
the real Ansible loader's scalar types and literal expressions. Require full retained
product gates, browser verification of inventory type switching, independent review,
and exact-head CI before declaring the sync complete.
