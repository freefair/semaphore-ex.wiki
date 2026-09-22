<a id="manage-runners"></a>

Use [Runners](Runners) for server/runner setup and [CLI runners](CLI-Runners) for registration and process commands.
Global runners are managed on the administrator Runners page; project runners are managed within their project with the required resource permission.

| Operation | Guide |
|---|---|
| Register with a one-time token | [Project runner registration](Project-Runner-Registration) |
| Edit, disable, clear cache, reset registration or delete | [Runner lifecycle](Project-Runner-Lifecycle) |
| Inspect heartbeat, load and completed assignments | [Health and history](Project-Runner-Health-History) |
| Explain task selection and tag matching | [Placement](Project-Runner-Placement) |
| Inspect lost assignments and attempt generations | [Reconciliation](Project-Runner-Reconciliation) |
| Configure secure registration | [Secure mode](Project-Runner-Secure-Mode) |
| Configure container policy and diagnose quarantine | [Docker](Docker-Executor), [Kubernetes](Kubernetes-Executor) |

Lifecycle mutations can return a conflict while unfinished work is assigned.
Resolve or stop that work through the task lifecycle before retrying a destructive mutation.
