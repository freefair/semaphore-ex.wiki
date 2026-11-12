## Quick start

1. Create the required project credential in **Key Store**.
2. Open **Host config** (marked **Beta** in the project navigation) and select **Add mapping**.
3. Choose **Host** for an SSH hostname, or **URL** for an HTTP(S) repository URL or prefix.
4. Select the credential and save. A URL prefix ending in `/` can cover a group of repositories; Git selects the longest matching prefix.

Host mappings require SSH keys.
URL mappings accept SSH keys or login/password credentials; login/password mappings require HTTPS.
Mapping addresses contain no credentials, shell fragments, or wildcard host patterns.

## Execution and ownership

Mappings belong to the project and refer to its Key Store entries.
They are included in project backup/export and restored with credentials resolved by name.
A referenced key cannot be deleted while a mapping still uses it.
Changing a key's type must remain compatible with its mappings.

The mapping selects credentials for repository operations and nested Git dependencies such as submodules, Ansible requirements, and Terraform modules.
Ansible SSH connections also use host mappings.
The API and UI return credential references, not their private values.

**Hosts** is a separate view of resolved inventory membership and execution history.
Use [Hosts](Hosts) for inventory browsing, and this page to configure authentication destinations.

See [Repositories](Repositories), [Key Store](Key-Store), and [SSH identity design](ADR-0012-SSH-Identities).
