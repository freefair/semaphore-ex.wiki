<a id="hashicorp-vault-secret-storage"></a>

Semaphore EX uses HashiCorp Vault as a **runtime secret provider** for KV v2.
Semaphore stores a reference to one named field and reads its value when preparing a task that needs it.
It does not import a remote folder into the Key Store or retain resolved KV values as local secret copies.
An optional, separate [outbound synchronization](Secret-Synchronization) writes explicitly selected local Semaphore keys to HashiCorp Vault.

<a id="how-to-use"></a>

## Configure the provider

1. Open **Key Store → Storages** in the project and create a storage of type **HashiCorp Vault**.
2. Set the server URL, KV v2 mount and optional namespace. Use HTTPS outside local loopback testing; configure a private CA when needed.
3. Select token, AppRole or Kubernetes authentication, then choose its credential source:
   **Store in DB** stores the entered value through access-key encryption; **From ENV** stores an environment-variable name; **From File** stores an
   absolute file path inside Semaphore's configured secrets directory. Storage reads
   never return the resolved value.
4. Keep **Read-only runtime resolution (recommended)** selected unless you explicitly need outbound writes.
5. Save and use **Test connection**. A successful token self-lookup confirms authentication; a task still needs read permission on its actual secret path.

The default mount is `secret`. AppRole additionally needs a role ID and secret ID; Kubernetes authentication needs a role and service-account JWT.
See [authentication and provider settings](Runtime-Secrets#authentication) for API fields and token renewal behavior.

## Reference a secret

Create or edit a key, choose the configured provider, and enter:

| Field | Meaning |
|---|---|
| Storage | The provider configured in this project |
| Mount | KV v2 engine mount, for example `secret` |
| Path | Relative secret path, for example `applications/deploy` |
| Field | One string-valued field, for example `token` |
| Version | Optional KV v2 version; zero or omitted uses the latest |

Do not enter the secret value alongside a provider reference.
For a plain secret use a string-valued field; SSH and login/password credentials use the corresponding JSON credential representation inside that field, as described in [Environment and file secrets](Environment-and-File-Secrets).
The reference is stored; the task resolves the value through the normal credential preparation path.
A missing field, permission failure or provider outage prevents tasks that need that reference from proceeding.
There is no fallback to a synchronized local copy.

<a id="variable-groups"></a>

## Variable Groups

A [Variable Group](Variable-Groups#runtime-secret-references) can contain individual provider-backed secret references configured through the environment API with the same mount/path/field/version coordinates.
The published Variable Group UI does not expose these per-secret provider controls. Configure each reference explicitly through the API; selecting a remote folder does not import its contents.

<a id="syncing-secrets"></a>

## Optional outbound synchronization

Choose **Outbound managed synchronization** only to write local Semaphore keys into selected remote fields.
Runtime references continue to resolve from HashiCorp Vault; enabling this mode does not cache their values.
Follow [Secret synchronization](Secret-Synchronization) for mappings, conflicts and history.

## API and implementation details

Use storage type `vault` with `POST /api/project/{project_id}/secret_storages`.
See [Runtime secrets](Runtime-Secrets) for complete configuration, reference payloads, lifecycle controls and error categories.

<a id="hashicorp-vault-agent"></a>

## HashiCorp Vault Agent

Vault Agent can authenticate and renew a token, then write it to a sink file.
Select **From File** for the storage credential and enter the sink's absolute path.
The file must be inside Semaphore's configured secrets directory (`dirs.secrets` or
`SEMAPHORE_SECRETS_PATH`; the default is `/tmp/semaphore`). The agent's
authentication settings and file permissions are managed outside Semaphore.
