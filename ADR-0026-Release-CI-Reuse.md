## Status

Accepted.

## Context

Develop CI, the mandatory Beta diagnostic, and the final tag workflow repeated
full-product verification for the same commit. Package builds and server/runner
image builds then ran serially. This duplicated expensive Go, frontend, container
and HA work without changing the source under verification.

## Decision

Use normal develop CI as release evidence. A read-only verifier binds successful
Dev and Full Product Build push runs to the exact release commit, repository,
workflow identity and develop branch. It selects the newest matching run, verifies
the current attempt and each required job, and fails closed on absent evidence or
API errors. The release commit must be reachable from origin/develop. There is no
skip or force input; the standalone manual verifier has no configurable target.

After this gate, build signed packages and versioned server and runner images in
parallel. Promote stable aliases from the returned image digests only after all
three build jobs succeed. Preserve Dockerfiles, platform coverage, package signing,
SBOM, provenance and the cache policy in [ADR 0014](ADR-0014-Image-Build-Cache).

Treat Beta dry runs as optional packaging/signing diagnostics. Ordinary releases
reuse successful exact-commit CI instead of repeating the full local suite or a
mandatory Beta build. Changes during development still receive focused checks;
normal develop CI retains the full verification and HA contract.

## Consequences

Release preparation no longer repeats an entire CI chain. Three independent
artifact builds use more concurrent runners but remove their serial dependency.
A missing or failed CI run must be repaired before publishing; the gate does not
silently run a substitute or accept an earlier successful attempt.

Archives and container images still build their own binaries using their existing
build contracts. Sharing prebuilt binaries across GoReleaser and Docker is deferred
because it changes artifact inputs and is unnecessary to remove the repeated gates.
A pipeline at an already-pushed immutable tag continues with its original workflow.

Registry tag updates are separate operations, so updating server and runner aliases
is not atomic across images. Both source digests are validated and all artifacts
must succeed before either alias is updated; a failed promotion can be retried
without rebuilding or changing the versioned images.
