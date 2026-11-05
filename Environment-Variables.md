<a id="environment-variables"></a>

Only variables listed in the [parameter reference](Configuration-Reference) have automatic configuration bindings.
The [additional schemas](Configuration-Schemas) document native special variables and Docker wrapper inputs separately.
There is no automatic environment variable for an arbitrary dotted configuration key.

## Value formats and precedence

- Strings are passed literally. An explicitly present empty string overrides the file before defaults are applied.
- Integers are decimal values; malformed values fail parsing.
- Boolean environment values are true for `1`, `true` or `yes` (case-insensitive words); all other strings become false. Prefer `true` and `false`.
- Arrays and objects must be JSON, not YAML or comma-separated lists unless the parameter explicitly says otherwise.
- A whole object, such as `SEMAPHORE_RUNNER_EXECUTOR`, replaces that file object; individual tagged child variables are applied afterward.
- Defaults can replace scalar zero values after environment loading; see [loading order](Configuration-File#loading-order).

```bash
SEMAPHORE_PORT=3000 SEMAPHORE_MAX_PARALLEL_TASKS=4 \
  semaphore server --config ./config.yaml
```

Put secrets into the environment through your service manager or secret store.
The binary removes variables marked sensitive from its own environment after reading them.
This does not imply arbitrary keys inside a JSON map are automatically removed or safe to forward.

<a id="application-environment-for-apps-ansible-terraform-etc"></a>

## Application environment for apps (Ansible, Terraform, etc.)

Semaphore can pass environment variables to application processes (Ansible, Terraform/OpenTofu, Python, PowerShell, etc.). There are two related options:

- `env_vars` / `SEMAPHORE_ENV_VARS`: static key-value pairs that will be set for app processes.
- `forwarded_env_vars` / `SEMAPHORE_FORWARDED_ENV_VARS`: a list of variable names the server will forward from its own process environment.

Example configuration file:

```json
{
  "env_vars": {
    "HTTP_PROXY": "http://proxy.internal:3128",
    "ANSIBLE_STDOUT_CALLBACK": "yaml"
  },
  "forwarded_env_vars": [
    "AWS_ACCESS_KEY_ID",
    "AWS_SECRET_ACCESS_KEY",
    "GOOGLE_APPLICATION_CREDENTIALS"
  ]
}
```

Equivalent with environment variables:

```bash
export SEMAPHORE_ENV_VARS='{"HTTP_PROXY":"http://proxy.internal:3128","ANSIBLE_STDOUT_CALLBACK":"yaml"}'
export SEMAPHORE_FORWARDED_ENV_VARS='["AWS_ACCESS_KEY_ID","AWS_SECRET_ACCESS_KEY","GOOGLE_APPLICATION_CREDENTIALS"]'
```

Notes:
- Forwarding is explicit: only variables listed in `forwarded_env_vars` are inherited by app processes.
- Secrets should be provided securely (for example via Docker/Kubernetes secrets) and then forwarded using `forwarded_env_vars`.
- The same list supplies the child Git processes used for repository operations.

### Corporate proxies

A proxy configured only in the Semaphore EX service environment is not automatically forwarded to child Git or task processes.
List the necessary names explicitly, including the bypass list for internal Git hosts:

```yaml
forwarded_env_vars:
  - HTTP_PROXY
  - HTTPS_PROXY
  - NO_PROXY
```

Include lowercase names when those are the names used by your environment.
For a TLS-intercepting proxy, forward the relevant CA bundle setting, such as `GIT_SSL_CAINFO` or `SSL_CERT_FILE`, instead of disabling certificate verification.
This applies to package, Docker, and runner deployments alike.

---

<a id="runner-executor-configuration"></a>

## Runner executor configuration

For runner deployments, the entire executor block can be set as a single JSON environment variable instead of individual keys:

```bash
export SEMAPHORE_RUNNER_EXECUTOR='{"type":"docker","docker":{"image":"registry.example.com/automation/job:approved"}}'
```

This is equivalent to setting `runner.executor.type` and nested `runner.executor.docker.*` fields in the configuration file. See [Configuration options](Configuration) for all runner executor settings.

---

<a id="secret-environment-variables-in-variable-groups"></a>

## Secret environment variables in Variable Groups

In addition to global environment variables, you can define per-project secrets in Variable Groups. Secret keys are masked in the UI and logs. See `User Guide → Variable Groups` for usage and Terraform integration with `TF_VAR_*` variables.

## Task and workflow identity

Semaphore EX supplies these variables to task commands for every app, including Ansible and Terraform:

| Variable | Value |
|---|---|
| `SEMAPHORE_PROJECT_ID` | The project that owns the task. |
| `SEMAPHORE_TASK_ID` | The current task ID. |
| `SEMAPHORE_WORKFLOW_RUN_ID` | The workflow run ID, when the task belongs to a workflow. |
| `SEMAPHORE_WORKFLOW_ID` | The workflow template ID resolved from that run. |
| `SEMAPHORE_WORKFLOW_VERSION` | The version recorded on the workflow run, when present. |
| `SEMAPHORE_WORKFLOW_URL` | The run page URL, when workflow identity and `web_host` are available. |

The same identity accompanies local and remote execution and the protected Docker/Kubernetes task bundle. Cross-project template execution retains the consuming task's project and workflow identity. These values identify the task; they do not grant API access or replace permission checks. The process preparing execution uses its configured `web_host` to build the run URL; remote runners therefore also need a usable `web_host` when their task commands require this variable.
