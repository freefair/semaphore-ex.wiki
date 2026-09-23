## Status

Accepted for the task-template start flow in v2.20.0-ex.2.1.2.

## Context

The task dialog used its first Run click only to request a preview, requiring a second click to enqueue. The placement review digest also included the raw runner heartbeat timestamp. Normal runner polling invalidated an unchanged plan and repeatedly asked the user to confirm it again.

## Decision

Load and display the review automatically once task inputs are initialized. Refresh after input changes, invalidate old readiness immediately, and discard responses for older inputs or closed dialogs. Keep Run disabled until the current review is available and has no denial. Submit the same bounded payload and signed review on one explicit Run click. Refresh a displayed review shortly before expiry using the server HTTP Date and expires_at timestamps. Keep the previous review visible while refreshing, announce a changed fingerprint, and re-arm the timer when adopting a fresh conflict response. Missing or invalid timing metadata must not create a retry loop; server expiry validation remains authoritative. A genuine server-side change still replaces the displayed review and requires another explicit Run click.

Bind heartbeat state to Runner.IsOnline using the existing dispatch timeout semantics instead of the raw Touched timestamp. Retain runner identity, configuration, capacity and policy bindings. Authorization, signed token verification, replanning, denial checks and immutable execution snapshots remain in the server start path.

## Alternatives

Keeping the two-step task interaction preserves an unnecessary click. Making the review optional changes the requested visible-review contract. Ignoring all placement drift would hide meaningful availability and policy changes. Automatic retries on a stale response would confirm a plan the user had not reviewed.

## Consequences

The task form sends read-only preview requests after a 250 ms input debounce. Request generations and payload signatures fence asynchronous responses. The shared EditDialog gains an optional save-disabled prop with its previous default behavior. Workflow interaction and the existing capability-unavailable compatibility fallback remain unchanged.

## Verification

Backend regressions cover healthy heartbeat refresh and offline rejection. Vue regressions cover initial preview, one-click start, obsolete responses, error retry, denials and genuine stale reviews. Browser verification uses the actual dialog components with isolated synthetic API responses.
