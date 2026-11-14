<a id="adr-0061-usable-ux-over-minimal-ui-change"></a>

## Status

Accepted

## Context

Enhanced features were integrated into the UI with the smallest change each slice needed, reusing existing routes, views and components.
Each integration was small on its own, but together they placed features where there was space rather than where users look for them:

- LDAP configuration, the TOTP rollout, OIDC group mappings and workflow artifact retention are editable forms inside the read-only System Information dialog.
- Group-to-role mappings exist in three places, and the Group mappings page lists only OIDC providers.
- Global administration is reachable only through the menu behind the user name.
- Cards share one error slot at their top, so errors from actions further down are out of view, and several saves give no confirmation.

A task-based usability assessment with seven first-time administrators on 2026-11-13 showed the effect: three of seven tasks failed (directory group permissions, mandatory two-factor login, failure e-mail), two succeeded only partly, and the LDAP setup succeeded only because the participant opened System Information by chance.

## Decision

Usable UX takes precedence over minimal UI change.
The UI gets what a task needs to be found, understood and completed.
A feature lives where its users look for it and gets its own route, view or settings section when no existing surface fits, instead of being attached to an unrelated one.
Read-only information views hold no settings.
Feedback and errors appear next to the action that caused them.
UI work is evaluated against the UX rule set derived from the Laws of UX and verified task-based in the browser.

Code compatibility with upstream stays a separate concern: Enhanced code still prefers existing interfaces and extension seams, and edits to shared files are limited to the wiring a feature needs.
New Enhanced views and components are Enhanced-owned files and do not count as shared-file edits.

## Alternatives

Keeping the smallest-integration rule keeps upstream merges easiest, but it keeps the placement that made the assessed tasks fail.
Fixing individual findings inside the existing surfaces addresses symptoms only; the placement problem remains.

## Consequences

Enhanced features may be moved out of System Information and other unrelated surfaces into places of their own; such moves are product changes, not upstream syncs.
The frontend is fork-owned and upstream frontend changes are ported rather than merged textually; see [ADR 0062](ADR-0062-Fork-Owned-Frontend).
UI slices are accepted only after task-based browser verification, in addition to unit tests.
