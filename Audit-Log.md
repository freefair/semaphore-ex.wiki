Semaphore EX can record authentication, account, resource and task activity in SQL and send it to a Syslog receiver over verified TLS. Recording is disabled by default. This feature is included in the product and has no license requirement.

The [signed audit webhook](Audit-Webhook-Export) is a separate stream with its existing administration API, event schema and delivery history. Enabling `audit.enabled` does not enable or replace that webhook.

## Enable recording

Add this section to the server's YAML configuration and restart:

```yaml
audit:
  enabled: true
  instance_id: production-eu
```

`instance_id` must contain 1–255 printable ASCII characters without spaces. Use the same installation ID on all HA nodes. The equivalent variables are `SEMAPHORE_AUDIT_ENABLED=true` and `SEMAPHORE_AUDIT_INSTANCE_ID=production-eu`.

Events contain a stable event ID, SQL sequence, database timestamp, actor, outcome, target and allowlisted metadata. Token values are represented by fingerprints. Failed login names and account names may contain personal data. Request bodies, passwords, secret values and task output are not event fields.

Recording covers authentication and MFA, users and API tokens, external identities, project membership and role definitions, template permissions, project resources and backup operations, environments and credentials, configured secret-storage operations, task execution and runner lifecycle. Settings changes and server startup are recorded too. Managed LDAP failures and explicit LDAP/OIDC links retain their existing signed-webhook records as well.

### Task and runner events

Task creation records its server-derived trigger: API, schedule, integration, autorun or workflow. Approval requests and decisions, stop requests, task completions and task-history deletion have distinct actions. Runner events cover administration, registration and unregistration, invalid registration tokens, and rejected status reports.

For a completion event, `metadata.result` contains the persisted task status. `metadata.end_reason` identifies a server timeout or lost runner when available. A stop request is separate from completion: tasks requiring executor shutdown evidence remain stopping until their lifecycle confirms termination. The initiating user and the component or runner completing the task are separate identities. Completion reasons may be absent after HA hydration; this optional metadata is not a durable cause history. A queued task stopped before execution may have no completion event.

Task arguments, variables, output, runner tags, repository URLs, host-config URLs and integration aliases are not audit fields. During an HA rolling upgrade, a node running older code may omit newly introduced events.

### Partial resource operations

Some operations persist a resource before a later step fails. Their events describe the saved result with `metadata.partial=true` and a bounded reason:

| Reason | Persisted operation and incomplete step |
|---|---|
| `secret_failed` | An environment was saved or deleted, but a secret operation failed. |
| `inventory_failed` | A template was created, but its generated inventory was not. |
| `restore_failed` | A project was created from backup, but restoring its contents did not finish. |
| `setup_failed` | A project was created, but its setup did not finish. |

These events can accompany an HTTP error because the request completed only partly. Denied or stale operations are not successful resource mutations.

Coverage remains distinct from the EX signed-webhook catalog and is not a complete history of every mutation. Direct CLI database commands bypass HTTP recording; workflow lifecycle, scheduled background secret sync, cache operations and other unintegrated paths must not be assumed to emit an event merely because related API operations do. See [the integration contract](ADR-0033-Resource-and-Task-Audit-Compatibility).

## Reverse proxies

By default, source IP is the direct peer. To accept forwarded addresses from an actual reverse proxy, add only its trusted networks:

```yaml
audit:
  enabled: true
  instance_id: production-eu
  trusted_proxy_cidrs:
    - 192.0.2.0/24
```

Replace the documentation network with your proxy network. Do not trust arbitrary client networks. This setting controls the new audit stream; it does not change the signed webhook's peer-address contract.

## TLS Syslog export

```yaml
audit:
  enabled: true
  instance_id: production-eu
  syslog:
    id: security-syslog
    address: siem.example.com:6514
    timeout: 10s
    ca_file: /etc/semaphore/siem-ca.pem
    server_name: siem.example.com
```

Both destination ID and address are required when export is configured. System certificate trust applies; `ca_file` optionally adds PEM CA certificates. `server_name` overrides the certificate name when needed. Certificate verification remains enabled and TLS 1.2 or newer is required. Invalid settings or unreadable CA configuration prevent startup.

Keep the destination ID when changing its address or certificate: SQL remembers the last sent sequence under that ID. A new ID begins with new events, including the startup event, rather than replaying historical rows.

Delivery uses RFC 5424 Syslog with RFC 5425 octet-counted TLS framing and the canonical audit JSON envelope as its message body. The message's hostname is the event's node ID, or its instance ID when no node ID is present; the message ID is its event code. Deduplicate retries using `event_id` and order records using `seq`.

After restart, export resumes from the SQL cursor. Receiver failures leave pending rows for retry. HA nodes coordinate one exporter per destination; loss of coordination pauses delivery. A successful network write is not an application acknowledgement from the receiver: undetected transport loss remains possible, and retries or failover may produce duplicates.

## Verification and operations

After restart, check the receiver for `event_code: audit.lifecycle`, `action: start`, and your destination ID in `metadata.destinations`. Then perform a login and inspect the corresponding authentication event. A failed MFA challenge must not be recorded as a successful login.

Events are stored in `audit_event`; `audit_event_sequence` owns sequence allocation and `audit_export_state` holds delivery cursors. These tables are created by upstream migration `2.20.9`, independently of EX migration history. Normal database backups include them. This feature has no event browser or automatic retention policy; account for storage growth.

An audit persistence failure is reported in the server log without changing the primary action's result. Recording is therefore best effort at the action boundary; SQL atomicity protects the stored event and its sequence, not the preceding domain mutation.

See [all audit configuration keys](Configuration-Reference#audit-log), [feature controls](Feature-Flags), and [the integration decision](ADR-0030-Audit-Logging-Compatibility).
