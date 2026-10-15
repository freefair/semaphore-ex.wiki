## Status

Accepted

## Context

Upstream adds an optional repository policy that shares one checkout across templates
on the repository's configured branch. Semaphore EX also supports restricted template
roles, signed execution previews, immutable execution snapshots, and isolated container
bundles. These paths must agree about the new policy.

Upstream adds its repository column to migration `2.20.11` after that identity has
already shipped in Semaphore EX.

## Decision

Keep the shipped upstream `2.20.11` SQL and its ownership entry unchanged.
Append the `monorepo` column through independent migration `2.20.11-ex1.3`, after
its upstream anchor and the existing EX steps. The default is false. Rollback removes
only this new column; existing repositories remain present.

Preserve upstream's repository-branch behavior. A shared checkout ignores task
branch and commit overrides, including legacy template settings retained from before
the repository became shared. New template writes reject branch settings that conflict
with that repository policy. Ordinary repositories retain per-template checkout paths
and permitted branch overrides.

Bind the repository policy into signed execution previews and persist it in execution
snapshots. A changed policy invalidates an earlier preview, and the preview must not
advertise a branch override that execution will ignore.

Expose only the derived `repository_monorepo` boolean with authorized template detail,
collection and view responses. A task dialog consumes that boolean without requesting
repository details. Existing template and resource permissions remain unchanged;
reading a template does not grant resource-reading access.

Protect the shared checkout while a local task prepares and executes. Container
preparation retains the same protection until its private task bundle has been copied
or closed. Once copied, Docker and Kubernetes continue in their existing isolated
workspaces. A local task retains the lease while waiting for manual confirmation;
other tasks sharing that checkout must wait or be canceled. Per-node temporary directories remain required in HA mode; this policy does
not turn process-local filesystem coordination into a distributed shared-filesystem lock.

Restore backups in the same order that permits legacy configurations: create repository
records without sharing, restore all templates including their saved branch settings,
and then restore repository sharing policies before schedules, integrations or workflows.
Do not discard stored branch settings or reject a previously valid backup merely because
those settings are inactive while sharing is enabled. The database-to-database exporter
uses its existing post-restore phase to apply the same saved repository policy after
its dependent templates and identifier mappings exist.

## Alternatives

Changing the shipped upstream migration would invalidate the published migration ledger
and leave already-applied databases without the column. Adding another upstream version
would invent an identity not owned by upstream.

Requesting the repository collection from the task dialog would exclude users who may
run a template but may not read project resources. Granting them resource access would
change authorization for unrelated data.

Releasing the checkout lock immediately after Git preparation would allow another template
to update source files during execution or bundle creation. Holding it across isolated
container execution would unnecessarily serialize independent container workspaces.

Clearing branch settings during backup restore would lose saved configuration. Refusing
to enable sharing on existing templates would change the upstream configuration workflow.

## Verification contract

Cover repository persistence, create and update validation, branch and commit behavior,
preview invalidation, bounded safe template metadata, cancellation and cleanup of checkout
leases, container bundle copying, and backup round trips. Run schema upgrade/rollback
checks on SQLite, PostgreSQL, MySQL and MariaDB. Require desktop/mobile browser checks,
full local product gates and exact-commit CI before declaring the sync complete.

Historical migration fixtures insert only columns present at their target version.
The frontend storage fixture explicitly permits replacement by isolated tests,
including under Node versions that expose native Web Storage globals.
