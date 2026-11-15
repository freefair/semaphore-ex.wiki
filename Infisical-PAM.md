<a id="infisical-pam"></a>

Semaphore EX can route the SSH connections of a task through [Infisical PAM](https://infisical.com/docs/documentation/platform/pam/overview).
The Infisical gateway authenticates to the target with the PAM account's credential, so neither Semaphore nor the runner holds the target password, key or certificate.
The integration is optional: projects without an Infisical storage, or with a storage that routes no hosts, behave exactly as before.
The same storage can also supply [Key Store](Key-Store#infisical-pam) values from Infisical secrets, picked by name.

## What it covers

| Covered | Not covered |
|---|---|
| SSH from tasks on the local executor, on the server or on a remote runner | Container tasks (Docker and Kubernetes executors) |
| Ansible over SSH, Git over SSH and scripts calling `ssh`, `scp` or `sftp` | WinRM: Infisical offers no client-side PAM proxy for it |
| Universal-auth machine identities | Other Infisical authentication methods |
| Accounts without approval, reason prompt or MFA | Accounts whose policy requires approval or MFA; the connection fails with a category |

Infisical PAM is a licensed Infisical feature and needs an Infisical gateway that can reach the targets.

## Prepare Infisical

1. Create an SSH PAM account for each target host, for example `servers/web-1`. Certificate authentication is recommended.
2. Create a machine identity with universal auth and grant it the Connector role on exactly the accounts the project uses.
3. Note the client ID and create a client secret.

## Configure the storage

To configure Infisical once for several projects, use a [global secret storage](Global-Secret-Storages) instead: its routes apply to the projects selected there, together with each project's own storages.

1. Open **Key Store → Storages** and create a storage of type **Infisical PAM**.
2. Set the Infisical URL (HTTPS, for example `https://app.infisical.com`) and, for a private CA, the CA certificate.
3. Enter the machine identity client ID and choose the client secret source: **Store in DB**, **From ENV** or **From File**, as for other storages.
4. Optionally set a sub-organization slug and the PAM session duration (1m to 24h, default `1h`). Choose at least the longest expected task duration; an expired session is replaced on the next connection.
5. Add one route per host: the SSH host name exactly as the task connects to it (inventory host or `ansible_host`) and the PAM account path `folder/account`.

Host names are literal: wildcards are rejected, and each host may be routed by only one storage in a project.
A host that also has a [task SSH key route](Key-Store#additional-keys-for-dependencies) or a [host mapping](Host-Config) fails the task while it is being prepared, before any command runs.

## Before the task starts

The [execution review](Execution-Preflight) in the task start dialog shows each Infisical storage that routes hosts as a reference of kind `secret_storage`: the storage name and its routes as `ssh: <host> → <account>, …`. A list longer than the 2 KiB display bound shows the number of hosts instead.
For a workflow node that runs a template shared from another project, hosts, accounts and the storage name are hidden.
A configuration the task would reject, such as a host routed by two storages or a storage without client secret, is shown as a denial (`infisical_pam_invalid`) with its reason.
A template that runs in a container executor image gets a warning (`infisical_pam_skipped`), because container tasks do not apply the routes.
A change to the routes, the connection settings or the client secret after the review makes the reviewed start stale.
The review shows project members the same routes they can already read under **Key Store → Storages**.
The task loads the routes again when it is dispatched, like host mappings and credentials, so a route removed after enqueue no longer applies.

## What happens during a task

- After the task start is claimed, Semaphore loads the project's Infisical storages and decrypts the client secret, as it does for host mapping credentials.
  For a remote runner, the node that answers the runner's poll loads them again, so dispatch works from any HA node.
  The runner receives the value-free route configuration with the job and the client secret through the encrypted access-key channel.
- Runners announce Infisical PAM support with every poll. A runner that does not, for example one not yet upgraded, never receives a routed task; the task fails with a message to upgrade the runner.
  Docker and Kubernetes runners receive neither routes nor client secret.
- The executor starts one broker per storage on a Unix socket in a private task directory and writes `ssh_config` blocks for the routed hosts.
  They precede all other entries and use `ProxyCommand semaphore infisical-pam-connect`; no TCP port is opened on the runner.
- The first connection to a host logs in with the machine identity and opens a PAM session for its account with the reason `Semaphore EX task #<id> (project #<id>)`.
  Further connections in the same task reuse the session.
- When the task ends, every session is ended through the gateway and the Infisical API, and the task directory is removed.
- SSH multiplexing uses the private, short-lived control path directory every local task gets ([ADR-0051](ADR-0051-Task-Private-SSH-Control-Path)): every `ssh` started through the task wrapper uses it, and Ansible's control path settings are overridden.
  No master connection of another task can carry the task's traffic, and no other task can reuse a connection opened through its sessions.
- Ansible's `sftp` and `scp` transfers receive the routing configuration through `--ssh-common-args`, so file transfers to routed hosts also go through Infisical.
  Inventory variables such as `ansible_ssh_common_args` take precedence over that argument; do not override them for routed hosts.

The task log shows how many hosts are routed, each opened session, and failures with a category such as `approval_required`, `permission` or `transport`.

## Host keys

The Infisical gateway terminates the SSH connection, presents a new host key for every connection and does not verify the target's host key.
Host-key checking is therefore disabled for routed hosts only; the configured policy remains in force for every other host.
Trust in the target's identity rests on the Infisical gateway and its network path.
Semaphore does verify the gateway: its certificate must chain to the session's trust anchor and name the gateway the session was issued for.
Gateways whose certificate carries no gateway identity are rejected.
See [ADR-0050](ADR-0050-Infisical-PAM-SSH-Routing).

## Trust boundaries

- Local executor tasks run under the Semaphore service user. A task of that user can reach the broker socket of a concurrent task, as it can already reach its SSH agent socket and the service's configuration.
  Run projects that must not reach each other's sessions on separate runners or in container executors.
- The runner connects to the relay and gateway addresses the Infisical API returns. Only configure Infisical URLs you trust; the runner's egress policy applies to these connections.

## API

Use storage type `infisical` with `POST /api/project/{project_id}/secret_storages`:

```json
{
  "name": "Infisical",
  "type": "infisical",
  "secret": "<client secret, env var name or file path>",
  "source_storage_type": null,
  "params": {
    "url": "https://app.infisical.com",
    "client_id": "<machine identity client id>",
    "organization_slug": "",
    "ca_certificate": "",
    "session_duration": "1h",
    "pam_routes": [{ "host": "web-1.example.com", "account": "servers/web-1" }]
  }
}
```

The server normalizes the parameters, stores the storage read-only and never returns the client secret.
An Infisical storage cannot be referenced by keys or Variable Groups and cannot be synchronized.
