<a id="architecture"></a>

A Semaphore deployment has three required parts: one **server process**, one
**database**, and a **place where tasks execute**. Everything else — runners, Redis,
a reverse proxy, an identity provider — is optional and added when a specific need
appears.

<a id="the-parts"></a>

## The parts

```mermaid
flowchart LR
  Browser[Browser / API client] --> Proxy[Reverse proxy TLS]
  Proxy --> Server[Semaphore server]
  Server --> DB[(Database)]
  Server --> Tmp[(tmp_path cache)]
  Server -. no runners .-> Local[Local execution]
  Runner[Remote runner] -- polls --> Server
  Runner --> Targets[Managed hosts and cloud APIs]
  Local --> Targets
  Server --> Git[Git repositories]
  Server --> IdP[LDAP / OIDC]
  Server --> Notify[Notification channels]
```

<a id="server"></a>

### Server

A single Go binary. It embeds the compiled web interface, so one process serves the
UI, the REST API, and a WebSocket endpoint at `/api/ws` that streams task output to
open browsers. It listens on port `3000` by default.

Inside that process run several things at once:

| Part | Responsibility |
|---|---|
| HTTP API and UI | Everything the browser and API clients call. |
| Task pool | The queue of tasks, their concurrency limits, and their state. |
| Scheduler | Starts templates on their [cron schedules](Schedules). |
| Local executor | Runs tasks on the server itself when no remote runner handles them. |
| Notifier | Sends [alerts](Notifications) when tasks finish. |

<a id="database"></a>

### Database

SQLite, MySQL, or PostgreSQL, chosen with the `dialect` option. It holds projects,
templates, inventories, schedules, users, roles, task history, and the encrypted
contents of locally stored keys. Back up the database together with configuration and encryption keys; encrypted rows are not recoverable from a database backup alone.
Also preserve externally stored secrets and task-produced files or state that are not held in the database or a remote backend.
The built-in workflow file-artifact service persists metadata and bounded chunks in SQL; it is covered by the database backup.

SQLite is suitable for a single server; select it explicitly for container setup, whose wrapper otherwise defaults to MySQL. Use PostgreSQL or MySQL when
several people rely on the service, and always when you run more than one node.

<a id="file-cache"></a>

### File cache

Execution directories hold cloned repositories and task working files. `tmp_path` (`SEMAPHORE_TMP_PATH`, default `/tmp/semaphore`) controls the project working directories used for managed checkouts. A local-path repository is used at its configured location.
Secret files and SSH-agent sockets have separate `dirs.secrets` and `dirs.ssh_agent_sockets` settings; see the [configuration reference](Configuration-Reference).
Do not assume everything beneath a working directory is disposable: local Terraform state and task-produced files can be the only copies.
Use an explicit remote state backend and configured artifact storage when that data must survive cache cleanup or runner replacement.
Only clear execution caches after active tasks have finished and required data is preserved.

Whichever machine executes a task keeps this cache — the server when tasks run
locally, each runner when they do not.

<a id="where-tasks-execute"></a>

## Where tasks execute

By default the server executes tasks itself, in its own file system and with its own
network access. That is the simplest setup and the right one for a small team managing
hosts the server can already reach.

Adding [runners](Runners) separates the two. A runner is the same binary
started with `semaphore runner start`. It holds no database connection and opens no
inbound port: it polls the server over HTTPS with a bearer token, receives a job,
clones the repository, runs the tool, and streams the output back. Runners let you

- place execution inside a network the server cannot reach,
- execute automation inside a separate trust boundary; the server still prepares and dispatches credentials needed by that task,
- spread load across several machines, and
- route a task to a specific runner with [tags](Runners#runner-tags-pro).

Each runner picks how it launches a job with its `runner.executor.type`:

| Executor | The job runs |
|---|---|
| `local` | As a process on the runner's host, in `tmp_path`. |
| `docker` | In a container the runner starts for that job, then removes. |
| `k8s` | In a Pod the runner creates in your cluster, then removes. |

<a id="ports-and-directions"></a>

### Ports and directions

Every connection is outbound from the component that starts it, which is what makes
runners usable across network boundaries.

| From | To | Purpose |
|---|---|---|
| Browser, API client | Server `:3000` | UI, REST API, WebSocket. |
| Server | Database | All persistent state. |
| Server, runner | Git remotes | Cloning repositories. |
| Server, runner | Managed hosts, cloud APIs | The actual automation. |
| Runner | Server `:3000` | Polling for jobs, streaming output. |
| Server | LDAP, OIDC, SMTP, chat webhooks | Sign-in and notifications. |

<a id="scaling-out"></a>

## Scaling out

Two axes scale independently.

**More execution** means more runners. The server stays a single process, and
tasks are distributed across the runners that are connected.

**More availability** means more servers. Several nodes run against one PostgreSQL
or MySQL database. SQL stores durable admission, ownership, leases and workflow progress; Redis supports cross-node coordination and pub/sub.
Runtime process handles and the selected task-state store remain local to each process. The nodes sit
behind a load balancer that supports WebSocket. This is
[high availability](High-Availability).  SQLite cannot be used
for it.

<a id="whats-next"></a>

## What's next

- [Core concepts](Concepts) — the vocabulary the interface uses.
- [Security model](Security-Model) — trust boundaries and what is encrypted.
- [Installation](Installation) — pick a method and start a server.
