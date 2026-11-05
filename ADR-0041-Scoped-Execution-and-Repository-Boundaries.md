Status: Accepted

## Context

Template-level read and run grants do not grant access to every project resource.
Historical inventories and task snapshots can retain a repository reference after
the inventory changes type. Older runners can ignore the shared-checkout field
while still accepting legacy task branch and commit overrides.

## Decision

Load the repository collection only when the actor has the project resource-view
permission required by that endpoint. Template-scoped users keep access to the
existing filtered template list, detail and task execution. Inventory, environment
and view collections retain their existing project-member read behavior, including
inventory overrides enabled by the template. Backend authorization remains
authoritative; this correction does not introduce new resource-read restrictions.

Only file inventories use a separate inventory repository. Normalize execution
copies and historical snapshots before credential lookup or runner transport;
preserve stored records and file-inventory project checks. Apply the same rule to
manual execution review and automatic execution policy evaluation.

Clear template and task branch overrides and the requested commit in the outbound
job copy when the repository uses a shared checkout. This also keeps older runners
on the configured repository branch without a guessed version cutoff. Ordinary
repositories retain their existing overrides.

Local filesystem repositories have no managed Git checkout to share. The editor
clears the option when selecting or entering a local path, including existing
records. Repository reads and writes, legacy snapshot decoding and runner input
clear the flag for local paths. This preserves old backups and imports without a
data migration or a new validation failure. A `file://` Git clone remains eligible
for shared checkout.

An explicit stop during preparation follows executor termination confirmation.
An error returned after that request does not produce the generic launch-failure
message. Retain the underlying error at debug level for diagnosis. An unexpected
cancellation without a stop request remains a failure.

## Frontend dependency compatibility

The Vue CLI, ESLint 8 and NYC toolchain decision below is superseded by [ADR 0057](ADR-0057-Upstream-Frontend-Toolchain). The execution and authorization decisions still apply.

Apply patched transitive packages through explicit npm overrides. Remove the
unpatched `sprintf-js` chain by upgrading ESLint to the compatible 8.x toolchain
and its Babel parser; keep the existing Vue CLI build. The reachable-source test
uses the standalone Babel parser. NYC's YAML loader uses the compatible fixed
`js-yaml` 4.x API. Do not force that major version underneath ESLint 7, whose
YAML configuration loader still calls the removed `safeLoad` function.

Verify inherited ESLint YAML configuration and NYC YAML configuration in addition
to lint, production build, unit tests and the resolved advisory versions.

## Alternatives

Granting repository access to every template reader would expose unrelated
repositories. A separate template-list route is unnecessary: the existing broad
mutation guard permits GET/HEAD, and the handler filters by template permission.
Clearing stale inventory associations only on save would leave old
tasks and snapshots able to resolve unused credentials. Rewriting historical data
is unnecessary when execution copies enforce the correct type boundary.

Blocking runners below an invented version threshold would deny compatible jobs.
Normalizing their input preserves the branch contract independently of whether
the runner recognizes the new field.

## Verification contract

Exercise scoped and broad-role list, detail and configured-run flows in the browser,
including optional inventory overrides and the actual endpoint read permissions.
Verify non-file inventories never resolve
or forward an inactive repository credential, including historical snapshots, with
file inventories as a positive control. Decode serialized jobs with an old-runner
shape that omits the shared-checkout field. Cover local path formats and ordinary
Git URLs, and preserve pending versus confirmed stop outcomes.

The shallow go-git regression checks unchanged and advancing branches against a
real local Git remote and requires reuse of the existing checkout. Preserve that
behavior without a speculative implementation change.
