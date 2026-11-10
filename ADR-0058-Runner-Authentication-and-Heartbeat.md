## Context

Runner polls authenticate by token, update placement capabilities and deliver cache-clear requests. Caching these lookups can reduce SQL traffic. A process-local invalidation reaches only one server, and Redis cannot commit a cache invalidation atomically with a SQL credential reset.

## Decision

On a single server, cache successful token lookups for up to 30 seconds. Store mutations invalidate affected credentials. A direct database edit outside the server can remain invisible until expiry. HA nodes query SQL on each poll so a completed credential reset takes effect across nodes on the next request.

Coalesce unchanged heartbeat writes within one third of the offline timeout, capped at 45 seconds. Persist restarts, material health and policy changes, and cache-clear acknowledgements immediately. Use a 30-second progress interval for a connected, idle local executor and one second for active jobs. Retain the one-second Docker and Kubernetes progress cadence because those requests also carry reconciliation and remediation results while the executor is idle.

## Verification

Runner store tests exercise token reset, invalidation races, copy isolation and HA reads after an external revocation. Poll tests cover capability loss during a fresh heartbeat and a cache-clear request whose timestamp equals the last heartbeat. See [Runners](Runners#poll-interval-check_interval_seconds).
