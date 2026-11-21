<a id="global-secret-storages"></a>

A global secret storage is a connection to Infisical, HashiCorp Vault or OpenBao that an administrator configures once for the whole server instead of per project.

- **Secret source for [global credentials](Global-Credential-Grants):** a global credential reads one secret through the connection when a task starts.
- **Direct secret reads for projects:** projects you select pick secrets of the connection themselves, inside the scopes you give each project, without one global credential per secret. See [Projects that read secrets directly](#projects-that-read-secrets-directly).
- **SSH routing through [Infisical PAM](Infisical-PAM)** (Infisical only): the connection's SSH host routes apply to the tasks of the projects you select.

Project storages under **Key Store → Storages** keep working; tasks use both.

## Prepare the store

**Infisical:** create a machine identity with universal auth, note its client ID and create a client secret. Make the identity a member of the projects global credentials will read from; for SSH routing grant it the Connector role on the PAM accounts as described in [Infisical PAM](Infisical-PAM#prepare-infisical).

**Vault or OpenBao:** create a token, an AppRole or a Kubernetes role whose policy allows `read` on the KV v2 secrets global credentials will use and, for browsing, `list` on their metadata paths and `read` on `sys/internal/ui/mounts`. `auth/token/lookup-self` must be allowed for the connection test; the `default` policy allows it.

## Configure the connection

Open **Administration → Global secret storages** and choose **Add connection**. Only administrators see this page.

1. Choose the type: **Infisical**, **Vault** or **OpenBao**. The type cannot change later.
2. Enter a name and the address, for example `https://app.infisical.com` or `https://vault.example.com:8200`.
3. Enter the credentials:
   - Infisical: machine identity client ID and client secret, optional sub-organization slug, PAM session duration and CA certificate.
   - Vault/OpenBao: optional namespace, CA certificate and request timeout, the authentication method (token, AppRole with role ID, Kubernetes with role) and its token, secret ID or JWT.

   A credential is stored encrypted in the database or read from an environment variable or a file of the Semaphore server, as for project storages. Variables starting with `SEMAPHORE_` are refused, because they hold the server's own settings such as its encryption keys. The credential is write-only: the page never shows it again.
4. Choose **Test connection**. The result appears next to the button: who the connection acts as (the Infisical organization, the Vault token's display name and policies) or what to fix. The test works before the connection is saved.
5. Under **Where global credentials may read**, choose **Add scope** and pick a location from the connection: an Infisical project, environment and folder, or a Vault/OpenBao mount and folder. Scopes are shown with their names. A connection without a scope cannot serve global credentials; an Infisical connection then serves SSH routes only.
6. Optionally, under **Projects that read secrets directly**, add projects and choose for each the scopes it may read, see [below](#projects-that-read-secrets-directly).
7. Infisical only: add SSH host routes, select the projects that use them and decide whether remote runners may receive the identity, see [SSH routes](#ssh-routes).

When editing, leave the credential empty to keep the stored one. Changing the address, CA certificate, namespace, authentication method or mount, client ID or organization, or allowing remote runners requires entering the credential again, so a stored credential never follows a connection to a new place. Two administrators editing the same connection cannot overwrite each other: the second save fails with a conflict and asks to reload.

Each row of the list has a test button that tests the saved connection. Vault and OpenBao providers from the [configuration file](Global-Credential-Grants#global-vault-and-openbao-providers) appear in the list as *configuration file* and are managed there.

Scopes bound what global credentials can read through the connection, however broad the identity's own access is: a reference is resolved only when it lies inside one scope. A scope folder admits that folder and everything below it.

## Read secrets in tasks

1. Open **Administration → Global credentials** and add a credential with **External reference** as material.
2. Choose the connection as source. The form lists what lies inside the connection's scopes: pick the Infisical project, environment, folder and secret, or the Vault/OpenBao mount, folder, secret and field. Above a scope folder only the way to it is shown. Vault/OpenBao credentials pin the secret's version; picking a field fills in the current one. When the identity may read but not list, choose **Enter by hand** and type the location.
3. Grant the credential to a project with **Reference** and **Consume**.
4. In the project, reference the credential from a [Variable Group](Variable-Groups#global-credentials) as an extra variable or an environment variable.

At task start the server reads the secret with the connection's credential and passes it to the task. The value is never stored in Semaphore, and the credential's usage history records the version that was used.

<a id="projects-that-read-secrets-directly"></a>

## Projects that read secrets directly

A connection can let projects read its secrets without a global credential for every secret.

1. Edit the connection. Add at least one scope under **Where global credentials may read** first.
2. Under **Projects that read secrets directly**, choose **Add project**, pick the project and choose the scopes it may read. A project only reads inside the scopes chosen for it, and only while the connection's own scopes still contain them.
3. Turn on **Schedules, integrations and Key Store** for a project when its schedules and integrations, and its Key Store keys, may read the secrets too. It is off by default.

In the project, people who may list and consume granted credentials then pick a secret of the connection:

- in a [Variable Group](Variable-Groups#global-credentials-and-secrets), as an extra variable or an environment variable;
- as a [Key Store](Key-Store#global-secret-storages) key value.

At task start the person who started the task must be allowed to run the template and to consume granted credentials; a schedule or integration reads as the user who answers for it. Key Store keys are read without knowing who started the task and therefore need **Schedules, integrations and Key Store**. Removing a project, narrowing its scopes or the connection's scopes blocks the tasks and keys that read outside them at their next use. See [ADR 0065](ADR-0065-Direct-Project-Secret-Reads).

## SSH routes

Routes of a global Infisical connection behave like routes of a project Infisical storage, see [Infisical PAM](Infisical-PAM).
A host that is routed by two storages, global or project, fails the task while it is prepared.

The machine identity of a global connection can serve several projects. It therefore reaches a remote runner only when **Allow remote runners** is on; otherwise a task that needs the connection's routes runs on the server or fails its dispatch with the reason in the task log. Turn it on only when every runner that runs tasks of the selected projects may hold the identity.
The execution review lists a global connection as `Global Infisical storage: <name>` with its routes.

## Deleting a connection

Deleting a connection removes its credential and its project grants. Global credentials, Variable Group references and Key Store keys that read from it stop resolving and block the tasks that use them; its SSH routes no longer apply.

## API

| Method and path | Purpose |
|---|---|
| `GET /api/global-secret-storages` | List connections (administrators) |
| `POST /api/global-secret-storages` | Create a connection |
| `GET`, `PUT`, `DELETE /api/global-secret-storages/{id}` | Read, update (with `revision`), delete |
| `POST /api/global-secret-storages/{id}/test` | Test a saved connection |
| `POST /api/global-secret-storage-drafts/test` | Test a connection as entered, before saving |
| `POST /api/global-secret-storage-drafts/browse` | List one level of a connection being edited |
| `GET /api/global-credential-providers` | Value-free list of sources for the global credential form, with type, source and scopes |
| `GET /api/global-credential-providers/{provider_id}/browse` | List one level of a connection inside its scopes |
| `GET /api/project/{project_id}/global-secret-sources` | Connections that grant the project direct reads, with the project's scopes |
| `GET /api/project/{project_id}/global-secret-sources/{provider_id}/browse` | List one level of a connection inside the project's scopes |

A connection's `secret_projects` field lists the projects that read directly, each with `project_id`, `scopes` and `unattended`.

Listings carry names and identifiers, never values. See [ADR 0063](ADR-0063-Global-Secrets-For-Tasks), [ADR 0064](ADR-0064-Browse-Secret-Stores) and [ADR 0065](ADR-0065-Direct-Project-Secret-Reads).
