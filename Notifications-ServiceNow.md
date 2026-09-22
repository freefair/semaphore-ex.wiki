<a id="servicenow"></a>

ServiceNow delivery creates and updates `incident` records through the versioned Table API and [notification governance](Notification-Governance).
The first trigger creates a record; later updates use its persisted exact `sys_id`.
Semaphore does not provide arbitrary table access or execute a custom Scripted REST API.

## Setup

1. Create a `servicenow` destination with an HTTPS instance origin such as `https://example.service-now.com`.
2. Use a supported vendor hostname ending in `.service-now.com` or `.servicenow.com`, without credentials, a path, query or fragment. Only the default HTTPS port is supported; the adapter rejects non-public resolved addresses.
3. Choose `oauth_client_credentials` and supply a client ID, optional scope and write-only client secret, or explicitly select `basic` with a username and write-only password. OAuth failure never falls back to Basic.
4. Configure the allowed field mappings, enable the destination and send a controlled test.
5. Inspect the resulting record ID/link in delivery history, then create same-scope routing rules for the required lifecycle events.

The integration identity needs the Table API permissions required to create, read for exact reconciliation, and update incidents.
Use the instance's own authorization and field policies for that identity.

## Field mappings

The UI accepts one mapping per line:

```text
short_description=summary
description=lifecycle_action
impact=severity
urgency=severity
```

`short_description=summary` is required.
`description` may map `summary`, `lifecycle_action` or `status`; `impact` and `urgency` map only `severity`.
Each target appears at most once, for at most four mappings.
Severity maps error/critical to `1`, warning to `2`, and info to `3`.

A resolve event updates the configured fields on the known incident.
**It does not set the ServiceNow incident state to Resolved:** `state` and close fields are outside the adapter's field allowlist.
Use your ServiceNow workflow to interpret the delivered lifecycle field if automatic state transitions are required.

## Identity and failure handling

The adapter uses a stable correlation ID and records the exact returned `sys_id`.
Ambiguous creates are reconciled using the bounded correlation contract rather than issuing an unrestricted duplicate create or guessing from incident text.
Updates target only the known record identity.

History displays a safe record identifier/link and bounded failure reason, never a credential or unrestricted response body.
Inspect ambiguous or terminal failures, correct the provider configuration or permissions, then use the governance retry action where available.
A controlled test creates a real incident; close or remove the test record according to your ServiceNow operational policy.
