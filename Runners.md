<a id="runners"></a>

Runners enable running tasks on a separate server from Semaphore EX.

Semaphore runners operate on the same principle as GitLab or GitHub Actions runners:

- You launch a runner on a separate server, specifying the Semaphore server's address and an authentication token.
- The runner connects to Semaphore and signals its readiness to accept tasks.
- When a new task appears, Semaphore provides all the necessary information to the runner, which, in turn, clones the repository and runs Ansible, Terraform, PowerShell, etc.
- The runner sends the task execution results back to Semaphore.

For end users, working with Semaphore with or without runners appears the same.

A local task on a runner inherits the runner service account and its OS restrictions. Before upgrading a runner that uses the former `process` settings, follow the [service identity migration](Security#running-untrusted-code--playbooks).

Tasks use the local server executor unless effective remote mode, template/inventory runner tags, or a requested executor image selects remote execution. Registering a runner alone does not enable remote mode.
For default remote execution set `runners.default_global_runners_mode: require` (or `prefer`; both currently select remote execution). `disable` turns off that default, while an empty value falls back to the deprecated `use_remote_runner`.
Remote placement considers eligible project and global runners and prefers project scope, then fewer unfinished assignments, then lower runner ID. The mode names do not exclude project runners or override that ordering.
A remote task with no eligible runner waits; it does not silently execute on the server.

Using runners offers the following advantages:
- Executing tasks more securely. For instance, a runner can be located within a closed subnet or isolated docker container.
- Distributing the workload across multiple servers. You can start multiple runners; deterministic placement accounts for scope, current assignments, tags, image compatibility, policy and health. See [runner placement](Project-Runner-Placement).

<a id="set-up"></a>

## Set up

<a id="set-up-a-server"></a>

### Set up a server

To set up the server for working with runners you should add following option to your Semaphore server configuration:

```json
{
  "runners": {
    "default_global_runners_mode": "require"
  }
}
```

or with using environment variables:

```bash
SEMAPHORE_DEFAULT_GLOBAL_RUNNERS_MODE=require
```

<a id="setup-a-runner"></a>

### Setup a runner

To set up the runner, use the following command:

```bash
semaphore runner setup --config /path/to/your/config/file.json
```

This command will create a configuration file at `/path/to/your/config/file.json`.

But before using this command, you need to understand how runners are registered on the server.

<a id="registering-the-runner-on-the-server"></a>

### Registering the runner on the server

There are two ways to register a runner on the Semaphore server:
1) Add it via the web interface or API.
2) Use the command line with the `semaphore runner register` command.

<a id="adding-the-runner-via-the-web-ui"></a>

#### Adding the runner via the web UI

![Runner Image](https://github.com/user-attachments/assets/8b0f7890-5767-4139-932d-3e39c217fd57)

<a id="registering-via-cli"></a>

#### Registering via CLI

Create a runner in the UI/API and use its one-time registration token. Project tokens fix the project binding on the server; secure policy requires this flow.
For the legacy shared-token flow, configure `runners.registration_token` on the server and provide the same secret to the runner. The deprecated top-level `runner_registration_token` is a fallback. Keep token material in a secret source.

When the `semaphore runner setup` command asks if you have a Runner token, answer No. Then use the following command to register the runner:

`semaphore runner register --config /path/to/your/config/file.json`

or

`echo REGISTRATION_TOKEN | semaphore runner register --stdin-registration-token --config /path/to/your/config/file.json`

<a id="configuration-file"></a>

### Configuration file

As a result of running the `semaphore runner setup` command, a configuration file like the following will be created:

```yaml
tmp_path: /tmp/semaphore
web_host: https://semaphore.example.org
runner:
  token_file: /var/lib/semaphore/runner-token
  enabled: true
  check_interval_seconds: 5
  connection:
    timeout_seconds: 3
  executor:
    type: local
```

Use either `runner.token` or `runner.token_file`, not both.
Supply the issued token securely to the selected destination, or register with a one-time registration token first.
Other runner options include `max_parallel_tasks`, `webhook` and `one_off`.


You can manually edit this file without needing to call `semaphore runner setup` again.

To re-register the runner, you can use the `semaphore runner register` command. This will overwrite the token in the file specified in the configuration.

<a id="running-the-runner"></a>

## Running the runner

Now you can start the runner with the command:

```
semaphore runner start --config /path/to/your/config/file.json
```

Your runner is ready to execute tasks.

<a id="running-the-runner-in-docker"></a>

### Running the runner in Docker

The `ghcr.io/freefair/semaphore-ex-runner` image starts the runner automatically. Pass the server URL and registration token through environment variables:

```bash
docker run -d \
  -e SEMAPHORE_WEB_ROOT=https://semaphore.example.com \
  -e SEMAPHORE_RUNNER_REGISTRATION_TOKEN=<token> \
  ghcr.io/freefair/semaphore-ex-runner:latest
```

If your playbooks need extra Python packages, mount a `requirements.txt` at `/etc/semaphore/requirements.txt`. The container installs it with `pip3` on every start, before the runner connects to the server:

```bash
docker run -d \
  -e SEMAPHORE_WEB_ROOT=https://semaphore.example.com \
  -e SEMAPHORE_RUNNER_REGISTRATION_TOKEN=<token> \
  -v "$(pwd)/requirements.txt:/etc/semaphore/requirements.txt:ro" \
  ghcr.io/freefair/semaphore-ex-runner:latest
```

See [Installing Additional Python Dependencies](Docker-Installation#installing-additional-python-dependencies) for details on where packages are installed and how failures are handled.

<a id="poll-interval-check_interval_seconds"></a>

### Poll interval (`check_interval_seconds`)

Each runner polls the Semaphore server on a fixed interval for new jobs. Configure it in the runner configuration file:

```json
{
  "runner": {
    "check_interval_seconds": 5
  }
}
```

Or with an environment variable:

```bash
SEMAPHORE_RUNNER_CHECK_INTERVAL_SECONDS=5
```

| Value | Effect |
|-------|--------|
| **5** (default) | Poll for new jobs every five seconds. |
| **Higher** (e.g. 5–30) | Reduces HTTP traffic when you operate many runners against one server. Jobs may start slightly later. |

The Runners page in the Semaphore EX exposes this under **Advanced options** when
generating setup snippets (config file, Docker, and environment-variable examples).

Zero, negative or overflowing intervals fall back to five seconds. A malformed integer environment value fails configuration parsing.

Job polls provide the heartbeat. Choose a poll interval comfortably below the server's `runners.offline_timeout_sec`. Allow room for network delays and for a poll that skips a fresh heartbeat. The server normally persists the heartbeat every third of the offline timeout, up to 45 seconds. It writes sooner on restart, on a pending cache-clear request, or when reported health, capabilities or policy compliance change.

Active jobs report progress every second. A connected, idle local executor reports every 30 seconds. Docker and Kubernetes executors keep the one-second cadence for reconciliation, telemetry and remediation.

### Connection timeout (`connection.timeout_seconds`)

The runner applies a three-second default budget separately to TCP connection,
TLS handshake, waiting for response headers, and reading the response body.
Set `runner.connection.timeout_seconds` or
`SEMAPHORE_RUNNER_CONNECTION_TIMEOUT_SECONDS` to change that budget. Zero,
negative and overflowing values use the default. Request uploads have no overall
deadline, so large task-log batches can complete on slow links. A server that
stalls its reply no longer holds the polling loop indefinitely.

Configured CA verification, redirect rejection, runner authentication and HA
assignment fencing remain enforced independently of these deadlines.

<a id="runner-tags-pro"></a>

### Runner tags

Assign tags to runners, then select required tags and an `all` or `any` match mode in the template. An empty policy selects default runners. See [multi-tag placement](Project-Runner-Placement) for normalization, precedence and task diagnostics.

### Secure registration policy

Select **Secure** as the registration policy when the runner must fail closed.
A secure runner must use a one-time registration token, HTTPS with verified
server identity, Semaphore runner `2.20.0` or newer, security protocol version
`1`, an explicit executor, and a generated runner identity.

The runner generates its Ed25519 identity automatically during one-time
registration. Its private key is stored beside the runner configuration with
file mode `0600`; identity material and credentials are not included in policy
diagnostics.

If the UI reports a non-compliant secure runner, follow the displayed
remediation. Common corrections are removing `skip_tls_verify`, configuring
`server_ca_cert_file` for an internal CA, upgrading the runner, or registering
again with a fresh one-time token. Secure mode never falls back to plaintext or
the standard policy.

<a id="runner-deregistration"></a>

## Runner deregistration

You can remove a runner using the web interface.

![Runner Image](https://github.com/user-attachments/assets/431291eb-8f48-42c1-b56e-87fc8e9ba040)

---

Or unregister runner via CLI:

```
semaphore runner unregister --config /path/to/your/config/file.json
```

<a id="security"></a>

## Security

Runners authenticate to the server with an opaque bearer token
(`X-Runner-Token`), issued at registration. Protect this token like any other
credential — store it in a restricted configuration file or secret manager.

Secure-mode one-time registration also creates a persistent runner identity;
only its public key is sent to Semaphore.

> **Warning**
>
> Use HTTPS for communication between the server and the runner, especially when
> they are not on the same private network. For self-signed or internal CA
> certificates, configure `runner.connection.server_ca_cert_file` on the runner.
> Do not use `runner.connection.skip_tls_verify` in production.
