<a id="project-runners"></a>

Runners execute tasks on machines other than the Semaphore server: closer to the target infrastructure, in another network zone, or with a different toolchain. **Global runners** are managed on the global Runners page and can be considered for tasks across projects. **Project runners** belong to one project and are managed by its team in the **Runners** section. The project runner API lists that project's runners; global candidates can still participate in placement.

![Project runners](https://raw.githubusercontent.com/wiki/freefair/semaphore-ex/static/assets/project-runners-list.webp)

| Column | Content |
|---|---|
| Switch | Enables or disables the runner. A disabled runner receives no tasks. Only project runners have the switch; global runners are managed by the administrator. |
| **Name** | Runner name for this project. |
| **Tag** | Tags of the runner. Templates with a **Runner tag** run only on runners that have that tag. |
| **Status** | **Online** when the runner polled the server recently, **Offline** otherwise. |

<a id="adding-a-runner"></a>

## Adding a runner

You need `CanManageProjectResources`, provided by the built-in **Manager** and **Owner** roles or an applicable custom role. Click **New Runner** and fill in the form.

![New runner dialog](https://raw.githubusercontent.com/wiki/freefair/semaphore-ex/static/assets/project-runner-new.webp)

| Field | Description |
|---|---|
| **Name** | Runner name shown in the list and in task details. |
| **Tags** | Optional. One or more tags. A template with a **Runner tag** is executed only by runners that carry the tag. |
| **Is default** | Runners with this flag also take tasks of templates without a runner tag. A runner without the flag and without tags never receives tasks. |
| **Registration policy** | `standard` or `secure`. Creation always issues a one-time **registration token**; complete registration with `semaphore runner register` or `semaphore runner start --auto-register`. Secure policy adds the requirements in [secure mode](Project-Runner-Secure-Mode). |
| **Webhook** | Optional URL that Semaphore calls when a task is assigned to the runner. Use it to start on-demand (one-off) runners, for example with a cloud function. |
| **Max number of parallel tasks** | Optional. How many tasks the runner may execute at the same time. |
| **Enabled** | Whether the runner receives tasks. |

Save the one-time registration token from the creation dialog; it is not returned by later list or detail reads. If it is lost or expires, reset registration to issue a fresh token. Reset, deactivation and deletion return a conflict while unfinished tasks are assigned; complete or stop that work first. See [runner lifecycle](Project-Runner-Lifecycle).

<a id="installing-the-runner"></a>

## Installing the runner

The runner is the same `semaphore` binary or the `ghcr.io/freefair/semaphore-ex-runner` Docker image started in runner mode. Installation, the configuration file, registration commands, executors (local, Docker, Kubernetes), and security are described in the admin guide: [Runners](Runners) and [CLI: Runners](CLI-Runners).

<a id="routing-tasks-to-runners"></a>

## Routing tasks to runners

1. Give the runner one or more **Tags**, for example `windows-qa-server`.
2. Select the required tags in the template and choose whether `all` or `any` must match.
3. Inspect task placement diagnostics if no eligible runner is available; the task waits until the full health, capacity, tag and executor policy can be satisfied.

Templates without a runner tag go to the runners marked **Is default**, including global default runners. The runner that executed a task is shown on the **Details** tab of the [task window](Tasks#task-window).

<a id="security"></a>

## Security

- Poll-based runners initiate their connection to the server and can live behind NAT. If a webhook is configured, the server must also reach that webhook endpoint to request startup.
- Runner requests authenticate with the issued token. Disabling prevents new placement; registration reset replaces authentication material, and deletion removes the runner. Destructive lifecycle changes are blocked while unfinished tasks are assigned.
- Use HTTPS between runners and the server; see [Network security](Security-Network).
