<a id="notifications"></a>

Semaphore provides two notification paths.
**Task alerts** send task results to the chat and SMTP channels below using startup configuration and task alert preferences.
**[Notification governance](Notification-Governance)** routes persisted lifecycle events to [PagerDuty](Notifications-PagerDuty), [Opsgenie](Notifications-Opsgenie) and [ServiceNow](Notifications-ServiceNow), with scoped destinations, rules and delivery history.
Governance is independent of the legacy project alert switch.

<a id="how-delivery-works"></a>

## How delivery works

For the legacy task-alert channels, these settings decide whether a message is sent:

1. **The channel is configured on the server.** Each provider has its own keys in
   `config.json`. See the page for that provider below.
2. **The project allows alerts.** *Allow alerts for this project* in
   [project settings](Project-Settings) is the master switch. With it
   off, no channel sends anything about that project.
3. **The template asks for it.** A task template chooses whether to alert on
   success, on error, or not at all, see [Task Templates](Task-Templates).

Use **Test alerts** in project settings to send a test message through every
configured channel without running a task.

<a id="channels"></a>

## Channels

| Channel | Page |
|---|---|
| E-mail (SMTP) | [Email](Notifications-Email) |
| Telegram | [Telegram](Notifications-Telegram) |
| Slack | [Slack](Notifications-Slack) |
| Microsoft Teams | [Teams](Notifications-Microsoft-Teams) |
| Rocket.Chat | [Rocket.Chat](Notifications-RocketChat) |
| DingTalk | [DingTalk](Notifications-DingTalk) |
| Gotify | [Gotify](Notifications-Gotify) |

Several legacy channels can be enabled together. SMTP additionally checks each project member's personal email-alert preference.
Governed incident providers use their own destinations and rules rather than these startup channel settings.

<a id="per-project-overrides"></a>

## Per-project overrides

Telegram supports a per-project chat: set **Telegram Chat ID** in
[project settings](Project-Settings) to route one project's alerts to
a different chat than the server-wide one. Other legacy channels use the server configuration for all projects.
Governance supports separate project destinations through its [project API](Notification-Governance#api); the current governance UI manages global scope only.

<a id="where-to-start"></a>

## Where to start

Configure one channel first, turn on *Allow alerts for this project*, and press
**Test alerts**. Once a test message arrives, enable alerts on the templates that
matter.
