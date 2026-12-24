<a id="upgrading"></a>

Upgrade with [Semaphore EX release artifacts](https://github.com/freefair/semaphore-ex/releases), not upstream Semaphore packages.
The Wiki describes published `develop`; a tagged release may predate individual features.
Check the target release notes and [changelog](https://github.com/freefair/semaphore-ex/blob/develop/CHANGELOG.md) before selecting a version.

## Before upgrading

1. Record the server and runner versions and the selected database engine.
2. Back up the database, configuration and encryption keys together. Include secret files, task-produced files outside SQL and any local Terraform state required by your tasks.
3. Verify that the backup can be restored and retain the previous executable/image version.
4. Prevent new tasks and allow active work to finish before replacing a single-node server or runner. For clusters use the [HA operator runbooks](High-Availability#operator-runbooks).
5. Verify the new package/archive against its signed release checksums as described in [Binary installation](Binary-Installation#download-and-verify).

If a server or runner sets `process.user`, `process.uid`, `process.gid`, `process.chroot`, `process.no_new_privs` or process namespaces, migrate those restrictions to the service manager or container runtime before upgrading. Check the corresponding `SEMAPHORE_PROCESS_*` environment variables as well. Startup refuses active legacy restrictions. See [Security](Security#running-untrusted-code--playbooks).

Server startup applies pending migrations. Treat the upgraded database as part of the new version: replacing only the executable with an older binary is not a database rollback.
Restore a matching backup when an older application cannot use the migrated schema.
See [Migration policy](Migration-Policy) and [Encryption keys](Security-Encryption).

<a id="package-manager"></a>

### Package manager

Stop the service, install the new `semaphore-ex` package using [Package installation](Package-Installation), then restart the service with the existing configuration.
Do not rerun initial setup against an existing installation.

<a id="binary"></a>

### Binary

Stop the service, replace the executable with the verified archive's binary, preserve its ownership and permissions, and start it with the existing configuration.
Keep configuration and data outside the extracted release directory.

## Containers

Pin the server and runner images to the selected EX release tag, such as `v2.20.26-ex.2.1.12`.
For an existing Compose deployment:

```bash
docker compose pull
docker compose up -d
docker compose logs semaphore
```

Retain the existing database/configuration volumes and encryption key.
Do not use `down --volumes` as part of an upgrade.
A rolling HA upgrade additionally requires the documented drain/readiness procedure.

## Verify the result

Check startup logs for successful migrations, sign in, and inspect authenticated `GET /api/info` for version and source identity.
Confirm runners reconnect, expected features and roles are available, and an appropriate non-destructive task completes in your environment.
Check external integrations used by that task, including secret providers and notifications.

## Inventory file paths

Inventory file paths must be relative to a repository. Before upgrading from a version that accepted absolute paths, create a local repository pointing to the containing folder, select it in the inventory and use the relative filename. For example, replace `/etc/ansible/hosts` with repository `/etc/ansible` and inventory path `hosts`.

If `dirs.repos` is configured, ensure template and inventory local repositories lie inside it on each server and runner. Validation happens on save and again during local or container preparation. Existing invalid paths fail before task preparation rather than being read. See [Inventory](Inventory#file-path-validation).

Project backups do not transfer global secret-storage key references. Restored keys are empty placeholders and must be bound again by an authorized user.
