<a id="runners"></a>

The `semaphore runner` command runs Semaphore in **runner mode** and manages a
runner's registration with the server. A runner executes tasks on a separate
machine from the Semaphore server.

```bash
semaphore runner --help
```

> **Tip**
>
> For how runners work and how to configure the server side, see the
> [Runners](Runners) guide.

Running `semaphore runner` with no subcommand just prints help. It has the
following subcommands:

| Command | Purpose |
|---------|---------|
| [`runner setup`](#interactive-setup-runner-setup) | Interactively create a runner configuration file (and register if a token is provided). |
| [`runner register`](#registering-a-runner-runner-register) | Register the runner on the server using a registration token. |
| [`runner start`](#starting-a-runner-runner-start) | Run in runner mode and start accepting tasks. |
| [`runner unregister`](#unregistering-a-runner-runner-unregister) | Remove the runner's registration from the server. |

All subcommands accept the global `--config <path>` flag to point at the runner
configuration file (and `--no-config` to run from environment variables only).

<a id="interactive-setup-runner-setup"></a>

## Interactive setup (`runner setup`)

Walks through an interactive setup, writes a runner configuration file, and, if
a registration token is available (entered during the prompts or set via
`SEMAPHORE_RUNNER_REGISTRATION_TOKEN`), registers the runner with the server
immediately.

```bash
semaphore runner setup --config /path/to/config.runner.json
```

Pass `--config <path>` to choose where the configuration file is written.
Without it, setup asks for an output directory (default: the current
directory) and writes `config.runner.json` there.

On completion it prints the commands to launch the runner, for example:

```bash
# Run in the foreground:
./semaphore runner start --config /path/to/config.runner.json

# For persistent operation, run the same command through your service manager.
```

You can edit the generated configuration file by hand afterward instead of
re-running setup.

<a id="runner-configuration-options"></a>

### Runner configuration options

Fields in the `runner` block of the configuration file:

| Field | Env variable | Description |
|-------|--------------|-------------|
| `token` / `token_file` | `SEMAPHORE_RUNNER_TOKEN` / `SEMAPHORE_RUNNER_TOKEN_FILE` | Runner authentication token (issued at registration). |
| — | `SEMAPHORE_RUNNER_REGISTRATION_TOKEN` | Registration token. Environment variable only; it is never written to the file. |
| `registration_token_file` | `SEMAPHORE_RUNNER_REGISTRATION_TOKEN_FILE` | Path to a file containing the registration token. |
| `name` | `SEMAPHORE_RUNNER_NAME` | Runner name shown on the server. |
| `tags` | `SEMAPHORE_RUNNER_TAGS` | JSON array of tags for project runner routing. |
| `webhook` | `SEMAPHORE_RUNNER_WEBHOOK` | URL the server calls when a task is queued for this runner. |
| `enabled` | `SEMAPHORE_RUNNER_ENABLED` | Whether the runner accepts tasks. |
| `project_id` | `SEMAPHORE_RUNNER_PROJECT_ID` | Project ID for a project-level runner. Omit for a global runner. |
| `check_interval_seconds` | `SEMAPHORE_RUNNER_CHECK_INTERVAL_SECONDS` | Poll interval in seconds. Default: 5. |
| `connection.timeout_seconds` | `SEMAPHORE_RUNNER_CONNECTION_TIMEOUT_SECONDS` | Separate connection, TLS handshake, response-header and response-body budgets in seconds. Default: 3. |
| `max_parallel_tasks` | `SEMAPHORE_RUNNER_MAX_PARALLEL_TASKS` | Maximum concurrent tasks. Default: 9999. |
| `one_off` | `SEMAPHORE_RUNNER_ONE_OFF` | Exit after processing one job. Useful for runners started on demand by a webhook. |

See [Runners](Runners) for setup details and
[Configuration](Configuration) for the full option list.

<a id="registering-a-runner-runner-register"></a>

## Registering a runner (`runner register`)

Registers the runner on the server and stores the issued authentication token in the configured `token_file`, or in the configuration file when no token file is selected.
Use a one-time token issued by the runner UI/API for the project-bound registration flow.
The legacy shared-token flow instead uses the server's `runners.registration_token` (or deprecated `runner_registration_token`).

```bash
# Token read from a file:
semaphore runner register --registration-token-file /path/to/token --config /path/to/config.runner.json

# Token piped from stdin:
echo "$REGISTRATION_TOKEN" | semaphore runner register --stdin-registration-token --config /path/to/config.runner.json

# Token from the environment:
SEMAPHORE_RUNNER_REGISTRATION_TOKEN="$REGISTRATION_TOKEN" semaphore runner register --config /path/to/config.runner.json
```

| Flag | Description |
|------|-------------|
| `--registration-token-file <path>` | Read the registration token from a file. |
| `--stdin-registration-token` | Read the registration token from stdin. |
| `--name <name>` | Runner name to register with. |
| `--tags <tags>` | Runner tags, comma-separated or by repeating the flag (e.g. `--tags a,b` or `--tags a --tags b`). |
| `--webhook <url>` | Runner webhook URL. |
| `--enabled` | Override the configured initial enabled state. Passing --enabled sets true; --enabled=false sets false. Omitting the flag preserves runner.enabled (false when unset). One-time registration follows the server-owned registration lifecycle. |
| `--project-id <id>` | A positive value overrides runner.project_id. Omitted or 0 preserves the configured value; no configured project ID means global scope for shared-token registration. One-time tokens retain their server-owned project binding. |

Only the flags you actually pass are applied; `--name`, `--webhook`, `--tags`,
and `--enabled` overwrite the corresponding values from the configuration file
and environment only when set on the command line.

<a id="where-the-registration-token-comes-from"></a>

### Where the registration token comes from

When registering, Semaphore resolves the registration token from the first
available source, in this order:

1. The `--registration-token-file` flag.
2. The `registration_token_file` setting in the configuration file (or
   `SEMAPHORE_RUNNER_REGISTRATION_TOKEN_FILE`).
3. Standard input, when `--stdin-registration-token` is passed.
4. The `SEMAPHORE_RUNNER_REGISTRATION_TOKEN` environment variable.

A token file that exists but is empty is an error. If no source provides a
token, registration is attempted without one and the server rejects it.

### Secure runner registration

The administrator selects the runner's `standard` or `secure` registration
policy in the runner form before issuing a one-time token. The CLI does not
override that server-owned policy.

For a secure runner, the one-time token starts with `smrs_secure_`. Use an
`https://` `web_host` and either the system trust
store or `runner.connection.server_ca_cert_file`. Do not enable
`runner.connection.skip_tls_verify`. During registration the CLI generates an
Ed25519 identity file beside the configuration with mode `0600`, reports its
runner version, executor and transport trust, and prints the server's redacted
compliance result in the registration output.

If registration is rejected, the response identifies the failed criterion and
the required remediation without including the registration token, runner token,
CA contents, or identity key.

<a id="starting-a-runner-runner-start"></a>

## Starting a runner (`runner start`)

Starts the runner, connects to the server, and begins accepting tasks. This is
the command you run to keep a registered runner online.

```bash
semaphore runner start --config /path/to/config.runner.json
```

| Flag | Description |
|------|-------------|
| `--auto-register` | Register the runner before starting if it is not already registered (i.e. the configuration has no runner token). |
| `--register` | Alias of `--auto-register`. |

With `--auto-register`, if the configuration has no `token`, Semaphore reads the
registration token from `registration_token_file` (or
`SEMAPHORE_RUNNER_REGISTRATION_TOKEN_FILE`) or from
`SEMAPHORE_RUNNER_REGISTRATION_TOKEN`, then retries registration every 5
seconds until it succeeds, reloads the configuration, and starts. This is
convenient for runners that register themselves on first boot, for example in
containers.

`runner start` does not accept `--registration-token-file` or
`--stdin-registration-token`; those flags belong to `runner register` only.

<a id="unregistering-a-runner-runner-unregister"></a>

## Unregistering a runner (`runner unregister`)

Removes the runner's registration from the server, using the runner token from
the configuration file.

```bash
semaphore runner unregister --config /path/to/config.runner.json
```
