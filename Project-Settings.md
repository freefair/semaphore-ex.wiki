<a id="settings"></a>

The **Settings** tab of the project dashboard is available to users with project update permission, including project **Owners**. Individual governance panels enforce their own permissions. It holds the general project options and the destructive actions.

![Project settings](https://raw.githubusercontent.com/wiki/freefair/semaphore-ex/static/assets/project-settings-general.webp)

<a id="general"></a>

## General

| Field | Description |
|---|---|
| **Project Name** | Display name shown in the project switcher and in alerts. |
| **Max number of parallel tasks** | Optional. Maximum number of tasks of this project that may run at the same time. Leave it empty for no limit. Tasks above the limit stay in the queue with the status `waiting` until a slot is free. |
| **Telegram Chat ID** | Optional. Sends alerts for this project to a different Telegram chat than the one configured globally. See [Telegram notifications](Notifications-Telegram#per-project-chat-ids). |
| **Allow alerts for this project** | Master switch for notifications. When it is off, no channel sends alerts about tasks of this project, even if the channel is configured on the server. |

**Test alerts** sends a test message through every configured [notification channel](Notifications), so you can verify the server configuration without running a task. **Save** applies the changes.

## Execution governance

The settings page also exposes these panels when their capabilities and your
permissions allow them:

- [Deployment windows](Deployment-Windows): publish rules, preview target impact,
  inspect current eligibility, and read decision history.
- [Policy guardrails](Policy-Guardrails): edit and validate policies, test fixtures,
  preview impact, publish revisions, and inspect history. Rollback requires its
  separate permission.
- [Workflow file artifact retention](Workflow-File-Artifacts#retention-governance):
  set a project policy that narrows the global retention and size limits.

<a id="danger-zone"></a>

## Danger Zone

| Action | Effect |
|---|---|
| **Backup project** | Downloads a JSON file with the project definition: templates, inventories, variable groups, keys (without secret values), repositories, schedules, views, and integrations. Restore it through **New Project → Restore project** or with [`semaphore projects import`](CLI-Projects). |
| **Clear cache** | Deletes all cached files of the project on the server, for example cloned repositories. The next task clones the repositories again. The action is irreversible. |
| **Delete project** | Deletes the project with all its resources and task history. There is no undo. |

<a id="related-settings"></a>

## Related settings

- Members and roles: [Teams](Teams)
- Runners attached to the project and runner tags: [Project runners](Project-Runners)
- Notification channels are configured on the server: [Notifications](Notifications)
