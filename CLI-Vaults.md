<a id="vaults"></a>

The `semaphore vault` command manages the encryption of the secrets Semaphore
stores in the database: local project **Access Key secrets**, the **JWT signing key**, and **Terraform state ciphertexts**.
This command is not a complete inventory of every encrypted field added by other features.

```bash
semaphore vault --help
```

> `vault` is an alias for `vaults`.

It has two subcommands:

| Command | Purpose |
|---------|---------|
| [`vault rekey`](#re-encrypting-secrets-vault-rekey) | Re-encrypt all stored secrets under the active encryption key. |
| [`vault check`](#checking-key-usage-vault-check) | Report which key id encrypts each stored secret (read-only). |

For how encryption keys are configured and rotated, see
[Encryption Keys](Security-Encryption).

<a id="re-encrypting-secrets-vault-rekey"></a>

## Re-encrypting secrets (`vault rekey`)

Re-encrypts local project Access Key secrets, the JWT signing key, and Terraform state ciphertexts under the applicable active keyring, stamping key IDs into ciphertexts. Secrets backed by an external secret storage are skipped (they are not
encrypted with the Semaphore keyring).

```bash
semaphore vault rekey
```

<a id="zero-downtime-key-rotation"></a>

### Zero-downtime key rotation

The active key encrypts new writes; every other key in the keyset can still
decrypt old data. Rotation is therefore: add a key, switch the active pointer,
re-encrypt in the background, then drop the old key.

1. Add a new key to the keyset (a file in `keys_folder`, or a `keys:` entry) and
   point the active pointer (`active.secret_key`, or `secret_key_file`) at it.
   The change is applied within `keys_poll_interval` (default `15s`), or
   immediately with `kill -HUP <pid>` — no restart required.
2. Run `semaphore vault rekey` to re-encrypt existing data to the new key.
3. Run [`semaphore vault check`](#checking-key-usage-vault-check); review the counted rows and the separately reported JWT signing-key ID. Retain old keys while any other encrypted feature record or backup still needs them.

<a id="options"></a>

### Options

| Flag | Description |
|------|-------------|
| `--old-key <key>` | Explicit old encryption key for a legacy single-key migration. Not needed when the old key is already in the keyset as a secondary. Used to decrypt un-prefixed (legacy) data that has no stamped key id. |
| `--backup <file>` | Write a backup of the current Access Key ciphertexts to `<file>` before re-encrypting. |
| `--rollback <file>` | Restore Access Key ciphertexts from a backup file instead of re-encrypting. |

<a id="backup-and-rollback"></a>

### Backup and rollback

Take a snapshot of the current ciphertexts before re-encrypting, and restore it
if something goes wrong:

```bash
# Back up current ciphertexts, then re-encrypt to the active key:
semaphore vault rekey --backup /var/backups/vault.jsonl

# Restore the ciphertexts from the backup:
semaphore vault rekey --rollback /var/backups/vault.jsonl
```

The backup is a JSON-lines file, one entry per Access Key (`project_id`,
`key_id`, `secret`). A rollback writes those ciphertexts back verbatim.
The file does not back up or restore the JWT signing key or Terraform states. Take a database-native backup and retain the relevant encryption keys before a complete rotation.

<a id="legacy-single-key-migration"></a>

### Legacy single-key migration

If your data was encrypted by an older Semaphore that used the single
`access_key_encryption` key (no rotation, no stamped key id), pass that key
explicitly so it can be decrypted before being re-encrypted to the active key:

```bash
semaphore vault rekey --old-key '<base64-old-key>'
```

This is unnecessary once the old key is part of the keyset — Semaphore looks each
value up by its stamped id and decrypts with the matching key automatically.

<a id="checking-key-usage-vault-check"></a>

## Checking key usage (`vault check`)

Reports counts for local project Access Key secrets and Terraform state ciphertexts by key ID, plus the JWT signing key's ID separately.
The command does not re-encrypt data, but normal CLI store initialization can apply pending schema migrations.
Run it after `vault rekey` to inspect this bounded coverage.
A `0 rows`/`SAFE TO REMOVE` label covers only the counted rows; verify the separately reported JWT key, other encrypted feature records and retained backups before removing key material.

```bash
semaphore vault check
```

Example output:

```text
Terraform states: 0 total
Access keys: 12 total
  IFTi6Ipik8Q: 12 rows — active
  rcGGC2AQfKo: 0 rows — retired, SAFE TO REMOVE
JWT signing key: IFTi6Ipik8Q
```

Each key id is reported with one of the following statuses:

| Status | Meaning |
|--------|---------|
| `active` | The key currently encrypts new writes. |
| `retired, rekey pending` | The key still encrypts some rows; run `vault rekey` to move them onto the active key. |
| `retired, SAFE TO REMOVE` | No counted rows reference the key. Check the separately reported JWT key, other encrypted records and backups before removal. |
| `legacy (no id)` | Rows encrypted before key ids existed; rekey to stamp an id. |
| `MISSING KEY (cannot decrypt)` | A referenced key id is absent from the keyset. |

The last line reports which key encrypts the JWT signing key, or
`JWT signing key: not set` if none has been generated yet.

If a counted Access Key or Terraform state references a key ID missing from the keyset, the command
flags those rows and **exits with a non-zero status** — add the missing key back
to the keyset before that data can be decrypted.
