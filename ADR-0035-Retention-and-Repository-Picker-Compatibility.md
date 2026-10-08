## Status

Accepted

## Context

Upstream adds audit retention, a shared metric registry parameter for the exporter, and application-specific repository path suggestions. Semaphore EX selects its own durable Syslog/HEC implementation and has independent upstream and EX migration histories.

## Decision

Retain upstream migration `2.20.10` under its canonical identity. Preserve the database-clock cutoff, per-row age condition, bounded deletion passes and optional retention lifecycle. The default remains zero. Configured retention intentionally removes old rows regardless of exporter progress; operators choose a period exceeding their required receiver outage tolerance.

Initialize one shared metric registry before the audit service, and implement the documented pending-count, oldest-age and send-error metrics in both selected Enhanced transports. SQL cursors remain authoritative, HA ownership remains enforced, and labels expose only configured destination IDs. Rate-limit backlog observation to once per 15 seconds per destination and process, including query failures, so draining multiple batches does not rescan the entire remaining backlog per batch. The independent EX signed-webhook service and its metrics remain unchanged.

Adopt application-specific file suggestions and confined directory traversal while retaining manually entered paths. Keep existing repository permissions, remote key decryption and debug redaction. Preserve focused fork UI integrations and the rest of the template form.

## Alternatives

A signature-only exporter adapter would compile while omitting the promised observations. Cursor-aware retention would change upstream's explicit storage policy and can prevent configured cleanup indefinitely. Both are excluded from this compatibility merge. Rewriting published history is unnecessary; use the established merge procedure.

## Verification contract

Verify real SQL backlog beyond a single delivery batch, zero backlog, failed sends and counter behavior for Syslog and HEC. Preserve tests for lease loss, redaction and independent destinations. Run retention and forward/rollback migration checks on every supported SQL dialect. Exercise manual paths, directory drill-down, application changes and permissions in desktop/mobile browser views, alongside the complete retained sync gates and security review.
