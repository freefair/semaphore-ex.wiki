<a id="global-secret-storages"></a>

A global secret storage is a connection that an administrator configures once for the whole server instead of per project.
The supported type is Infisical. One connection serves two purposes:

- **Secret source for [global credentials](Global-Credential-Grants):** a global credential can read one secret from Infisical when a task starts.
- **SSH routing through [Infisical PAM](Infisical-PAM):** the connection's SSH host routes apply to the tasks of the projects you select.

Project Infisical storages under **Key Store → Storages** keep working; tasks use both.

## Prepare Infisical

1. Create a machine identity with **universal auth** and note its client ID. Create a client secret.
2. Give the identity read access to the secrets that global credentials will reference.
3. For SSH routing, grant it the Connector role on the PAM accounts as described in [Infisical PAM](Infisical-PAM#prepare-infisical).

## Configure the connection

Open **Administration → Global secret storages** and choose **Add Infisical connection**. Only administrators see this page.

| Field | Meaning |
|---|---|
| Name | Shown in the global credential form and in task logs |
| Infisical URL | HTTPS address, for example `https://app.infisical.com` or `https://eu.infisical.com` |
| Machine identity client ID | The universal-auth client ID |
| Machine identity client secret | Stored encrypted in the database, or read from an environment variable or a file of the Semaphore server, as for project storages |
| Sub-organization slug | Optional |
| Custom CA certificate | Optional, for a private CA |
| PAM session duration | For SSH routing, 1m to 24h, default `1h` |
| SSH host routes | Optional; host name and PAM account `folder/account` |
| Secret scopes | The Infisical project ID, environment slug and optional folder global credentials may read from. Without a scope the connection serves SSH routes only |
| Allow remote runners | Off by default. See [SSH routes](#ssh-routes) |
| Projects using the SSH routes | The projects whose tasks apply the routes |

The client secret is write-only: the page never shows it again. Leave it empty when editing to keep the stored secret; entering a new one replaces it.
Two administrators editing the same connection cannot overwrite each other: the second save fails with a conflict and asks to reload.

The connection's provider ID, `storage-<id>`, identifies it in global credential references. It does not change when the connection is renamed.

Secret scopes bound what global credentials can read through the connection, however broad the machine identity's own access is: a reference is resolved only when its project, environment and folder lie inside one scope. A scope folder admits that folder and everything below it. Give the machine identity no more access than the scopes need.

## Read secrets in tasks

1. Open **Administration → Global credentials** and add a credential with **External reference** as material.
2. Choose the connection as source and enter the Infisical project ID, the environment slug (for example `prod`), the folder relative to the root (empty for the root, otherwise for example `apps/web`), the secret name and optionally a version. Version `0` reads the current version at each task start. The form lists the connection's scopes and rejects a reference outside them.
3. Grant the credential to a project with **Reference** and **Consume**.
4. In the project, reference the credential from a [Variable Group](Variable-Groups#global-credentials) as an extra variable or an environment variable.

At task start the server logs in with the machine identity, reads the secret and passes it to the task. The value is never stored in Semaphore, and the credential's usage history records the Infisical version that was used.

## SSH routes

Routes of a global connection behave like routes of a project Infisical storage, see [Infisical PAM](Infisical-PAM).
A host that is routed by two storages, global or project, fails the task while it is prepared.

The machine identity of a global connection can serve several projects. It therefore reaches a remote runner only when **Allow remote runners** is on; otherwise a task that needs the connection's routes runs on the server or fails its dispatch with the reason in the task log. Turn it on only when every runner that runs tasks of the selected projects may hold the identity.
The execution review lists a global connection as `Global Infisical storage: <name>` with its routes.

## Deleting a connection

Deleting a connection removes its client secret. Global credentials that read from it stop resolving and block the tasks that use them; its SSH routes no longer apply.

## API

| Method and path | Purpose |
|---|---|
| `GET /api/global-secret-storages` | List connections (administrators) |
| `POST /api/global-secret-storages` | Create a connection |
| `GET`, `PUT`, `DELETE /api/global-secret-storages/{id}` | Read, update (with `revision`), delete |
| `GET /api/global-credential-providers` | Value-free list of sources for the global credential form, with the scopes of each connection |

See [ADR 0063](ADR-0063-Global-Secrets-For-Tasks).
