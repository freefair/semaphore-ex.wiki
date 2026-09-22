<a id="opsgenie"></a>

Opsgenie delivery uses Alert API v2 through [notification governance](Notification-Governance).
The adapter maps the logical incident key to an alert `alias`; trigger/update events reuse it and resolve closes by that alias.

## Setup

1. Obtain an API integration key for the intended Opsgenie account and region.
2. Create an `opsgenie` destination, select `us` or `eu`, and enter the key as the write-only credential.
3. Optionally select a fixed priority `P1`–`P5`; leaving it empty maps event severity to priority.
4. Optionally add responders. In the UI, enter one responder per line, for example `team:name:Operations` or `user:username:operator@example.com`.
5. Enable the destination, send a controlled test, and inspect its progress until successful or terminal.
6. Add same-scope routing rules, including info-level resolve events for recovery.

Responder types are `team`, `user`, `escalation` and `schedule`.
Each uses exactly one identity: `id` or `name` for teams/escalations/schedules, and `id` or `username` for users.
At most 50 responders are accepted; each identity is at most 256 bytes.

## Asynchronous delivery

HTTP `202` is acceptance for processing, not successful delivery.
Semaphore persists the request ID and performs bounded request-status polling.
The history can therefore remain pending before becoming succeeded or failed.
Safe provider request IDs and the incident alias are visible; API keys and raw response bodies are not.

Rate limits and retryable transport/server failures follow the governance retry policy.
After correcting a terminal failure, retry preserves the logical incident identity while clearing obsolete asynchronous request state.
A controlled test creates a real alert; close that test in Opsgenie after verification.
