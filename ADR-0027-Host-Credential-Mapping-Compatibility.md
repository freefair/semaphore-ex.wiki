## Status

Accepted for the upstream host-config integration.

## Context

Upstream adds project mappings from SSH hosts or Git URL prefixes to Key Store credentials.
Semaphore EX already resolves task-scoped Repository, Inventory, project-default, always-included, and explicit SSH bindings.
Replacing either implementation wholesale would remove supported authentication behavior or allow an unrelated mapping to replace an explicitly selected task identity.

## Decision

Keep both public models and their existing ownership boundaries.
Project host mappings add destinations and Git URL rewrites to the execution context.
An incompatible mapping for an explicitly routed task hostname fails preparation; neither credential silently replaces the other.
Keep task-controlled SSH options and the configured host-key policy intact.

Resolve current mapping credentials at dispatch, including remote-runner dispatch, and register passwords, private keys, and passphrases with the task redactor before execution.
Public login names remain unchanged so redaction cannot corrupt structured inventory frames or host names.

Container bundles include mapping keys while keeping them separate from task-routing identities.
Mapping keys do not consume the five-identity task-routing threshold or change inventory/repository fallback, including when a mapping shares the inventory key.
Mapping destinations accept the same hostname syntax as the API.
A Git URL prefix alone is not an explicit SSH route and does not create a credential conflict.
Local mapping blocks explicitly permit their dedicated single-key agent before task fallback options are applied; container mappings select their bundled public-key identity.
Keep private values out of normal API responses, events, task summaries, and the value-free mapping descriptors.
Local, Docker, and Kubernetes execution must receive the same reviewed mapping behavior while retaining task-secret transport, executor-image selection, and SSH binding contracts.
Container preparation removes only generated runner-local SSH arguments; operator-authored SSH options remain intact.

Register canonical upstream migration `2.20.7` in the upstream registry and ownership ledger.
Its rollback removes the upstream host-config table; the independent EX namespace and anchored order remain unchanged.

Retain the published Wiki as the only maintained English documentation source.
Adapt upstream Git/proxy guidance to readable Markdown without restoring the retired documentation submodule or website generators.

## Alternatives

Dismantling task-scoped SSH bindings would break project defaults, always-included keys, per-run selection, and reviewed execution contracts.
Discarding upstream host mappings would prevent the fork from supplying incoming dependency-authentication behavior.
Silently preferring one conflicting credential would make an explicit selection unreliable and hide a configuration error until execution.

## Verification contract

Cover default no-mapping behavior, explicit routing conflicts, mapping credential freshness, remote payloads, and container execution.
Run the canonical migration forward/rollback matrix, exported-contract checks, complete product gates, and desktop/mobile Host config and Hosts browser checks.
Require final security review and successful CI for the exact published product commit.

The incoming Host config form shares the existing dialog reset lifecycle.
Its type watcher must accept a cleared item when a dialog closes; preserve credential-type filtering when switching between Host and URL mappings.
