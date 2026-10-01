Semaphore EX can record authentication and account activity in SQL and send it to a Syslog receiver over verified TLS. Recording is disabled by default. This feature is included in the product and has no license requirement.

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

Recording covers the integrated authentication, MFA enrollment/completion, user, API-token, external-identity, project-membership, global and project role-definition, and template-permission handlers, settings changes, and server startup. Managed LDAP failures and explicit LDAP/OIDC links use the same new event stream without changing their existing signed-webhook records. Coverage is distinct from the EX webhook event catalog; this stream is not a complete history of every resource mutation. CLI database commands do not pass through HTTP audit middleware.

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
