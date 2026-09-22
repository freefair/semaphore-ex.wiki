<a id="database-security"></a>

<a id="data-encryption"></a>

## Data encryption

Configure Access Key encryption before storing local credentials. Supply `access_key_encryption` through protected configuration or `SEMAPHORE_ACCESS_KEY_ENCRYPTION` through the process environment.
Generate a 32-byte base64 key:

```bash
head -c32 /dev/urandom | base64
```

Back up the encryption material separately from the database and retain the keys needed by old ciphertext and backups.
The database also contains ordinary project metadata and task output; encryption of Access Keys is not encryption of the entire database.
Restrict database access and protect database backups accordingly.

For keysets, rotation and the exact coverage of rekey/check commands, read [Encryption keys](Security-Encryption) and [Vault CLI](CLI-Vaults).
