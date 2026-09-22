<a id="pagerduty"></a>

PagerDuty delivery uses Events API v2 through [notification governance](Notification-Governance).
A trigger or update uses the same stable `dedup_key`; a resolve uses that key to resolve the corresponding alert.

## Setup

1. Obtain an Events API v2 integration routing key for the intended PagerDuty service.
2. Create a destination with provider `pagerduty`, the service region (`us` or `eu`), a name and optional environment label.
3. Enter the routing key as the write-only credential and enable the destination.
4. Send a controlled test and inspect delivery history. This sends a real labeled test alert.
5. Add same-scope routing rules for the desired source events, including info-level resolve events if recovery should close the alert.

The adapter selects a fixed endpoint from the region; it does not accept arbitrary provider URLs.
A successful delivery means PagerDuty accepted the event, not that a responder acknowledged or resolved the incident.
History retains the logical incident key and safe result classification; it never returns the routing key or unrestricted provider response.

## Troubleshooting

An invalid routing key or other non-retryable client rejection requires correcting the destination before retrying.
Rate limits, network errors and retryable server responses use the bounded governance retry policy.
A destination configuration change is revision-fenced so an older queued delivery cannot silently use a different provider configuration.
For cleanup, resolve the controlled test alert in PagerDuty using its displayed correlation identity.
