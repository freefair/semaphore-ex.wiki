## Status

Accepted

## Context

Upstream adds configurable session inactivity and renames the maximum-lifetime
environment variable. Semaphore EX already bounds absolute durations and supports
missing authentication sections. Dropping those protections or silently ignoring
the shipped environment key could change an installation's authentication policy.

## Decision

Adopt `auth.session_inactivity_hours` and the canonical environment names
`SEMAPHORE_SESSION_INACTIVITY_HOURS` and `SEMAPHORE_SESSION_MAX_LIFE_HOURS`.
Zero inactivity retains the 168-hour default; zero maximum lifetime disables only
the absolute limit. Both fields accept whole hours from zero through 2562047.
Startup rejects invalid or overflowing values, and direct duration access remains
nil-safe and bounded.

Retain `SEMAPHORE_AUTH_MAX_SESSION_LIFE_HOURS` as a compatibility fallback.
The canonical maximum-lifetime variable takes precedence whenever it is set,
including zero. An empty or malformed canonical value fails startup instead of
falling back. This allows explicit policy changes without silently dropping an
existing installation's limit after an upgrade.

Keep the exported `db.SessionInactivityTimeout` as a deprecated alias for the
built-in default. Authentication reads the configured timeout instead of the alias.
The API and session service enforce the same expiry policy, reject expired
sessions and attempt to persist expiration. A persistence error does not authorize
the request. Existing LDAP profile-match coverage
remains because EX retains that policy; see [ADR 0054](ADR-0054-Upstream-LDAP-Link-Compatibility).

The product Wiki remains the documentation source. Adapt upstream session guidance
to ordinary Markdown; keep the retired docs gitlink and commercial configuration
absent. No database migration or new UI setting is needed.

## Alternatives

Adopting upstream configuration wholesale would lose fork duration safeguards and
the shipped environment name. Keeping only the former settings would omit the
new upstream inactivity policy. A narrow integration preserves both contracts.

## Verification contract

Cover defaults, nil sections, boundaries and overflow, legacy/canonical environment
precedence, malformed values, and configured inactivity through actual session
authentication. Retain LDAP profile matching, the exported-contract inventory,
full product gates, dedicated security and independent reviews, and exact-commit CI.
