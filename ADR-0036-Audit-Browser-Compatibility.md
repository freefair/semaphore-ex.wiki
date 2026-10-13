## Status

Accepted

## Context

Upstream introduces an administrator audit browser, cursor paging, filter indexes and a replaceable filter/export controller.
Its public controller rejects filter and export calls through a commercial placeholder.
Semaphore EX ships one product containing implemented functionality through the Enhanced module, while retaining backend authorization and independent migration ownership.

## Decision

Keep the upstream audit screen, event cards, filter controls and unfiltered SQL paging.
Mount the new routes at `/api/audit-log/events` and `/api/audit-log/events/export` because `/api/audit/events` already serves the independently authorized legacy EX stream.
Retain the legacy route, response shape, audit recording and delegated access without changes.
The new view reads canonical `audit_event` rows, not the separate `event` table or webhook outbox.
Resolve the router, user and navigation integration conflicts by adding the audit endpoints and explicit permission flag alongside existing EX factories and delegated administration controls.
The built-in administrator requirement is retained for the new global audit read surface; no existing delegated permission is widened by inference.
Remove the new screen's upgrade notice and edition checks, and advertise the implemented filter capability in the selected feature response.

Implement the missing controller in the selected Enhanced module with a store-only factory mirrored by the root null contract.
Keep filter persistence behind an Enhanced SQL repository using the existing SQL store connection.
Unsupported stores fail closed rather than falling back to an unfiltered result.
Preserve same-origin browser checks, parameter validation, SQL-bound values, cancellation and safe download behavior.
Bound SQL reads to five seconds and exports to 10,000 events; reject oversized exports before attachment headers rather than silently truncating.
CSV includes canonical JSON alongside escaped presentation cells, and JSONL retains the full envelope.
Validate envelope conversion before writing download headers, and record completion only after successful writes.

Keep canonical upstream migration `2.20.11`, append its exact file hashes to the ownership ledger, and retain every EX migration identity and checksum.
Maintain the upstream locale dictionary and focused UI components.
Adapt the upstream MDX guide into directly readable Wiki Markdown; keep the retired docs submodule absent.

## Alternatives

Leaving the null controller selected would expose controls that cannot function.
Putting the implementation into shared root handlers would enlarge future merge conflicts.
Reintroducing a subscription service would violate the single-product contract.
Replacing the published legacy route would break its array response contract and delegated access.
Automatically mapping a project or delegated role to this global event stream would expand access beyond the incoming administrator requirement.

## Verification contract

Verify administrator and denied API requests, explicit permission flags, all filters, cursor boundaries, both export formats, error paths and SQL-backed behavior.
Check the reversible migration on SQLite, MySQL, MariaDB and PostgreSQL.
Exercise navigation, filtering, paging, event details and downloads in desktop/mobile browsers, including absence of commercial surfaces.
Retain full-product gates and independent correctness/security reviews before publication.
