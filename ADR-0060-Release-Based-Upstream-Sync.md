<a id="adr-0060-release-based-upstream-sync"></a>

## Status

Accepted

## Context

The fork merged upstream `develop`. Upstream publishes final releases from maintenance branches such as `2-20-stable`, not from `develop`, so `develop` never carries a final release tag.
As a result the product shipped unreleased upstream work, while fixes that upstream backported only to its release branch were missing.
Upstream `v2.20.24`, for example, contains survey answer validation for new tasks that upstream `develop` did not have.
The release version could not name the upstream release it was based on either: `develop` contained only `v2.19.6` as its newest final tag.

## Decision

The fork integrates final upstream release tags (`vX.Y.Z`, without `-rc` or `-beta` suffixes) instead of upstream `develop`.
`tools/releaseline -mode latest` reports the newest final upstream release and whether `develop` contains it; the preflight assesses that tag by default.
A sync merges the release tag with `git merge --no-ff --no-commit vX.Y.Z`.
Conflicts in files whose release-branch commits are backports of upstream `develop` work already in the fork keep the fork version; `git log --cherry-mark` identifies them.

The existing state remains: `develop` already contains upstream `develop` up to 2026-11-11, including unreleased upstream work. It is not rewritten or reverted.
The product becomes fully release-based once an upstream release contains that work, which is expected with the next minor release.

The daily `semaphore-ex-full-sync` automation checks for a new final upstream release.
Without one it ends without changes. With one it merges and verifies the release, publishes `develop` and the Wiki, waits for the required CI, and then tags and publishes the EX release itself.
The release tag is `tools/releaseline -mode next`: the newest merged upstream release as base line and the next EX number, which continues across upstream lines (`v2.20.24-ex.2.1.8` follows `v2.20.16-ex.2.1.7`).

## Alternatives

Rebuilding `develop` on `v2.20.24` with only the EX commits would remove the unreleased upstream work immediately, but it needs a history rewrite and force-push of `develop` and re-resolving every EX change.
Reverting the upstream `develop` merges avoids a rewrite, but Git then treats those commits as already merged and drops them silently when the next upstream release is merged.
Keeping `develop` as the source keeps the newest fixes earliest, but it ships unreleased upstream work and misses release-branch backports.

## Consequences

Upstream fixes reach the product when upstream releases them, not when they land on upstream `develop`.
Security fixes that upstream publishes only on `develop` arrive with the next upstream release.
Maintenance releases of older upstream lines (for example `v2.19.x`) are ignored because only the newest final release counts.
The automation publishes releases without a manual step; the release workflow still requires successful Dev and Full Product Build runs for the exact commit and promotes `latest` only after all builds succeed.
This partly supersedes [ADR 0053](ADR-0053-Release-Line-Follows-Upstream-Base): the base line is the newest merged final upstream release reported by `tools/releaseline`, not the result of `git describe`.
