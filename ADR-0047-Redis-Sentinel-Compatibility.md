## Status

Accepted

## Context

Upstream introduces Redis Sentinel configuration and a shared `HARedis` factory contract.
Semaphore EX already coordinates schedules, workflow progression and task ownership through fenced SQL records, while Redis supplies live membership, event fan-out and audit-export leases.
Adopting an upstream Redis-backed task queue would replace those durability contracts.

## Decision

Support `ha.engine: redis` and `ha.engine: redis_sentinel` through one server-owned go-redis client pool per node.
The empty engine selects `redis`, retaining existing installations and the standalone hostname default port `6379`.
HA still requires an explicit stable node ID and a configured Redis endpoint; it never silently enables a localhost backend.
Sentinel requires a monitored master name and explicit Sentinel `host:port` addresses.
The server must reach the selected backend before starting its workers and closes the pool only after its consumers stop.

Registry heartbeats, orphan readiness, cluster diagnostics, cross-node events and audit-export leases borrow the same client.
SQL schedule deduplication, workflow reconciliation and durable task state retain their existing authorities and fencing.
The task-state factory remains an explicit local implementation with synchronized execution-local handles.
Existing SQL and task-pool parameters remain alongside the new Redis argument where the EX factories need them.

Pass Sentinel and data-node credentials separately and without URL encoding.
TLS applies to both Sentinel discovery and data-node connections, requires TLS 1.2 or newer and verifies certificates by default.
Retain the explicit `tls_skip_verify` flag for compatibility.
Context-aware one-second dial/read/write bounds preserve audit lease behavior during a stalled peer.
Audit export keeps atomic compare-and-renew/release leases; Sentinel does not turn Redis replication into a strong consistency guarantee.

Diagnostics identify the configured backend using validated endpoint text, rather than the failover client's initial address.
Invalid configuration fails closed with value-free errors.
Master names use letters, digits, dots, underscores or hyphens; endpoint strings exclude embedded credentials, paths, queries and control characters.

Keep retired `docs`, `pro_impl` and documentation-generation files absent.
The incoming manual Sentinel stand assumes a commercial subscription and fixed credentials, so it is not adopted as product tooling.
Verification instead uses disposable synthetic fixtures and the maintained EX suites.
The upstream devcontainer base-image update is retained without additional tooling changes.

## Alternatives

Independent Redis clients would preserve old factory signatures but could disagree about failover state and pool ownership.
Replacing SQL authorities with upstream Redis state would weaken established durability and fencing contracts.
Treating Sentinel fields as configuration-only would compile while leaving the selected module unable to discover a promoted primary.

## Verification contract

Require factory-level behavior tests for shared ownership, membership, events, SQL occurrence claims and audit lease exclusion.
Check invalid configuration, special-character credentials, TLS settings and verified TLS handshakes.
Exercise authenticated primary failure with real Redis/Sentinel, two product nodes and PostgreSQL, retaining task completion and cross-node visibility evidence.
Verify cluster diagnostics on desktop and mobile and administrator-only access.
Complete all retained local gates and the required workflows on the exact published commit.
