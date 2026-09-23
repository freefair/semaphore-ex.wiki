## Status

Accepted

## Context

Upstream introduces HMAC-SHA512 integration authentication, migration `2.20.6`, automatic cleanup of test environment variables, and small schedule/log UI corrections.
Semaphore EX retains independent upstream and EX migration histories, fail-closed authentication, and the canonical Wiki established by [ADR 0022](ADR-0022-Canonical-Wiki).

## Decision

Merge upstream through `f04b63f72248ff1bd8dd0160b8e20b0836b64a54` into the long-lived product branch.
Preserve the upstream `2.20.6` identity and SQL checksums in the upstream registry and ownership ledger; keep every EX identity and anchor unchanged.
The migration removes the obsolete `event_backup_5784568` table, which can retain foreign keys preventing user deletion.
Its upstream rollback is intentionally empty and cannot restore that obsolete backup table or its rows.
Verification uses disposable databases; this synchronization does not migrate an existing deployment.

Expose HMAC-SHA512 with the upstream raw hexadecimal signature format and require configured credential metadata plus a nonempty resolved login/password secret before accepting a delivery.
Keep existing authentication modes unchanged in this synchronization.
Preserve the EX session-lifetime overflow regressions while accepting upstream `t.Setenv` cleanup.
Retain the removed documentation gitlink and adapt the incoming HMAC guide directly into the Wiki.

## Alternatives and consequences

Renumbering upstream SQL into the EX sequence would break canonical ownership and interleaving, so the new migration remains upstream-owned.
Accepting an empty SHA-512 key would make the signature computable without a secret, so invalid configuration fails closed.
Broad authentication refactoring would change established modes beyond this synchronization; existing-mode findings require separate prioritization.
Restoring the upstream documentation submodule would recreate a second documentation source, so the Wiki remains authoritative.

## Verification contract

Run the complete product gates, migration registry and dialect regressions, valid and invalid SHA-512 delivery tests, and desktop/mobile checks of the affected UI.
Require a dedicated Terra review and successful workflows on the exact published product commit.
