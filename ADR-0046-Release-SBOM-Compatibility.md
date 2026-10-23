## Status

Accepted

## Context

Upstream adds CycloneDX reports to GoReleaser and removes its human-readable third-party license report and generator.
Semaphore EX retains a documented release check that uses that report and already supplies an SPDX inventory of Go and production npm dependencies through `build:edition`.
The fork's package workflows install their own pinned tools rather than the developer dependency task.
CycloneDX GoMod application analysis misidentifies the repository-local `community-pro` replacement as the main module, even when it successfully scans the workspace.

## Decision

Generate CycloneDX reports from the completed release executables with the upstream-pinned `cyclonedx-gomod` 1.12.0 binary mode.
Build the `./cli` package so Go embeds the application module identity rather than the synthetic `command-line-arguments` identity of a single-file build.
Pass GOOS and GOARCH to the generator so package URLs describe the target rather than the build host.
Binary analysis reads the linked module graph, embedded build settings and executable hashes directly and records the release version.

Retain `THIRD-PARTY-LICENSES.md` and its complete generator unchanged.
The new Go-only CycloneDX report supplements the existing Go/npm SPDX inventory and human-readable license workflow; it is not a standalone license inventory.
Do not enable binary-mode license downloads: local workspace modules have development identities and the fork keeps upstream Go import paths, so an upstream module download is not authoritative fork source.

Install the same pinned generator in both package workflows and the developer dependency task.
The report retains Go import names, inferred upstream VCS URLs and local `(devel)` versions where embedded in the binary.
A local replacement is represented by its effective path, such as `./pro`, and version; the requested `community-pro` alias is not retained and its path-based package URL is not a canonical registry identifier.
Those fields describe Go module identity, not immutable fork provenance.
Use the Semaphore EX release tag, executable hashes and existing EX provenance artifacts to identify the source revision.

## Alternatives

Application mode supplies detected license evidence but misidentifies the local compatibility-module replacement.
Forcing an absolute GOWORK additionally contaminates its standard-library lookup and fails when hashing the repository's directory symlink.
Correcting the generator itself or normalizing its output would add maintained tooling for a problem already avoided by its supported binary mode.
Dropping the existing human-readable license report would remove a current release contract without an equivalent license workflow.

## Verification

Run all retained sync gates and a disposable GoReleaser snapshot across all configured release targets, including a run with vendored workspace dependencies.
Compare every effective linked module and version with `go version -m`, require the Enhanced module and local compatibility replacement, and verify target metadata and executable SHA-256 hashes.
Confirm that every report is covered by GoReleaser's checksum manifest.
Signing and publication remain outside local snapshots; required develop CI must pass on the exact pushed commit.
