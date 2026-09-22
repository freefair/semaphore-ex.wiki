<a id="notification-governance"></a>

Notification governance records task, workflow and approval lifecycle events and routes matching events to PagerDuty, Opsgenie or ServiceNow.
Destinations, routing rules, filtered outcomes and delivery attempts are stored in SQL.
It is independent of the legacy [task-alert channels](Notifications).

- [Scope and permissions](#scope-and-permissions)
- [Configure delivery](#configure-delivery)
- [Routing and incident identity](#routing-and-incident-identity)
- [History and recovery](#history-and-recovery)
- [API](#api)

## Scope and permissions

The **Notification governance** panel on the **Audit webhook** page (`/audit-webhooks`) manages **global** destinations and rules.
Project destinations, rules and histories are supported by the API below; the current UI does not provide a project-governance editor.
Routing stays within the event's scope: a global destination does not receive project task events merely because it exists globally.

| Action | Global scope | Project scope |
|---|---|---|
| Destination/rule configuration, test send and retry | `CanManageGlobalSystem` | `CanManageProjectResources` |
| Routing preview, event history and delivery history | `CanReadGlobalAudit` | `CanViewProjectResources` |

Built-in administrators satisfy global permissions; delegated roles remain subject to their effective permissions.
Project requests also require access to that project.

The event contract accepts `task`, `workflow`, `approval` and `system` sources.
Project task/workflow/approval producers are implemented.
Global system-event storage and controlled test delivery are implemented, but this version has no automatic global system-event producer: do not expect a global rule alone to monitor HA health or capture project events.

## Configure delivery

1. Configure persistent option encryption, or its access-keyring fallback, before storing a provider credential; see [encryption](Security-Encryption).
2. In the desired scope, create an enabled destination with a name, provider, optional environment label and provider configuration.
3. Supply the provider credential once. Reads expose only `credential_configured`; editing without a new credential preserves the existing value.
4. Use **Test delivery** to enqueue a clearly identified provider test. This creates a real provider alert/incident; it is not a dry run. The destination must be enabled, unpaused and credential-configured.
5. Create an enabled routing rule for that destination, selecting source kinds, lifecycle actions and minimum severity.
6. Use **Routing preview** to check selection without sending, then inspect a real source event and its delivery history.

Provider setup: [PagerDuty](Notifications-PagerDuty), [Opsgenie](Notifications-Opsgenie), [ServiceNow](Notifications-ServiceNow).
An environment label identifies a destination; it is not an event-environment filter.

## Routing and incident identity

Rules match source kinds, lifecycle actions (`trigger`, `update`, `resolve`) and minimum severity (`info`, `warning`, `error`, `critical`).
Multiple matching rules for one destination create one delivery for that event.
No matching enabled destination leaves an inspectable filtered event.

Task failures emit error/trigger, task success emits info/resolve, and stopped tasks emit warning/update.
Ensure the recovery rule accepts `resolve` at `info`; a rule limited to error severity will not deliver a later success.
The incident key binds the source lifecycle so repeated events and retries retain the provider correlation identity.

Source changes and their notification outbox records are persisted transactionally.
Only bounded, allowlisted identifiers and status details reach the provider adapters; task output and arbitrary event payloads are not notification fields.

## History and recovery

Event history distinguishes filtered events from routed ones.
Delivery history shows destination, source/lifecycle, incident key, status, attempts and a stable failure reason, plus safe provider request/record identifiers when available.

The worker polls every two seconds and claims deliveries with SQL leases.
Retryable failures use bounded exponential backoff and jitter, with rate-limit hints where supported; the maximum is eight attempts.
Provider validation/authentication failures can become terminal earlier.
Opsgenie HTTP acceptance remains pending until its asynchronous request status is known.

Pausing a destination defers delivery; resume makes deferred work eligible again.
Disabled or changed destination configuration can cause queued deliveries to fail instead of silently using a different credential or provider.
After correcting a terminal failure, **Retry** requeues the existing logical delivery against the current eligible destination configuration and clears stale provider request state.
It does not create a new incident identity.

Configuration writes use optimistic revisions.
On a conflict, reload the current object and apply the intended change to that revision.
A controlled test has its own lifecycle identity; clean up the resulting test alert in the provider when finished.

## API

Use prefix `/api/notification-governance` for global scope or `/api/project/{project_id}/notification-governance` for one project.
All requests use normal authenticated sessions/API tokens and the permissions above.

| Method | Suffix | Purpose |
|---|---|---|
| `GET`, `POST` | `/destinations` | List or create destinations |
| `GET`, `PUT`, `DELETE` | `/destinations/{destination_id}` | Read, update or delete one destination |
| `POST` | `/destinations/{destination_id}/pause`, `/resume` | Pause or resume delivery |
| `POST` | `/destinations/{destination_id}/test` | Enqueue a controlled provider test |
| `GET`, `POST` | `/rules` | List or create routing rules |
| `PUT`, `DELETE` | `/rules/{rule_id}` | Update or delete a rule |
| `POST` | `/routing/preview` | Preview a bounded event in the same scope |
| `GET` | `/events`, `/deliveries` | Paginated event/delivery history |
| `POST` | `/deliveries/{delivery_id}/retry` | Retry an eligible terminal delivery |

Updates/deletes and pause/resume carry the current `revision` in their JSON body.
List/history requests accept bounded `count` and `offset` parameters.
The authored OpenAPI specification does not yet contain these governance schemas.
Use the [additional API route guide](API-Feature-Routes) and the published [notification request/response types](https://github.com/freefair/semaphore-ex/blob/develop/pro_interfaces/notification.go) for exact fields.

### Project delivery example

For project `42`, create a PagerDuty destination with `POST /api/project/42/notification-governance/destinations`:

```json
{
  "name": "Deployment alerts",
  "provider": "pagerduty",
  "environment": "production",
  "region": "eu",
  "credential": "<PagerDuty integration routing key>",
  "enabled": true
}
```

Supply the actual routing key through your API client's protected input; the placeholder above is not a usable credential.
Use the returned destination `id` in `POST /api/project/42/notification-governance/rules`:

```json
{
  "destination_id": 7,
  "source_kinds": ["task", "workflow", "approval"],
  "lifecycle_actions": ["trigger", "update", "resolve"],
  "minimum_severity": "info",
  "enabled": true
}
```

Replace `7` with that destination's actual ID. This example includes successful resolve events as well as failures.
Use routing preview before relying on delivery and inspect the project's `/events` and `/deliveries` endpoints for the result.
