Status: accepted for the development schema. This decision does not provide a transition procedure for existing released databases.

## Context

EX migrations previously occupied the same numeric registry, SQL directory and database history as upstream. Upstream changes therefore required remapping identities, and an upstream database could carry the same version string for a different schema operation. An ownership inventory alone does not separate runtime histories.

## Decision

Keep upstream migrations in `db.GetMigrations`, `db/sql/migrations`, and the `migrations` table under their canonical upstream IDs. Keep EX migrations in `db.GetEXMigrations`, `db/sql/migrations_ex`, and the `ex_migrations` table. SQL loading and applied-history checks choose the namespace explicitly; neither history can satisfy the other.

An EX identity has the form `X.Y.Z-exA.B.C`. The `X.Y.Z` prefix is a required, registered upstream anchor. Numeric suffix components order EX steps at that anchor. The merged execution plan runs `2.20.2`, then `2.20.2-ex2.2.1`, then `2.20.3`. It rejects missing anchors and duplicates before execution. Release versions do not select migration ordering.

Apply and rollback use this same plan in opposite directions. A target at an upstream ID stops before that anchor’s EX steps. Rollback assets are validated before any undo step executes. Errors are returned rather than terminating the process inside a transaction or automatically undoing unrelated committed migrations. PostgreSQL and MySQL/MariaDB hold a database-scoped lock across the whole plan. HA compatibility includes both registry heads.

The format-2 maintenance ledger records qualified file paths, canonical upstream identities and EX ownership, so future upstream additions never consume EX sequence numbers.

## Scope

Development and verification use fresh databases. Legacy mixed-history adoption, metadata conversion and deployed database changes are excluded. Operators will decide their existing-database transition separately. The implementation does not reset existing databases.

## Consequences

The EX workflow-delay delta follows upstream `2.20.2` and changes the foreign key to the immutable workflow-run snapshot. PostgreSQL global credential enablement is corrected to a Boolean column in a separate EX step, preserving false/true semantics and the default. MySQL/MariaDB rollback retains indexes required by foreign keys.

Tests cover independent histories, exact dependency order, numeric suffix sorting, missing anchors, rollback preflight, fresh install, repeat execution, rollback/reapply and cross-connection locks across the supported database matrix.

## Alternatives

A shared numeric tail continues to couple the histories. Running every upstream migration before every EX migration loses the required ordering around individual upstream changes. Both are rejected.

See [Upstream Maintenance](Upstream-Maintenance) for integration and verification rules.

## HA schema identity storage

The cluster registry persists the complete `upstream/<head>;ex/<head>` identity.
Both heads participate in exact compatibility checks; the value must not be
truncated or shortened to fit a database column. Two-digit upstream versions
already make this identity exceed the original 32-character storage limit.

EX migration `2.20.11-ex1.2` widens `cluster__node.schema_version` to text on
PostgreSQL and MySQL/MariaDB. SQLite already preserves strings beyond a declared
`varchar` length. The historical table-creation migration remains immutable.
There is no index on this field and the value is generated from the migration
registries, so an arbitrary replacement length adds no useful contract.

Rollback retains the wider physical storage. Narrowing to 32 characters would
reject or truncate valid recorded identities, while older code can read text
without changing its exact comparison. A full rollback past the table-creation
migration still removes the table in dependency order. Reapplication is
idempotent. The database matrix verifies complete identity round trips rather
than relying on SQLite's permissive length handling alone.
