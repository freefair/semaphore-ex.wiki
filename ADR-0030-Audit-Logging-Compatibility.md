## Status

Accepted

## Context

Upstream introduces columnar audit events, request metadata, authentication and identity event recording, canonical migration `2.20.9`, and replaceable audit-export interfaces. Its public exporter is a no-op even when a TLS Syslog destination is configured. Semaphore EX already has a distinct signed-webhook audit stream and SQL-authoritative HA coordination.

The sync must preserve both event contracts, EX authorization and MFA policy, immutable migration ownership, and the single-product model.

## Decision

Keep upstream's audit event schema and canonical migration identity. Implement the configured TLS exporter in the selected Enhanced module, using durable SQL event reads and per-destination cursors rather than an in-memory observer. Initialize new destinations at the current sequence before the startup event; resume existing destinations from their stored cursor. Coordinate exporters through the HA lease seam and retain conditional cursor advancement. A stale exporter can only advance the cursor across an already written ordered prefix; a successor reloads the cursor after losing the compare-and-swap. This preserves progress without adding a separate SQL lease-owner schema, while duplicate delivery remains permitted. Lease loss cancels active network/database work, and validity expires conservatively before the Redis lease can be trusted no longer.

Preserve verified TLS, RFC 5425 octet-counted framing, bounded ASCII Syslog headers, bounded network operations, explicit startup validation and synchronized worker startup/shutdown. Use the canonical nested audit envelope for the message body; no independent flat schema is introduced. A completed socket write advances delivery progress, but does not establish receiver-side durable acknowledgement. Duplicate delivery after retries or failover remains possible; consumers deduplicate stable event IDs.

Integrate upstream recording around existing EX permission, MFA and transactional mutation boundaries. The selected LDAP service reports whether provisioning or an explicit link actually created state; the HTTP layer does not infer that outcome from a racy pre-read. Login success follows challenge recovery or completed mandatory enrollment, and authenticated cookies retain the actual method/provider across the MFA step. Audit success follows confirmed mutations. Global and project role-definition events use the stored role identity and authoritative permission catalogs; rejected or conflicting mutations produce no success event. Retain ordinary enablement flags, without subscription or edition gates. The existing signed webhook retains its schema, outbox, permissions and configuration independently.

Keep the Wiki as the documentation source. The upstream docs submodule and reference generator remain absent from the product checkout.

## Alternatives

- Reusing the upstream null exporter would silently ignore configured delivery.
- Sending directly from HTTP handlers or an in-memory observer would lose pending delivery on restart and couple user operations to receiver availability.
- Replacing the signed webhook with the new stream would change its published schema, security contract and event coverage.

## Consequences

Operators configure recording separately from TLS export and from the signed webhook. Two event streams coexist; neither implies that every domain action is recorded in the other. SQL persists delivery position, while HA coordination controls ownership. The new tables follow the upstream registry and leave all shipped EX identities unchanged.

Verification includes event persistence, cursor restart behavior, certificate rejection, lease loss, scope-preserving authentication regressions, the SQL migration matrix and the retained full-product gates.
