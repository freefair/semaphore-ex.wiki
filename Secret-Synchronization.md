<a id="syncing-secrets-from-remote-storages"></a>

Semaphore EX supports **outbound managed synchronization: Semaphore → Vault/OpenBao**.
It writes selected local keys to explicit KV v2 fields.
It does not provide a remote-to-local import, folder discovery, or a local mirror of Vault/OpenBao.
For reading remote values during tasks, use [runtime secret references](Runtime-Secrets).

<a id="key-concepts"></a>

## Key concepts

| Mode | Source of the value | When it is read or written |
|---|---|---|
| Read-only runtime resolution | Vault/OpenBao | One field is read while preparing a task that uses its reference |
| Outbound managed synchronization | An explicitly selected local Semaphore key | A manual or scheduled operation writes its selected remote target |

New providers default to read-only runtime resolution.
Only Vault and OpenBao are implemented providers; AWS Secrets Manager, Azure Key Vault and Devolutions Server are not enabled by this feature.

<a id="how-a-sync-path-works"></a>

## Configure outbound mappings

1. Create the local key in the project's **Key Store**. Supported types are plain string, login/password and SSH.
2. Edit the Vault/OpenBao storage and choose **Outbound managed synchronization**.
3. Add one mapping per target: **Semaphore key**, **KV v2 mount**, **Remote path**, and **Remote field**.
4. Save, then run a manual synchronization and inspect its result before enabling a schedule.

Only local shared keys are eligible; a key already backed by an environment variable, file or external provider is not an outbound source.
Login/password and SSH keys are serialized to their credential JSON representation inside the selected string field.
Mappings are explicit; prefix/separator-based subtree import is not implemented.

<a id="running-a-sync"></a>

## Run and inspect synchronization

Use the storage's **Sync now** action for a manual operation.
Enable **Automatic synchronization enabled** and set a positive interval in minutes for scheduled operations.
The history records changed, skipped, conflicting and failed mappings without returning their secret values.
Read-only configurations are not scheduled.

<a id="what-syncing-does-to-your-keys"></a>

## Remote changes and conflicts

Synchronization updates only the mapped fields and uses KV v2 compare-and-set to avoid overwriting a concurrent remote change.
It records the remote version and a content fingerprint after successful writes.
A conflicting remote change produces a conflict result; inspect the history and explicitly resolve it before an overwrite is attempted.
A further remote change produces another conflict.

The local key remains the source. A missing local key is skipped rather than used as a request to delete a remote secret.
Unrelated remote fields are preserved; this is not full-mirror reconciliation.
Changing a provider back to read-only disables automatic writes and clears its managed sync configuration.

<a id="two-scopes-shared-keys-and-environment-variables"></a>

## Variable Groups and runtime references

Variable Groups use individual runtime references for secrets needed by a task.
They do not import remote folders or receive copies from outbound synchronization.
See [Variable Groups](Variable-Groups#runtime-secret-references).

<a id="notes-and-limitations"></a>

## Permissions and operation details

Provider configuration and synchronization require the corresponding project permissions and enabled runtime-secret capability.
The provider credential needs read and patch permissions on the configured KV v2 targets.
Operations have idempotent request IDs, durable history and leases for coordinated execution across nodes.
See [Runtime secrets](Runtime-Secrets#managed-outbound-synchronization) for API examples, explicit conflict resolution and the operation-history schema.
