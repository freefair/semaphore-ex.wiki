Semaphore EX can record authentication, account, resource and task activity in SQL and send it to Syslog or HEC receivers over verified TLS. Recording is disabled by default. This feature is included in the product and has no license requirement.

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

### Multiple-role events

Membership events carry role references in `metadata.roles`. Role-change events use `metadata.old_roles` and `metadata.new_roles`; each reference includes the immutable ID and the slug at the time of the event. Historical events keep their original metadata, and `owner_self_change` remains a recognized historical reason alongside `last_owner`.

Role create and update events record the persisted slug. A successful force deletion records one canonical role-delete event with its actual `metadata.impact`: affected member assignments, projects and template grants. Global impact includes direct global-role assignments. This bulk event does not synthesize separate per-member events from a non-transactional snapshot.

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

These events can accompany an HTTP error because the request completed only partly.
Project create and restore no longer keep a partly created project: a failed step deletes it again and records no event.
The reasons `restore_failed` and `setup_failed` remain valid for events stored by earlier versions. Denied or stale operations are not successful resource mutations.

Coverage remains distinct from the EX signed-webhook catalog and is not a complete history of every mutation. Direct CLI database commands bypass HTTP recording; workflow lifecycle, scheduled background secret sync, cache operations and other unintegrated paths must not be assumed to emit an event merely because related API operations do. See [the integration contract](ADR-0033-Resource-and-Task-Audit-Compatibility).

## Browse and export events

Administrators open **Audit log** from the user menu.
The latest events appear first, with up to 50 events per page.
Use **Older**, **Newer**, and **Latest** to move through the retained log.
Click a row to inspect its timestamp, actor, target, project, source, identifiers and metadata, or copy its canonical JSON envelope.
An unknown or unavailable project name appears as its numeric project ID.

Filter by period, user, one or more event kinds, result, project, source IP, or the object selected in an event card.
Clicking an actor, IP, project or object in the card applies the corresponding filter.
Period inputs use the browser's local time zone; the complete selected end minute is included.
**Clear filters** returns to the complete log.
A failed load displays an error with **Retry** rather than claiming that no events exist.

**Export** downloads matching events as CSV or JSON Lines.
Filters and export are included in Semaphore EX without a subscription.
A download contains at most 10,000 matching events; a larger result returns HTTP 413 before any file is sent.
Narrow the period or other filters and retry.
JSON Lines retains each complete canonical envelope; CSV includes an `event_json` column alongside searchable columns.
CSV presentation cells escape spreadsheet formula prefixes.
Each successful server-side export records `audit.log/export`; this records the completed server write, not proof that the browser saved the file.
Reading the global log requires the built-in administrator flag; project administration and delegated roles alone do not grant this new global endpoint.
API requests use `GET /api/audit-log/events` and `GET /api/audit-log/events/export?format=csv` or `format=jsonl`.
Anonymous requests are rejected, and cross-site or same-site cross-origin browser requests cannot read the log.

The existing `GET /api/audit/events` endpoint remains a separate legacy EX event stream with its existing delegated `read_global_audit` permission and array response.
The new screen and downloads read `audit_event`; they do not combine the older `event` table or signed-webhook outbox.
Workflow, governance and other actions recorded only in those older streams are therefore absent from this screen.

Recording and browsing remain separate: turning recording off does not erase retained events.
Upstream migration `2.20.11` adds filter indexes and replaces the timestamp index with a timestamp/sequence index, leaving EX migration history unchanged.
See [the audit browser compatibility decision](ADR-0036-Audit-Browser-Compatibility).

## Reverse proxies

By default, source IP is the direct peer. To accept forwarded addresses from an actual reverse proxy, add only its trusted networks:

```yaml
audit:
  enabled: true
  instance_id: production-eu
  trusted_proxy_cidrs:
    - 192.0.2.0/24
```

Replace the documentation network with your proxy network. Do not trust arbitrary client networks. IPv4-mapped IPv6 networks such as `::ffff:192.0.2.0/120` are normalized to the equivalent IPv4 prefix; mapped prefixes shorter than `/96` are rejected. This setting controls the new audit stream; it does not change the signed webhook's peer-address contract.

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

## HTTPS HEC export

Semaphore EX can send the canonical audit stream to a Splunk HTTP Event Collector receiver.
One HEC destination and one Syslog destination can run together, using different destination IDs.

```yaml
audit:
  enabled: true
  instance_id: production-eu
  splunk_hec:
    id: security-hec
    url: https://splunk.example.com:8088/services/collector/event
    index: security
    ca_file: /etc/semaphore/siem-ca.pem
```

Provide the token through `SEMAPHORE_AUDIT_SPLUNK_HEC_TOKEN` using your deployment's secret injection.
The destination requires an ID, HTTPS URL and nonempty token.
Use the full event endpoint, with no URL userinfo or fragment.
The optional CA bundle extends system trust; certificate verification remains enabled.
If an HTTPS proxy uses a private CA, include its CA in the same trust bundle or system roots.
The proxy certificate is verified against the proxy hostname; `server_name` applies to the HEC receiver inside the tunnel.
Standard `HTTPS_PROXY` and `NO_PROXY` settings apply.
Redirects are rejected so the token cannot be forwarded to another endpoint.

Each HEC envelope contains the canonical audit JSON in `event`, its timestamp in `time`, and the node ID or instance ID in `host`.
The defaults for `source` and `sourcetype` are `semaphore` and `semaphore:audit`.
Keep the destination ID when changing the URL so delivery resumes from the same SQL cursor; a new ID starts with new events.

Requests contain up to 100 events.
An HTTP 2xx response acknowledges a batch only when its bounded body contains a valid HEC JSON response with `code: 0`.
Empty, oversized or malformed responses, nonzero codes and failed transfers leave the batch pending.
Failed deliveries remain pending and are retried, including HTTP 4xx responses.
HA ownership and SQL cursor updates remain independent for each destination.
A receiver acknowledgement does not prove that the event has been indexed or durably stored: deduplicate retries with `event_id` and retain `seq` for ordering.
Leave Splunk indexer acknowledgement disabled; this exporter does not poll acknowledgement channels.

For setup details, see the [HEC configuration reference](Configuration-Reference#audit-log) and [Splunk's HEC examples](https://help.splunk.com/en/splunk-enterprise/get-data-in/collect-http-event-data/http-event-collector-examples).
The implementation contract is recorded in [ADR 0034](ADR-0034-HEC-and-Repository-Compatibility).

## Verification and operations

After restart, check the receiver for `event_code: audit.lifecycle`, `action: start`, and your destination ID in `metadata.destinations`. Then perform a login and inspect the corresponding authentication event. A failed MFA challenge must not be recorded as a successful login.

Events are stored in `audit_event`; `audit_event_sequence` owns sequence allocation and `audit_export_state` holds delivery cursors. These tables are created by upstream migration `2.20.9`, independently of EX migration history. Normal database backups include them. Administrators can browse the retained events from **Audit log** in the user menu. Retention is disabled by default, so account for storage growth unless you configure it.

An audit persistence failure is reported in the server log without changing the primary action's result. Recording is therefore best effort at the action boundary; SQL atomicity protects the stored event and its sequence, not the preceding domain mutation.

See [all audit configuration keys](Configuration-Reference#audit-log), [feature controls](Feature-Flags), and [the integration decision](ADR-0030-Audit-Logging-Compatibility).


## Retention

Set `audit.retention_days` or `SEMAPHORE_AUDIT_RETENTION_DAYS` to a positive number of days to delete older SQL audit events. The default `0` keeps every event; negative values are rejected when audit recording is enabled.

```yaml
audit:
  enabled: true
  instance_id: production-eu
  retention_days: 365
```

Retention runs at startup and then approximately hourly, with jitter between HA nodes. Use the same setting on every node. The database clock determines the cutoff, and every deleted row must be older than it. Deletion proceeds in bounded sequence ranges under a ten-minute pass deadline. A later pass continues remaining work. Upstream migration `2.20.10` adds the timestamp index without changing EX migration identities.

Retention deletes old events even when Syslog or HEC has not exported them. Choose a period longer than the longest receiver outage you need to survive. Deletion cannot be reversed by changing the setting. A pass that deletes rows records `audit.retention/delete` with the number deleted and the completed sequence boundary. This retention policy does not delete the independent EX signed-webhook outbox.

## Export metrics

Enable the authenticated [metrics endpoint](Metrics) to scrape the selected Syslog and HEC exporters:

| Metric | Meaning |
|---|---|
| `semaphore_audit_export_pending_events` | SQL events after the destination's durable cursor |
| `semaphore_audit_export_oldest_pending_seconds` | Age of the oldest pending event; zero when the destination is caught up |
| `semaphore_audit_export_errors_total` | Failed send attempts observed by this server process |

Backlog gauges refresh at most once every 15 seconds per destination and server; failed queries use the same interval. This avoids rescanning the entire backlog for each delivery batch. Failed-send counters update when a send fails.

Each series has a `destination` label containing the configured destination ID. Keep IDs stable and free of confidential data. Error counters reset when a process restarts; sum their increases across HA nodes. Lease contention and normal shutdown are not failed sends. Pending-event gauges describe retained SQL rows, so retention can reduce a backlog without successful delivery.

```promql
sum by (destination) (increase(semaphore_audit_export_errors_total[15m]))
```

The sync contract is documented in [ADR 0035](ADR-0035-Retention-and-Repository-Picker-Compatibility).

## OIDC mapping administration

The Roles-page mapping editor records `iam.role_mapping/create` and
`iam.role_mapping/delete` with the acting administrator, project, provider,
group and immutable role reference. Successful mapping deletion also records
`iam.mapped_role/remove` for revoked assignments with cause `mapping_deleted`.
Protected-administrator and ownership conflicts leave the mapping and grants
unchanged. Existing advanced OIDC mapping and login reconciliation retain their
provider-scoped audit and redacted reconciliation history.
