## Status

Accepted

## Context

Upstream introduces a reserved webhook Git branch parameter and permission-aware project entry screens.
Semaphore EX must retain its task admission policies and full-product controller contracts while adopting these changes.

## Decision

Keep `git_branch` extraction in the upstream integration path before the existing EX task admission call.
Honor the template branch prompt and preserve normal branch validation, deployment windows, guardrails, shared-checkout policy, and audit provenance.
Workflow integrations retain their survey semantics and bound execution principal.
Register the new public constant in the reviewed contract inventory without regenerating unrelated entries.

Preserve both the EX HMAC configuration regressions and the new upstream branch tests.
Adapt the project restore permission test to the existing controller constructor, which has no subscription argument.
Use the server-projected `can_create_project` permission in navigation and both project entry forms, with HTTP 403 at the existing backend authorization boundary.
Retain the upstream mobile login width constraint and replace server-image `passlib` with the upstream-selected `libpass` package.

Adapt the upstream documentation patch directly into [Integrations](Integrations); keep the Wiki as the sole maintained English guide.

## Alternatives and consequences

Bypassing EX task admission would make webhook branches inconsistent with the established execution policies.
Reintroducing a subscription constructor argument would restore a removed product concept solely to satisfy an upstream test.
Both alternatives are rejected.
No migration, role authority, publication history, or runtime environment changes are needed.
