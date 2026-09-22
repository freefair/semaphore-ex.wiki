<a id="admin-guide"></a>

This section is for administrators who install and operate Semaphore for other
people. Deployment and startup configuration require host access; other administration surfaces use the web interface or API with the relevant global permissions. Work done
inside a project through the web interface is covered in the
[User Guide](User-Guide).

Semaphore is a single Go binary with a web interface and a REST API. It stores
its data in SQLite, MySQL, or PostgreSQL, keeps credentials encrypted, and runs
tasks either on the server itself or on separate runners. A working installation
therefore comes down to four decisions: how to install it, where the database
lives, how users sign in, and where tasks execute.

<a id="set-up"></a>

## Set up

Everything you configure before or around starting the server.

| Page | What it covers |
|---|---|
| [Installation](Installation) | Package manager, Docker, binary, Kubernetes, and a manual setup. |
| [Configuration](Configuration) | The `config.json` file, environment variables, and every supported option. |
| [Upgrading](Upgrading) | Moving to a newer release and what to check first. |
| [Reverse proxy](Reverse-Proxy) | Serving Semaphore behind nginx, Apache, or Caddy, with TLS. |
| [Security](Security) | Password hashing, secret encryption, network hardening, and task JWTs. |
| [Authentication](Authentication) | Local accounts and two-factor, LDAP and Active Directory, and single sign-on with twelve OpenID Connect providers. |
| [Runners](Runners) | Executing tasks on machines other than the server. |
| [High availability](High-Availability) | Running several Semaphore nodes against one database. |

<a id="operate"></a>

## Operate

Everything you do on a server that is already running.

| Page | What it covers |
|---|---|
| [Instance administration](Instance-Administration) | Users, runners, roles, capabilities, policies and integration surfaces. |
| [CLI](CLI-Guide) | Managing users, projects, vaults, runners, and database migrations from the shell. |
| [API](API-Guide) | Authenticating with a token and driving Semaphore programmatically. |
| [CI/CD integration](CI-CD-Integration) | Starting Semaphore tasks from an external pipeline. |
| [Logs](Logs) | Server logs, task logs, and forwarding them elsewhere. |
| [Metrics](Metrics) | The Prometheus endpoint and the metrics it exposes. |
| [Notifications](Notifications) | Delivery channels for alerts: e-mail, Telegram, Slack, and others. |

<a id="where-to-start"></a>

## Where to start

If you are installing Semaphore for the first time, read
[Installation](Installation) and pick one method, then
[Configuration](Configuration) to learn how options are supplied.
Put the server behind a [reverse proxy](Reverse-Proxy) with TLS
before anyone else uses it.
