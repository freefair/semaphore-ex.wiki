<a id="adr-0065-direct-project-secret-reads"></a>

## Status

Accepted

## Context

[ADR 0063](ADR-0063-Global-Secrets-For-Tasks) made secrets of a global secret storage reachable for tasks only through global credentials: one credential per secret, each granted to every project that needs it. With many secrets the credential list and the pickers in projects became unmanageable.
Deleting a global credential required disabling it, revoking every grant, deleting every grant one by one and only then deleting the credential.

## Decision

**Project grants with scopes.** A global secret storage can grant projects direct secret reads. Each project gets its own scopes (Infisical project, environment and optional folder, or Vault/OpenBao mount and optional folder), and every project scope must lie inside one of the storage's own scopes. A secret is read only where both admit it, so narrowing the storage narrows every project at once.

**Where projects use them.** In a granted project, Variable Group references and Key Store keys can name a secret of the storage instead of a global credential. The secret is picked in the secret browser, limited to the project's scopes. The reference reuses the format of a global credential's external reference and is value-free; Variable Group references live in their own table, Key Store keys use the read-only key source `global` with the reference in the key's storage key.

**Who may pick and use them.** Listing, browsing and referencing such secrets needs the project permissions to list and to consume granted credentials, as for global credentials. At task start the person who started the task must be allowed to run the template and to consume granted credentials; a schedule or integration reads as its credential principal, and only where the project's grant allows unattended use, which is off by default. Key Store keys are read without knowing who started the task, so they always count as unattended use: a key can be saved and read only where the grant allows it. Saving checks the reference against the project's current scopes; every read checks it again before and after the store answers, so a grant removed in the meantime drops the value. People who may only view keys see that a key reads a global storage, not where.

**Deleting a global credential.** One confirmed step deletes the credential and its grants in one transaction. The confirmation lists the grants and the Variable Group references the deletion leaves broken and requires the credential's name. The references stay in their Variable Groups, are shown as broken there and block a task until another credential or secret is chosen. The list of affected projects and Variable Groups is shown only to administrators who may also manage grants; others confirm against value-free counts.

## Alternatives

Keeping one global credential per secret preserves the per-secret usage ledger and grant lifecycle, but does not scale to many secrets, which is the problem this decision solves. Global credentials remain available where that per-secret control is wanted.
Granting a storage to a project without scopes would let every granted project read everything the storage's identity can read; it was rejected in favour of per-project scopes.
Authorizing direct reads by the project grant alone was the first implementation; the security review showed that a person allowed to run a template but not to consume credentials would receive the value, so reads follow the actor rules of global credentials.
Deleting the Variable Group references together with the credential would let tasks run without the value they expect; keeping them as broken references makes the missing value visible and blocks the task instead.

## Consequences

Direct reads have no per-secret usage ledger; the task log names the reference when a read is refused, never its location.
A project's grant must allow unattended use before its schedules, integrations and Key Store keys can read from the storage.
Removing a project's grant, narrowing its scopes or the storage's scopes, or deleting the storage blocks tasks and keys that read from it at their next use.
Project backups do not export the new references. Global-source keys restore as empty placeholders that need to be bound again. Editing a storage preserves an existing narrower project scope while it remains inside the storage scopes; narrowing or removing the outer scope does not silently widen the project grant.
