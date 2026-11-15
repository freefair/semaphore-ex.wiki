<a id="adr-0064-browse-secret-stores"></a>

## Status

Accepted

## Context

Referencing a secret in Infisical, Vault or OpenBao required typing identifiers that only the store knows: Infisical project IDs, environment slugs and folder paths, Vault mounts, paths and field names. Forms echoed those identifiers back, for example scope hints listing project UUIDs. Global connections existed only for Infisical; Vault and OpenBao could be configured globally only in the configuration file, with the credential in an environment variable. A project Infisical storage could route SSH but not supply key values.

## Decision

**Browse instead of type.** A connection is tested and listed one level at a time: Infisical projects with their environments, folders and secret keys; Vault/OpenBao KV v2 mounts, folders, secrets and field names. A shared picker shows names, keeps the chosen path as a breadcrumb, searches the open folder and falls back to manual entry when the identity may read but not list.

**Names and identifiers only.** Infisical secret listings ask for `viewSecretValue=false` and decode no value field. Vault/OpenBao have no value-free way to list field names, so the server reads the secret, keeps the names of text fields and discards the values. Errors carry a message that says what to do, never provider text.

**Who may browse what.**
- Administrators test and browse connections they edit, before saving, without scope limits.
- Global credential forms browse a connection only inside its scopes, for administrators too, because a reference outside the scopes could not be resolved.
- Project storages are browsed by members who may create or update keys and tested by members who may update keys.

**Global Vault and OpenBao in the database.** Global connections are Infisical, Vault or OpenBao, with the same parameter rules as project storages, an allow-list of parameters, a credential kept as an access key without project, and scopes of mount and folder. Global credentials reference them by `storage-<id>`; providers from the configuration file keep working and are listed read-only.

**Credentials stay with their target.** A stored credential is reused for an edit or a test only while the address, CA certificate, namespace, authentication method and mount, client ID and organization are unchanged and remote runners are not newly allowed. Each revision of a saved connection has its own token cache; drafts never use a cache.

**Credential sources and trust.** A global connection may read its credential from an environment variable or a file of the server, except variables starting with `SEMAPHORE_`, which hold the server's own settings. Creating, editing and testing global connections is limited to administrators, who can already run tasks on the server and read its environment; the prefix rule is defence in depth, not an allow-list. Delegating connection management to non-administrators would require an operator-configured allow-list of credential sources first.

**Project Infisical as value source.** A Key Store key can reference a secret of a project Infisical storage whose **Supply Key Store values** option is on. The option is off by default, so a machine identity set up for SSH routing does not expose its secrets to everyone who may create keys. The reference reuses the runtime secret reference: mount is the project ID, path the environment slug optionally followed by a folder, field the secret name.

## Alternatives

- **A free-text field with autocomplete only:** keeps typing as the main path and does not show where a secret lives.
- **A recursive tree of a whole store loaded at once:** costs a request per folder, exceeds response limits for large stores and lists far more than one reference needs.
- **Field names from Vault metadata:** custom metadata does not list secret fields.
- **Mixing values into the listing for previews:** shows secrets to people who only pick references.
- **A new access key column for the Infisical environment:** a migration for information the existing path can carry unambiguously.

## Consequences

Identities used for browsing need list permissions, which read-only identities may lack; manual entry remains for them. Field-name listing reads the secret, so it is limited to people who may create references and leaves the store's read audit entry. DVLS, AWS Secrets Manager and Azure Key Vault storages are not browsable yet. Infisical secret names starting with `_` cannot be referenced from keys. PAM accounts cannot be listed through Infisical's public API, so SSH routes still take an account path.
