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

*Available in versions 2.17 and 2.18 only*

BoltDB was deprecated starting from version 2.16, and **support was removed in
version 2.19**. The `--from-boltdb` flag and the `SEMAPHORE_MIGRATE_FROM_BOLTDB`
environment variable no longer exist in 2.19+, and `semaphore setup` refuses to
configure a BoltDB database.

> **Warning**
>
> If you still run on BoltDB, migrate **before** upgrading to 2.19 or later.
> Install Semaphore **2.17 or 2.18**, perform the migration below, and only then
> upgrade to a newer version.

To migrate, first install Semaphore version 2.17 or 2.18, then configure the
target database (SQLite, MySQL, or PostgreSQL) in your `config.json`. After
that, run the following command to import all data from the old BoltDB file
into the new database:

```bash
semaphore migrate --from-boltdb /path/to/boltdb/file --config /path/to/config.json
```

The command reads all projects, templates, inventories, repositories, keys,
users, and task history from BoltDB and writes them into the database specified
in the current Semaphore configuration. The original BoltDB file is not
modified.

Additional arguments (2.17 and 2.18 only):

| Flag | Description |
|------|-------------|
| `--err-log-size <n>` | Maximum number of error lines displayed in the output. |
| `--skip-task-output` | Do not import task outputs. |
| `--merge-existing-users` | Reuse existing users matched by username instead of failing on conflict. |

If you use the Semaphore UI Docker container, you can set the
`SEMAPHORE_MIGRATE_FROM_BOLTDB` environment variable to automatically import the
existing BoltDB database. The import runs only once, on the initial start of the
container. The following historical example requires a verified upstream 2.18 image tag; replace the placeholder before use. The current Semaphore EX image cannot perform this BoltDB import:

```bash
docker run --name semaphore \
  -p 3000:3000 \
  -e SEMAPHORE_DB_DIALECT=sqlite \
  -e SEMAPHORE_ADMIN=admin \
  -e SEMAPHORE_ADMIN_PASSWORD=changeme \
  -e SEMAPHORE_ADMIN_NAME="Admin" \
  -e SEMAPHORE_MIGRATE_FROM_BOLTDB=/var/lib/semaphore/database.boltdb \
  -e SEMAPHORE_ADMIN_EMAIL=admin@localhost \
  -v semaphore_data:/var/lib/semaphore \
  -d 'semaphoreui/semaphore:<verified-2.18-image-tag>'
```

<a id="troubleshooting"></a>

## Troubleshooting

- Do not retry a failed migration blindly. Preserve the database and logs, identify the failed version, and determine whether its transaction committed before choosing forward recovery or backup restoration.
- If a migration fails, check the logs for details and make sure the CLI binary
  is the same version as the Semaphore server.
- Make sure the CLI uses the same configuration file (and therefore the same
  database) as the server. See
  [How the configuration file is found](CLI-Guide#how-the-configuration-file-is-found).
Maintainers can find the cross-dialect test contract, staged-change rules, and recovery classifications in the [Migration Policy](Migration-Policy).
