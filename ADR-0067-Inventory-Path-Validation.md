## Status

Accepted

## Context

Upstream releases 2.20.25 and 2.20.26 validate inventory file paths and activate the existing `dirs.repos` constraint for local repositories. EX also prepares Docker and Kubernetes tasks through a shared preparation path, so checking only the upstream local entrypoint would leave container preparation inconsistent.

## Decision

Preserve upstream inventory validation at save and execution, checking both POSIX and Windows path interpretations. Apply local repository validation before preparation side effects in both local and container entrypoints and retain it in shared preparation. Validate both the template repository and a selected inventory repository.

Port repository-first inventory editing, path errors and local-repository guidance to the fork's Vue 3/Vuetify 4 UI. Keep existing test selectors, editor behavior and product permissions. Preserve EX notification escaping when equivalent release-branch alert backports conflict. Keep the fork toolchain rather than downgrading to upstream 1.26.10; use Go 1.26.12 to satisfy the release vulnerability gate. Subscription-only user changes do not apply to the single-product model; the user-form spacing adjustment is adapted separately.

## Alternatives

Applying the upstream local-only call unchanged would leave container callers unchecked. Replacing the fork form with upstream markup would reintroduce incompatible Vue 2 components. Both are rejected in favor of a small shared integration and a focused UI port.

## Consequences

Existing absolute inventory paths need an explicit local repository and a relative file path. No migration identities change. Empty `dirs.repos` retains upstream's unrestricted default. Lexical validation does not establish a symlink sandbox; existing trust in repository contents remains unchanged.
