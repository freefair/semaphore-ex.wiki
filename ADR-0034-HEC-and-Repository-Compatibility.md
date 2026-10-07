## Status

Accepted

## Context

Upstream adds Splunk HEC configuration and repository checkout recovery with process-level debug logging.
The selected Enhanced module previously exports the canonical audit stream only over TLS Syslog.
Accepting the configuration without a transport would silently omit an upstream feature.
Enabling child-process debug output also introduces a new sink for repository and project-mapped credentials.

## Decision

Implement HEC in the selected Enhanced audit exporter and keep the existing Syslog contract.
Each configured destination has its own durable SQL cursor and HA ownership lease.
Use HTTPS with certificate verification, bounded request/response handling, no redirects, and sanitized errors.
An HTTPS proxy is a separate TLS peer: verify its own hostname before CONNECT, then verify the HEC hostname or explicit `server_name` inside the tunnel.
Only an HTTP 2xx response with a bounded HEC JSON acknowledgement containing `code: 0`, received under a valid lease, advances a cursor.
An empty response is not proof of HEC acceptance, even if an intervening proxy returns HTTP success.
Keep destination IDs stable across endpoint changes and require distinct IDs when both transports are configured.
No new migration or external commercial module is required.

Retain upstream checkout validation and serialized browse access.
Apply the existing credential redaction policy before new repository debug output reaches process logging.
Preserve local task lifecycle, command-output finalization and task-specific SSH behavior.

Keep the independent product Wiki as the documentation source.
The upstream docs gitlink and reference generator remain removed.
The incoming docs also describe audit retention and export metrics absent from the selected source revision; those claims are not imported as supported features.

## Alternatives

- Keeping configuration with no implementation loses observable upstream behavior.
- Replacing the complete existing exporter increases regression risk for its established Syslog, lifecycle and HA contracts.
- Removing debug diagnostics would discard the upstream troubleshooting improvement instead of securing its new output sink.
- Restoring the docs submodule and generator would contradict the Wiki-only maintenance policy.

## Verification contract

Exercise real TLS HEC delivery, rejection and retry, timeout and cancellation, credential-safe failures, independent destinations, durable cursor recovery and loss of HA ownership.
Retain Syslog regressions and upstream mapped-proxy tests.
Exercise repository browse debug output with credential tripwires and preserve concurrent checkout serialization.
Run the complete retained sync gates and review the final integrated patch before publication.
