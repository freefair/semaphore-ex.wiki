## Context

Upstream builds the application with Vue 3, Vuetify 4 and Vite, and runs the component suite with Vitest. Keeping Vue CLI for EX would require maintaining a second implementation of each shared component and test as future upstream fixes arrive.

## Decision

Use the upstream frontend stack for both shared and EX components. Port the EX controls, permission decisions, operational feature flags, keyboard interactions and component tests together. Keep the single full-product build and the existing Go embed and subpath contracts.

Keep production assets free of source maps. Build hidden source maps separately for release diagnostics and associate them with the matching production assets. The maintained reachability check continues to cover the shipped UI, including lazy routes and EX feature panels.

This decision supersedes the frontend toolchain section of [ADR 0041](ADR-0041-Scoped-Execution-and-Repository-Boundaries).

## Verification

Run the complete frontend suite and product build with the pinned Node version. Exercise the affected controls and permission boundaries at desktop and mobile widths, and check the production asset and debug-map artifacts before publication.

The Full Product Build artifact job runs its browser smoke test on the Ubuntu 24.04 x64 runner. Keep the runner image compatible with the Chromium binaries and native dependencies in the Playwright lockfile when updating either pin.
