## Status

Accepted

## Context

Upstream adds immutable graph revisions, new revision read endpoints, a new canvas, and canonical migration `2.20.8`. Semaphore EX already stores append-only workflow versions covering the complete definition, immutable run snapshots, optimistic edit revisions, scoped permissions, and execution-review controls. Two competing histories would leave a run's provenance ambiguous and could lose approval, artifact, or cross-project policy data.

## Decision

Expose upstream revision endpoints as a projection of EX's existing `WorkflowVersion` history. A public `revision_id` is the immutable EX version ID, and the revision number is the version number. Keep every saved version, including versions without runs. `has_runs` reports actual EX run references. History reads continue through the authorized definition service; direct repository snapshots are not a substitute for API authorization.

Keep `WorkflowTemplate.revision` as the optimistic concurrency token. Saving adopts the server response and starts a new local undo history so temporary IDs cannot reappear after persistence. Restore still appends a new version. Run responses expose revision metadata and graph data derived from the immutable EX run snapshot; execution, reconciliation, and permissions retain their existing snapshot authority.

Retain upstream's canonical migration `2.20.8` and its nullable graph-revision columns as compatibility schema. Those physical foreign keys reference the upstream revision table and are distinct from EX version IDs. They are not populated with EX IDs. The migration backfills node and edge scaffolding only; existing EX run foreign keys stay null so compatibility rows cannot become an additional run-retention dependency. The rollback removes foreign keys before their supporting indexes and qualifies `DROP INDEX` with its table for MySQL and MariaDB. No existing migration identity or EX migration checksum changes.

Adopt `POST /workflows/{workflow_id}/runs` as the canonical start route and retain `/run` as a compatibility alias. Both routes use the same workflow permission and execution-review middleware.

Integrate the upstream canvas controls, node cards, quick-add, keyboard navigation, and undo/redo while preserving EX expression edges, stable IDs, display names, validation, version history, parameters, artifacts, approval policies, and exact shared-template references. Approval actions retain per-request eligibility. Project deletion locks the project and rejects active workflow runs; operators stop runs through reconciliation before deleting the project.

## Alternatives

- A second graph history would match upstream storage directly but duplicate EX provenance and require synchronizing two immutable authorities on every mutation and run start.
- Replacing EX versions with upstream graph rows would discard the broader definition and policy contract.
- Keeping the previous editor would avoid UI integration but omit upstream interaction improvements.

## Consequences

Revision endpoints and existing version endpoints identify the same immutable definitions. Physical upstream revision IDs remain an internal compatibility detail. Revision lists use the existing bounded version pagination. The dedicated EX version-history dialog remains the compare/restore interface.

Future merges must preserve the projection, physical/public ID distinction, CAS behavior, and explicit permissions on both start routes. Fresh-database verification covers forward and reverse migration order on SQLite, MySQL, MariaDB, and PostgreSQL; this decision does not introduce legacy database adoption.
