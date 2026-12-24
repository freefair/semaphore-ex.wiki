<a id="reproducible-full-product-builds"></a>

Semaphore ships one full-featured product build from this repository.
There is no Community artifact, commercial subscription provider, license activation, or product-tier selection in the supported build and release paths.

## Contents

- [Module Selection](#module-selection)
- [Local Build](#local-build)
- [Artifact Contract](#artifact-contract)
- [Runtime Configuration](#runtime-configuration)
- [Verification](#verification)
- [Release Workflow](#release-workflow)
- [HA Release Gate](#ha-release-gate)

## Module Selection

The application keeps the replaceable Go module path `github.com/semaphoreui/semaphore/pro` to preserve the existing upstream integration boundary.
The committed root `go.work` always resolves that path to `test/edition-contract/enhanced`, which is the clean-room full-feature implementation contained in this repository.
The disabled module under `pro/` remains only as unwired compatibility scaffolding for contract tests; no supported build selects it.

Core and full-feature implementation metadata use the same source revision.
The authenticated `GET /api/info` response retains `edition: enhanced`, `core_revision`, `enhanced_revision`, and `implementation_version` as compatibility metadata.
These fields do not select features or authorize operations.

## Local Build

Use Go 1.26.12 and Node.js 24.19.0 to reproduce the CI build. The root and contract-test Go workspaces require Go 1.26.10 or later. Check the active tools before installing dependencies and building the product.

```bash
go version
node --version
task deps
task build
```

Build traceable release artifacts with:

```bash
task build:edition \
  CORE_REVISION="$(git rev-parse HEAD)" \
  ENHANCED_REVISION="$(git rev-parse HEAD)" \
  SOURCE_DATE_EPOCH="$(git show -s --format=%ct HEAD)" \
  OUTPUT_DIR=dist/product
```

`build:edition` keeps its historical task name for automation compatibility, but it has no edition input and always builds the full product.
The output directory must be absent or empty so stale files cannot enter a manifest.

## Artifact Contract

Each output directory contains:

| Path | Purpose |
|---|---|
| `semaphore-server` | Server executable |
| `semaphore-runner` | Runner executable |
| `web/` | Production frontend bundle without source maps or source-map references |
| `debug-source-maps/` | Source maps for error-reporting tooling; never publish them with the application |
| `manifest.json` | Compatibility metadata, source revision, source epoch, and SHA-256 digest of every product artifact |
| `sbom.spdx.json` | SPDX 2.3 inventory of Go and production npm dependencies |
| `provenance.json` | In-toto statement with SLSA provenance v1 predicate and artifact subjects |

Release containers expose the same source identity through OCI labels.
`io.semaphore.edition` remains the constant value `enhanced` for compatibility; it is not a configurable build argument.

### CycloneDX release reports

GoReleaser also produces `semaphore-ex_<version>_<os>_<arch>.cdx.json` for each release executable.
These CycloneDX 1.6 reports describe the linked Go modules and embedded build settings, record the release version, and include executable hashes.
They are covered by the release checksum manifest.
The existing SPDX report includes production npm dependencies; the per-executable CycloneDX reports do not replace it or the human-readable `THIRD-PARTY-LICENSES.md` license workflow.
Module identities normally retain upstream Go import paths, and local workspace modules may report `(devel)`.
Local path replacements appear under their effective path, such as `./pro`, rather than the requested `community-pro` module name; their generated package URLs are not canonical registry identifiers.
Use the Semaphore EX release tag and executable hashes to identify the actual source; inferred upstream VCS URLs are not fork provenance.
Both package workflows install the pinned CycloneDX generator, as does `task deps`.
See [ADR 0046](ADR-0046-Release-SBOM-Compatibility) for the local-module compatibility decision.

## Runtime Configuration

Feature inclusion and feature enablement are separate concerns.
Every implemented feature is present without an entitlement check, while ordinary configuration and capability lifecycle controls may disable optional, noisy, or external-infrastructure-dependent behavior.
Authorization, role permissions, safety policies, and operational lifecycle states remain enforced independently of product inclusion.

The frontend does not receive a build-type or edition environment variable.
It uses authenticated backend capability and configuration responses to decide whether an optional surface is relevant.

## Verification

The `Full Product Build` workflow:

1. tests the root and clean-room full-feature modules;
2. builds the artifact directory twice and compares it byte-for-byte;
3. loads the production bundle in Chromium and retains a screenshot;
4. builds and starts the server and runner containers;
5. authenticates and verifies the compatibility metadata plus feature response from `/api/info`; and
6. uploads the product artifacts, browser evidence, SBOM, and provenance.

Beta and release workflows use the same committed workspace and container definitions.
They do not fetch a separate proprietary module and do not accept an edition selector.

## Release Workflow

Release tags verify successful `Dev` and `Full Product Build` push runs for the
exact source commit on `develop`. The gate checks repository and workflow identity,
commit, branch, event, the newest matching run, its current attempt, and every
required job. Missing, pending or failed evidence blocks the release.

The tag workflow reuses those results instead of repeating tests, reproducibility,
browser smoke and HA checks. Signed packages, the server image and the runner image
then build in parallel with the final version. Both images retain amd64 and arm64,
SBOM, provenance and their independent inline caches.

Versioned images are published first. A final job waits for packages and both
images, then promotes their exact digests to `latest` without rebuilding. GitHub
Releases remain drafts until artifact verification and publication. Beta tags do
not change `latest`; manual Beta runs build signed diagnostic snapshots without
publishing images or releases. A Beta dry run is optional, not a prerequisite for
an ordinary release.

Follow the repository [release runbook](https://github.com/freefair/semaphore-ex/blob/develop/maintenance/RELEASING.md).
The rationale and trade-offs are recorded in [ADR 0026](ADR-0026-Release-CI-Reuse).

## HA Release Gate

The `HA resilience contract` job builds a `.git`-free context from the same committed full-product source.
It starts two compatible but visibly skewed application builds with shared PostgreSQL and Redis, an NGINX proxy, and a real runner.

The gate injects node pause, kill, network partition, Redis restart, database loss, runner reconnect, and a drained rolling replacement.
It fails unless the API remains available where specified, readiness fails closed on SQL loss, coordinated work degrades safely on Redis loss, every accepted write converges, audit history remains continuous, and no duplicate schedule, task, workflow-node, or approval decision exists.

The machine-readable result is uploaded as `ha-resilience-<source-sha>` from `dist/ha-resilience/report.json` and retained for 14 days.
The operator procedures and report acceptance fields are documented in [High Availability](High-Availability#operator-runbooks).
