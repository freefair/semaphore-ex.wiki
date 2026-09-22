<a id="database-migrations"></a>

The `semaphore migrate` command updates or rolls back the Semaphore database
schema to match a given Semaphore version. Use it for upgrades and downgrades.

```bash
semaphore migrate --help
```

> **Info**
>
> You rarely need to run `migrate` by hand. `semaphore server`, `semaphore setup`,
> and every other CLI command that touches the database apply pending migrations
> automatically before they run. `migrate` is for applying migrations without
> starting the server, or for rolling back.

> **Warning**
>
> Always back up your database before applying or rolling back migrations.

Before migrating a non-ephemeral database, create a database-native, transactionally consistent backup and verify that it can be restored into a separate database. Record both the application version and the current entry in the `migrations` table. Ensure the target has enough free storage for rewritten tables and new indexes, and quiesce writes when the release notes require it.

<a id="applying-migrations"></a>

## Applying migrations

Apply all pending migrations and bring the database up to date:

```bash
semaphore migrate --config /path/to/config.json
```

Apply migrations only up to a specific version:

```bash
semaphore migrate --apply-to 2.15.1
```

<a id="rolling-back-migrations"></a>

## Rolling back migrations

Review every undo migration in the requested range before proceeding. An undo may drop tables or columns created after the target version, including data written after the upgrade. A runtime capability downgrade is not a schema rollback.

To undo migrations and roll back your database schema to a previous version:

```bash
semaphore migrate --undo-to 2.13
```

Use the Semaphore version you are downgrading to. The binary you run `migrate`
with must know about every migration being undone, so run it with the **newer**
binary before installing the older one.

If a release marks a transformation as irreversible, restore the pre-migration backup instead of using `--undo-to`. Restart the application only with a binary compatible with the restored migration version.

<a id="options"></a>

## Options

| Flag | Description |
|------|-------------|
| `--apply-to <version>` | Apply migrations up to and including this version (e.g. `2.15` or `2.14.4`). |
| `--undo-to <version>` | Roll back migrations down to this version. |

`--apply-to` and `--undo-to` are mutually exclusive; passing both is an error.
Without either flag, all pending migrations are applied.

On completion the command prints the database connection it used.

> **Note**
>
> `semaphore migrate` still accepts `--err-log-size`, `--skip-task-output`, and
> `--merge-existing-users` for backward compatibility, but in 2.19 and later they
> have no effect. They belonged to the BoltDB import described below.

<a id="migration-from-boltdb-to-sqlitemysqlpostgresql"></a>

## Migration from BoltDB to SQLite/MySQL/PostgreSQL

Semaphore EX supports SQLite, MySQL/MariaDB and PostgreSQL; it cannot open BoltDB databases or import them through a `--from-boltdb` command.
The container wrapper still recognizes a legacy `SEMAPHORE_MIGRATE_FROM_BOLTDB` setting, but its import command is not supported by the current EX binary.
Do not enable that setting as an EX migration procedure.

If your source installation uses BoltDB, retain its working binary, configuration, encryption keys and a verified database backup.
Convert the database to a supported SQL engine using a migration procedure compatible with that source installation before planning an EX upgrade.
Review the converted data in an isolated environment and follow [Upgrading](Upgrading); the current EX migration command only handles the SQL schema.

<a id="troubleshooting"></a>

## Troubleshooting

- Do not retry a failed migration blindly. Preserve the database and logs, identify the failed version, and determine whether its transaction committed before choosing forward recovery or backup restoration.
- If a migration fails, check the logs for details and make sure the CLI binary
  is the same version as the Semaphore server.
- Make sure the CLI uses the same configuration file (and therefore the same
  database) as the server. See
  [How the configuration file is found](CLI-Guide#how-the-configuration-file-is-found).
Maintainers can find the cross-dialect test contract, staged-change rules, and recovery classifications in the [Migration Policy](Migration-Policy).
