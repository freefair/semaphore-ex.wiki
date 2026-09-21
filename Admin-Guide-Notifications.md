<a id="notifications"></a>

Semaphore reports task results to chat and e-mail. A channel is configured once on
the server, in `config.json` or through environment variables, and then applies to
every project. Which tasks produce an alert is decided per project and per template
in the web interface.

<a id="how-delivery-works"></a>

## How delivery works

Three settings decide whether a message is sent, and all three must allow it:

1. **The channel is configured on the server.** Each provider has its own keys in
   `config.json`. See the page for that provider below.
2. **The project allows alerts.** *Allow alerts for this project* in
   [project settings](User-Guide-Projects-Settings) is the master switch. With it
   off, no channel sends anything about that project.
3. **The template asks for it.** A task template chooses whether to alert on
   success, on error, or not at all, see [Task Templates](User-Guide-Task-Templates).

Use **Test alerts** in project settings to send a test message through every
configured channel without running a task.

<a id="channels"></a>

## Channels

| Channel | Page |
|---|---|
| E-mail (SMTP) | [Email](Admin-Guide-Notifications-Email) |
| Telegram | [Telegram](Admin-Guide-Notifications-Telegram) |
| Slack | [Slack](Admin-Guide-Notifications-Slack) |
| Microsoft Teams | [Teams](Admin-Guide-Notifications-Teams) |
| Rocket.Chat | [Rocket.Chat](Admin-Guide-Notifications-Rocket) |
| DingTalk | [DingTalk](Admin-Guide-Notifications-Ding) |
| Gotify | [Gotify](Admin-Guide-Notifications-Gotify) |

Several channels can be enabled at the same time; each one receives every alert
that passes the three checks above.

<a id="per-project-overrides"></a>

## Per-project overrides

Telegram supports a per-project chat: set **Telegram Chat ID** in
[project settings](User-Guide-Projects-Settings) to route one project's alerts to
a different chat than the server-wide one. Other channels use the server
configuration for all projects.

<a id="where-to-start"></a>

## Where to start

Configure one channel first, turn on *Allow alerts for this project*, and press
**Test alerts**. Once a test message arrives, enable alerts on the templates that
matter.
