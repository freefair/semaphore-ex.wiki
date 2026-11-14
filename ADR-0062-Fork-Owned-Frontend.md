<a id="adr-0062-fork-owned-frontend"></a>

## Status

Accepted

## Context

[ADR 0061](ADR-0061-Usable-UX-Over-Minimal-UI-Change) puts usable UX ahead of minimal UI change, and the task-based assessment of 2026-11-13 found defects across the whole interface, including upstream views such as the template, schedule, user and login dialogs.
Fixing them rewrites shared frontend files in depth.

The fork already modifies 179 of the 216 upstream files under `web/src` at `v2.20.24`.
Of the upstream frontend commits between `v2.19.22` and `v2.20.24` whose changes are still identifiable, 74 % overlap code the fork changed.
Replaying the 37 upstream merges from 2026-09-12 to 2026-11-13 gives 105 frontend conflicts out of 423 in total; the backend accounts for the remaining 318.

Textual merging of heavily reworked views forces a resolution for every upstream hunk and can silently combine two incompatible layouts.
A separate frontend would remove only the frontend share of conflicts while requiring a rebuild of the entire interface.

## Decision

The frontend under `web/` is fork-owned.
Upstream releases are still merged with `git merge --no-ff --no-commit vX.Y.Z`; history and merge bases stay intact.
An incoming upstream frontend change is a requirement, not text to splice: the sync implements its behavior in the fork's UI in the same run.

The preflight lists the incoming upstream frontend changes in `root/upstream-web-commits.txt`:

- `>`: an upstream commit to port.
- `=`: an equivalent patch exists in fork history. This is a hint only; the behavior must be confirmed in the current UI, otherwise the line is handled like `>`.
- `M`: an upstream merge whose own conflict resolution changed `web/`; its combined diff is ported like a commit.

Every line receives one decision before the merge is committed:

- **ported**: the change applies to an area the fork has not reworked and is taken as is.
- **adapted**: the fork reworked the area; the upstream behavior is implemented in the fork's UI following the UX rule set.
- **present**: for `=` lines, the behavior is confirmed in the current UI.
- **rejected**: the change does not apply to the fork's UI, with the reason stated.

The merge commit message records one line per entry (`<sha> ported|adapted|present|rejected <reason>`).
Security-relevant frontend changes are not rejected without a dedicated security review.
Adapted areas are verified task-based in the browser before the merge is committed.

Backend code keeps the existing rule: prefer the Enhanced module and keep shared backend-file edits to the wiring a feature needs.

## Alternatives

Keeping textual merges for `web/` keeps the procedure unchanged, but conflicts grow with every reworked view and resolutions risk mixing upstream and fork layouts.
Building a separate frontend removes frontend conflicts entirely, but the backend share of conflicts remains and the whole interface has to be rebuilt before it can replace the current one.

## Consequences

Upstream frontend features reach the product in the same sync as their backend, through a deliberate port instead of a textual merge.
Each sync carries a reviewable port record for the frontend.
Fork UI rework under ADR 0061 no longer raises the cost of later merges through textual conflicts.
The fork, not upstream, is responsible for keeping its frontend consistent with the upstream API; the sync's gates and browser verification cover that.
