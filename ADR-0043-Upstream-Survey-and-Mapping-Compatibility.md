## Status

Accepted for the upstream compatibility integration.

## Context

Upstream introduces workflow survey declarations, run answers and node bindings,
OIDC group-to-role mapping endpoints, and bounded runner response waits.
Semaphore EX already provides typed workflow parameters, immutable workflow
versions, permission snapshots, and provider-owned LDAP/OIDC role assignments.
A mechanical replacement would lose those established contracts.

Upstream also adds three workflow columns to migration `2.20.13` after that
identity and its original SQL have already been published by EX.
Changing the existing migration would make the same schema identity describe
different database states.

## Decisions

Preserve every shipped migration and checksum. Apply the later workflow survey
columns through `2.20.13-ex1.1`, after the original upstream anchor and before
`2.20.14`. Rollback removes dependent changes in the reverse order.
The independent migration ownership ledger records this additive compatibility
step; existing database history is not rewritten.

Workflow survey declarations and node bindings belong to the immutable workflow
version snapshot. Run answers belong to that run, alongside the existing typed
parameter snapshot, rather than replacing it. Direct create/update and import
callers preserve survey declarations by creating system-authored immutable
versions when necessary; clearing declarations also creates a version. Preserve preflight review,
permission checks, secret-reference handling and owner-controlled cross-project
resources when adapting the upstream start dialog and service interfaces.

Keep the EX directory service as the authority for provider-owned role grants.
LDAP group mapping is available only through managed EX providers using immutable
directory identities. The upstream legacy group-search options are recognized but
non-empty values reject legacy LDAP login and linking with HTTP 503 and
`LDAP_GROUP_MAPPING_UNSUPPORTED`; they are not translated into mutable-name grants.
Managed authentication and local recovery remain independent of those options.
The upstream name-only `SyncGroupRoles` compatibility method returns an error,
rather than claiming reconciliation or changing grants.
Adapt upstream mapping entry points to the immutable EX role identities and
existing ownership rules instead of introducing a second grant engine.
Manual changes must not silently seize or revoke directory-owned grants.
The Teams role editor and removal action remain read-only for OIDC-managed members.
The compatibility mapping view adapts onto namespaced existing OIDC mappings.
Canonical `2.20.14` retains string role identities and validates virtual built-in
roles in the service instead of attaching a foreign key to a nonexistent row.

Adopt the upstream five-second default for requesting new runner jobs.
[ADR 0058](ADR-0058-Runner-Authentication-and-Heartbeat) supersedes the original
progress cadence and describes how job polls maintain the heartbeat. Apply the
configured three-second default separately to TCP connection, TLS handshake,
response-header wait and response-body reading. Uploads retain their existing
unbounded transfer duration. Preserve EX custom-CA failure handling, redirect
rejection, authentication, redaction, assignment generations and HA fences.

Maintain operator documentation in the product Wiki. Incoming commercial-edition
labels and documentation-site wrappers do not belong in the single product.
The new upstream JWT-proxy guide does not establish that the corresponding
upstream authentication surface exists in EX and is not imported as a new product
feature by this sync.

## Alternatives

Rewriting `2.20.13` would invalidate the shipped ownership ledger and skip the new
columns on a database that had already applied that identity.
Replacing EX workflow or directory services with upstream compatibility stubs
would lose implemented behavior despite satisfying some interfaces.
Creating parallel grant engines would split permission authority and ownership.

## Verification contract

Require observable tests for new selected seam behavior, migration forward and
rollback tests on all supported databases, workflow snapshot and permission
regressions, and directory ownership/revocation checks. Exercise changed controls
at desktop and mobile widths. Complete the retained product gates, dedicated
Terra and Claude reviews, and exact-published-commit Dev and Full Product Build CI
before marking the integration complete.

## Compatibility details

Canonical definition fingerprints and structural comparisons include survey
fields and task bindings. Empty fields retain their previous serialized shape,
so versions saved before survey support keep their original fingerprints.
Repository list/get projections read survey data from the matching immutable
revision without creating versions or projecting service-owned version IDs.
The established definition service retains responsibility for version identity
and baseline initialization. Public workflow definition responses normalize absent
survey declarations to an empty array, including immutable revision views. This
wire projection does not rewrite persisted snapshots or their fingerprints. API
integration fixtures declare every survey answer they send; unknown answers
remain invalid in production.

The database exporter remaps custom role identities before restoring a mapping.
Mapping impact counts come from the authoritative OIDC configuration, including
mappings with no current user assignments. Administrator mapping mutations emit
canonical audit events; a protected administrator or ownership conflict returns
HTTP 409 without removing the mapping or grant.

Mapping administration enumerates persisted compatibility mappings through the
existing SQL-connection seam, independently of the active provider list. An
explicit response Boolean describes provider configuration validity, allowing
orphaned mappings to remain visible and removable. This changes neither grant
ownership nor login authorization. Team permission labels use the union of
manual and mapped role definitions while retaining read-only mapped controls.
