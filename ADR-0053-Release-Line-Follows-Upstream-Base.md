<a id="adr-0053-release-line-follows-upstream-base"></a>

## Status

Accepted; the way the base line is determined is superseded by [ADR 0060](ADR-0060-Release-Based-Upstream-Sync).

## Context

The version scheme in `maintenance/RELEASING.md` defines `X.Y.Z` as the next upstream Semaphore UI release the merged `develop` precedes or matches.
Fork releases kept the `2.20.0` line after upstream had moved on: upstream publishes no final 2.20.x tag, and its pre-releases are `v2.20.16-betaN`.
Release `v2.20.0-ex.2.1.6` is based on upstream `v2.20.16-beta9` plus later commits, so its `2.20.0` label no longer named the base.
Tags matching `v*` cannot be updated or deleted under the repository ruleset.

## Decision

Release the same product content as `v2.20.16-ex.2.1.7`. The EX release number continues across upstream lines and does not restart when `X.Y.Z` changes.
Keep `v2.20.0-ex.2.1.6` and the earlier releases unchanged; they remain installable and verifiable.
Before each release, determine `X.Y.Z` from the newest upstream tag contained in `develop` (`git describe --tags --exclude '*-ex*'`) rather than continuing the previous fork line.

## Alternatives

Moving or recreating the `v2.20.0-ex.2.1.6` tag is blocked by the ruleset and would change a published, signed release.
Continuing with `v2.20.0-ex.2.1.7` keeps the count continuous but repeats the incorrect base label.
Restarting the count at `v2.20.16-ex.1` follows the earlier wording of the scheme but breaks the single EX sequence the product uses.

## Consequences

Packages `2.20.16~ex.2.1.7` sort above `2.20.0~ex.2.1.6` for dpkg and rpm, so ordinary upgrades work.
They sort below a future upstream `2.20.16` final package, as intended by the scheme.
Installation examples move to the new release tag.
