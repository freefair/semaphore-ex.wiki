## Status

Accepted

## Context

Upstream loads the authenticated user, system information and saved user options concurrently. Template creation, editing and copying inherit the already loaded task JWT policy instead of fetching `/api/info` again. The same update removes the Ansible subprocess probe from this frequently used endpoint.

## Decision

Retain parallel loading with one request each for `/api/user`, `/api/info` and `/api/user/options`. Attach all requests directly to `Promise.all` and publish user/system state only after all succeed. Read saved language and navigation preferences from the options response body. Preserve invalid-JSON fallback behavior and propagate request failures to the existing login/error flow before activating the socket.

Pass task JWT settings through both template route hosts and their edit dialogs to the form. Keep task-group controls, template permissions and all EX capability/global-permission metadata. JWT settings here govern task-issued tokens; browser authentication continues to use opaque server sessions.

Remove `ansible` from `/api/info` and its two authored API schemas. Administrator diagnostics continue to obtain the Ansible version from `/api/admin/info`. Keep the administrator authorization boundary.

Keep the retired documentation and commercial-module submodules absent. Their upstream CI exclusions do not belong to the product clean-tree check. Adapt the incoming execution-path note to the selected Enhanced Docker/Kubernetes implementations.

The incoming documentation gitlink points to upstream documentation commit `83be1e0b8b7420907ff28d5de7d77a2be1026662`, which removes partial project-create/restore outcomes. EX still records those outcomes in its active handlers, so retain the existing EX audit documentation.

The static production-bundle browser smoke test models the backend authentication boundary for all three bootstrap routes. `/api/user`, `/api/info` and `/api/user/options` each return HTTP 401 without a session. Mocking only the first route lets the others hit the static file server and return misleading HTTP 404 responses; the first rejection can then select the generic error screen. The fixture asserts that all three routes were exercised while retaining real login rendering, rejected-credential submission and console-error checks. Production behavior and test timeouts stay unchanged.

## Alternatives

Serial loading preserves behavior but loses the upstream latency improvement. Fetching system information in every template form duplicates work and risks inconsistent snapshots. Removing EX metadata or task-group controls would violate existing contracts.

## Verification contract

- Exercise concurrent request start, saved preferences, malformed options and rejected requests without publishing partial identity state.
- Reject an identity failure promptly even when options are still pending; no promise rejection may be left unattached.
- Check inherited JWT TTL hints and template normalization without a global-info request.
- Preserve the system-information metadata JSON contract and run the complete retained product gates.
- Verify saved preferences and create/edit/copy JWT controls at desktop and mobile widths, restricted-user permissions and absence of commercial surfaces.
