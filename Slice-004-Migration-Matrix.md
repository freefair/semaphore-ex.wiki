<a id="slice-004--enhanced-migrations-are-verified-across-sql-dialects"></a>

> **Engineering record:** This page preserves the scope and acceptance criteria of an implementation slice. Use [Product capabilities](Product-Capabilities) and the linked current guides for supported behavior and setup.

A maintainer can upgrade and roll back an enhanced schema fixture on every selected database without corrupting Community data.

| Field | Value |
|---|---|
| Selection | F05 |
| Depends on | 001 |
| Primary paths | `db/sql/migrations/`, `db/Migration.go`, repository fixtures |
| Out of scope | Choosing the deployment database for the user |

## Implementation

- [x] Capture the current `develop` schema as upgrade fixtures for SQLite, PostgreSQL, and MySQL/MariaDB.
- [x] Add a migration harness for forward, rollback, restart, and mixed-version checks.
- [x] Require expand/backfill/switch/contract staging for active or large tables.
- [x] Define backup prerequisites and explicit handling for irreversible transformations.
- [x] Make enhanced tables harmless when the Community module is active.

## Tests and Acceptance

| Layer | Required evidence |
|---|---|
| Unit | Required: migration registry ordering and dialect selection |
| Integration | Required: real upgrade/rollback fixtures for every supported dialect |
| API | N/A: no user API behavior changes in this risk-reduction slice |
| UI | N/A: no visible behavior changes |

- [x] A fresh install and current-schema upgrade reach the same semantic schema.
- [x] Reversible migrations restore the prior fixture.
- [x] No migration assumes one SQL dialect's syntax or constraint behavior.
