## Status

Accepted for the access-key response contract.

## Context

A JSON Boolean has two values. Omitting a concrete `false` response field makes
clients infer a default and prevents them from distinguishing an explicit value
from an absent property. Access-key consumers encounter this for `empty`.
Go's `omitempty` encoding option caused both the model and safe read DTO to
suppress false values.

## Decision

Serialize concrete Boolean response fields explicitly. Preserve omission for
optional Boolean representations only when absence has a separate documented
meaning. Request-only flags and private values keep their existing contracts.

Access-key responses require `empty` and `synchronized`, including `false`,
across list, detail, create and generated-key responses. The response DTO
continues to exclude private keys, passwords, passphrases and encrypted values.
Derive `empty` while material or source references are still available: stored
reads populate it and generation/rotation capture it before redaction. The safe
response DTO preserves that value rather than inferring it from redacted fields.
Both maintained OpenAPI entry documents describe the required Boolean fields.
This is a response contract correction and requires no database schema migration.

## Alternatives

Defaulting missing properties in one client avoids that client's warning but
leaves an ambiguous public contract. A global encoder rewrite would affect
unrelated protocols and custom serialization. Fix the typed response boundary
and test the observable JSON values instead.

## Compatibility

Clients accepting Boolean fields can consume both values directly. Versions
through v2.20.0-ex.2.1.4 omit false values for these fields. Optional pointer
booleans still distinguish absent, false and true where the contract needs it.
Other shared template/workflow models require separate compatibility review
because their JSON is also used in stored immutable snapshots and fingerprints.

## Verification

Assert field presence and exact Boolean values for false and true. Exercise
actual key HTTP responses and retain secret-redaction regressions. Validate
specification bundling and model/API tests before publication.
