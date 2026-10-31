<a id="command-reference"></a>

Every command, subcommand and flag the `semaphore` binary accepts, in the order
`semaphore help` walks the tree. Use it to confirm a flag name or a default; the
pages next to it explain what the commands are for.

Every command reads the same configuration as the server, so point it at the right
configuration file with `--config` when you run more than one instance on a host.
See [CLI](CLI-Guide) for the lookup order.

## Global flags

These are accepted by every command.

| Flag | Type | Default | Description |
|---|---|---|---|
| `--config` | string | — | Configuration file path |
| `--debug-filter` | string | — | Debug component filter, e.g. 'runner,task_*' or '*,-db' |
| `--log-level` | string | — | Log level: DEBUG, INFO, WARN, ERROR, FATAL, PANIC |
| `--no-config` | bool | — | Don't use configuration file |

## `semaphore client`

Manage a running server over its REST API with an API token. The subcommands,
connection settings and exit codes are described in [CLI: Client](CLI-Client);
`semaphore client <command> --help` lists every flag.

## `semaphore migrate`

Execute migrations

```bash
semaphore migrate
```

| Flag | Type | Default | Description |
|---|---|---|---|
| `--apply-to` | string | — | Apply to specific version |
| `--err-log-size` | int | `0` | Error log size |
| `--merge-existing-users` | bool | — | Reuse existing users matched by username instead of failing on conflict |
| `--skip-task-output` | bool | — | Skip task output importing during migration |
| `--undo-to` | string | — | Undo to specific version |

## `semaphore projects`

Manage projects

```bash
semaphore projects
```

Aliases: `project`.

| Subcommand | Purpose |
|---|---|
| [`semaphore projects export`](#semaphore-projects-export) | Export project backup |
| [`semaphore projects import`](#semaphore-projects-import) | Import project(s) |

## `semaphore projects export`

Export project backup

```bash
semaphore projects export
```

| Flag | Type | Default | Description |
|---|---|---|---|
| `--file` | string | — | Output file path (default: stdout) |
| `--project-id` | int | `0` | Project ID to export |
| `--project-name` | string | — | Project name to export |

## `semaphore projects import`

Import project(s)

```bash
semaphore projects import
```

| Flag | Type | Default | Description |
|---|---|---|---|
| `--dir` | string | — | Directory path with project backups to import |
| `--file` | string | — | Backup file path to import |
| `--project-name` | string | — | Override project name (only valid with --file) |

## `semaphore runner`

Run in runner mode

```bash
semaphore runner
```

| Subcommand | Purpose |
|---|---|
| [`semaphore runner register`](#semaphore-runner-register) | Register runner on the server |
| [`semaphore runner setup`](#semaphore-runner-setup) | Perform interactive setup |
| [`semaphore runner start`](#semaphore-runner-start) | Run in runner mode |
| [`semaphore runner unregister`](#semaphore-runner-unregister) | Unregister runner from the server |

## `semaphore runner register`

Register runner on the server

```bash
semaphore runner register
```

| Flag | Type | Default | Description |
|---|---|---|---|
| `--enabled` | bool | `true` | Enable or disable the runner on the server |
| `--name` | string | — | Runner name to register with |
| `--project-id` | int | `0` | Project ID for project-level runner (global runner if not provided) |
| `--registration-token-file` | string | — | Read registration token from a file |
| `--stdin-registration-token` | bool | — | Read registration token from stdin |
| `--tags` | stringSlice | — | Runner tags (comma-separated or repeat the flag) |
| `--webhook` | string | — | Runner webhook URL |

## `semaphore runner setup`

Perform interactive setup

```bash
semaphore runner setup
```

## `semaphore runner start`

Run in runner mode

```bash
semaphore runner start
```

| Flag | Type | Default | Description |
|---|---|---|---|
| `--auto-register` | bool | — | Register new runner if not registered |
| `--register` | bool | — | Alias of --auto-register |

## `semaphore runner unregister`

Unregister runner from the server

```bash
semaphore runner unregister
```

## `semaphore server`

Run in server mode

```bash
semaphore server
```

Aliases: `service`.

## `semaphore setup`

Perform interactive setup

```bash
semaphore setup
```

## `semaphore users`

Manage users

```bash
semaphore users
```

Aliases: `user`.

| Subcommand | Purpose |
|---|---|
| [`semaphore users add`](#semaphore-users-add) | Add new user |
| [`semaphore users change-by-email`](#semaphore-users-change-by-email) | Change user found by email |
| [`semaphore users change-by-login`](#semaphore-users-change-by-login) | Change user found by login |
| [`semaphore users delete`](#semaphore-users-delete) | Remove existing user |
| [`semaphore users get`](#semaphore-users-get) | Show user's data |
| [`semaphore users list`](#semaphore-users-list) | Print all users |
| [`semaphore users token`](#semaphore-users-token) | Manage user API tokens |
| [`semaphore users totp`](#semaphore-users-totp) | Manage TOTP verification |

## `semaphore users add`

Add new user

```bash
semaphore users add
```

| Flag | Type | Default | Description |
|---|---|---|---|
| `--admin` | bool | — | Mark new user as admin |
| `--email` | string | — | New user email |
| `--external` | bool | — | Mark new user as external (LDAP or OIDC user) |
| `--login` | string | — | New user login |
| `--name` | string | — | New user name |
| `--password` | string | — | New user password |

## `semaphore users change-by-email`

Change user found by email

```bash
semaphore users change-by-email
```

| Flag | Type | Default | Description |
|---|---|---|---|
| `--admin` | bool | — | Mark user as admin |
| `--email` | string | — | User's new email |
| `--login` | string | — | User login |
| `--name` | string | — | User's new name |
| `--password` | string | — | User's new password |

## `semaphore users change-by-login`

Change user found by login

```bash
semaphore users change-by-login
```

| Flag | Type | Default | Description |
|---|---|---|---|
| `--admin` | bool | — | Mark user as admin |
| `--email` | string | — | User's new email |
| `--login` | string | — | User login |
| `--name` | string | — | User's new name |
| `--password` | string | — | User's new password |

## `semaphore users delete`

Remove existing user

```bash
semaphore users delete
```

| Flag | Type | Default | Description |
|---|---|---|---|
| `--email` | string | — | Email of the user you want to delete |
| `--login` | string | — | Login of the user you want to delete |

## `semaphore users get`

Show user's data

```bash
semaphore users get
```

| Flag | Type | Default | Description |
|---|---|---|---|
| `--email` | string | — | Email of the user you want to see |
| `--login` | string | — | Login of the user you want to see |

## `semaphore users list`

Print all users

```bash
semaphore users list
```

## `semaphore users token`

Manage user API tokens

```bash
semaphore users token
```

| Subcommand | Purpose |
|---|---|
| [`semaphore users token create`](#semaphore-users-token-create) | Create new API token |
| [`semaphore users token list`](#semaphore-users-token-list) | List user API tokens |

## `semaphore users token create`

Create new API token

```bash
semaphore users token create
```

| Flag | Type | Default | Description |
|---|---|---|---|
| `--login` | string | — | Login of the token owner |
| `--name` | string | — | Token name |
| `--ttl` | string | — | Token lifetime (e.g. 1h, 30m, 24h). Token never expires if omitted |

## `semaphore users token list`

List user API tokens

```bash
semaphore users token list
```

| Flag | Type | Default | Description |
|---|---|---|---|
| `--login` | string | — | Login of the token owner |

## `semaphore users totp`

Manage TOTP verification

```bash
semaphore users totp
```

| Subcommand | Purpose |
|---|---|
| [`semaphore users totp disable`](#semaphore-users-totp-disable) | Locally reset TOTP verification and revoke all sessions |

## `semaphore users totp disable`

Locally reset TOTP verification and revoke all sessions

```bash
semaphore users totp disable
```

| Flag | Type | Default | Description |
|---|---|---|---|
| `--login` | string | — | User login |

## `semaphore vaults`

Manage access keys and other secrets

```bash
semaphore vaults
```

Aliases: `vault`.

| Subcommand | Purpose |
|---|---|
| [`semaphore vaults check`](#semaphore-vaults-check) | Report which key id encrypts each stored secret |
| [`semaphore vaults rekey`](#semaphore-vaults-rekey) | Re-encrypt all stored secrets under the active encryption key |

## `semaphore vaults check`

Reports local project Access Key and Terraform state ciphertext counts by key ID, plus the JWT signing-key ID separately.
The `SAFE TO REMOVE` label is not proof that backups or other encrypted feature records no longer need a key.
See [vault commands](CLI-Vaults) for coverage and rotation precautions.

```bash
semaphore vaults check
```

## `semaphore vaults rekey`

Re-encrypts local project Access Key secrets, the JWT signing key and Terraform state ciphertexts using the applicable active keyring.
Select the active stored-secret key with `active.secret_key` or `active.secret_key_file` inside the encryption keys file; use `active.option_key` or `active.option_key_file` for a separate option keyring.
The `--backup` and `--rollback` files cover project Access Key ciphertexts only.
See [vault commands](CLI-Vaults) for the complete procedure.

```bash
semaphore vaults rekey
```

| Flag | Type | Default | Description |
|---|---|---|---|
| `--backup` | string | — | Write a backup of current access key ciphertexts to this file before re-encrypting |
| `--old-key` | string | — | Explicit old encryption key (legacy single-key migration; not needed when the old key is configured as a secondary) |
| `--rollback` | string | — | Restore access key ciphertexts from a backup file instead of re-encrypting |

## `semaphore version`

Print the version of Semaphore

```bash
semaphore version
```
