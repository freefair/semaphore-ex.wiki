`semaphore client` manages a running Semaphore EX server over its REST API, from a terminal or a script.
It needs a server URL and an API token and talks to the server like any other API client: every request is authorized by the server with the token's user and permissions.
The server-side commands on [the other CLI pages](CLI-Commands) instead work directly on the configuration and database of the host they run on.

## Connecting

Give the server URL and token with flags, with `SEMAPHORE_CLIENT_*` environment variables, or save them once as a named context.
Precedence: flag, then environment, then context, then default.

```bash
# Save a server and its token as the "default" context
echo "$TOKEN" | semaphore client auth login --url https://semaphore.example.com --with-token

# Check URL and token
semaphore client info
semaphore client auth status
```

Contexts are stored in `~/.semaphore/client.yml` with mode `0600`.
A context holds a server URL, its token, an optional default project and TLS settings.
`semaphore client context list|get|set|delete` manages them; `--context <name>` or `SEMAPHORE_CLIENT_CONTEXT` selects one per call.
`auth logout` forgets the token of the current context; `auth token` prints the token in use.

Pass tokens on standard input (`--with-token`) rather than as an argument, so they do not appear in the shell history or the process list.
`--ca-cert` trusts a private certificate authority; `--insecure` skips certificate verification and is meant for tests only.
`--debug` traces HTTP requests to standard error with secrets masked.

## Commands

Commands follow the form `semaphore client <resource> <action> [id|name]`.
Objects are addressed by numeric ID or by name (case-insensitive); a name shared by several objects is an error, use the ID then.
Project-scoped commands take the project with `-p` / `--project` (ID or name) or from the context.

| Resource | Actions |
|---|---|
| `project` | `list`, `get`, `create`, `update`, `delete`, `backup`, `restore`, `member` |
| `template` | `list`, `get`, `create`, `update`, `delete`, `run`, `tasks`, `stop-all` |
| `task` | `list`, `get`, `logs`, `watch`, `wait`, `stop`, `rerun`, `confirm`, `reject` |
| `inventory`, `repository`, `environment`, `view`, `schedule` | `list`, `get`, `create`, `update`, `delete` |
| `key` | `list`, `get`, `create`, `update`, `delete`; secret material is read from files or standard input and never printed |
| `runner` | global runners, or a project's runners with `--project` |
| `user` | users of the server, for administrators |

`environment get` and `list` show only the names of secrets, never their values.
`project restore` lists template permissions of roles the backup does not define, which were not restored; JSON and YAML output include them as `unassigned_roles`.
`project member update` sends the membership revision it read, so a change based on an outdated membership is refused.

```bash
semaphore client template list -p 1 -o json

# Run a template, stream its log, exit with the task result
semaphore client template run deploy -p 1 --follow

# Check mode on two hosts, give up after 30 minutes
semaphore client template run deploy -p 1 --check --limit web1,web2 --var version=1.4.2 --wait --wait-timeout 30m
```

`template run` prints the task ID and returns at once.
`--wait` blocks until the task finishes, `--follow` also streams the log.
Overrides such as `--limit`, `--tags`, `--branch` or `--inventory` apply only when the template allows them; otherwise the server rejects the task.
Interrupting a wait disconnects the client only; the task continues unless `--stop-on-interrupt` is given.
When a task waits for confirmation, an interactive client asks and answers the server; without a terminal it prints the `task confirm` command to run.
`--auto-approve` and `--auto-reject` decide without asking when the template allows it.

## Output and exit codes

Results go to standard output as a table, JSON (`-o json`) or YAML (`-o yaml`); messages and errors go to standard error.
`--fields` selects fields, `--no-headers` drops the table header, `-q` prints only IDs.
Task logs and table cells come from the server and may contain text written by playbooks or remote hosts; the client drops terminal control sequences from them and keeps only colours, and only on a colour terminal.
`--no-input` (also set by `CI`) never prompts and fails instead; `-y` answers confirmations.

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Client or API error |
| 2 | Usage error |
| 3 | The awaited task failed |
| 4 | Authentication failed |
| 5 | Not found, or a name is ambiguous |
| 6 | The awaited task was stopped |
| 124 | Wait timeout |
| 130 | Interrupted |

`semaphore client <command> --help` lists every flag of a command.
