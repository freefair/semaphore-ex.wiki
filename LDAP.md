<a id="ldap-and-active-directory"></a>

Configure LDAP from the System Information capability panel. The lifecycle is
`disabled`, `shadow`, selected-user, and active; each transition validates directory
connection, search, and bind readiness before it changes authentication behavior.

The legacy `ldap_enable`, flat `ldap_*`, and `ldap_providers` configuration fields
remain parser compatibility paths. They do not create or activate the selected
database-managed LDAP providers. When the managed LDAP service is unavailable,
legacy LDAP authentication remains available if no legacy group-search setting is
configured. When the managed service is available, its providers take precedence;
legacy providers with unsupported group settings are listed only to expose the
configuration error, unless a managed provider has the same ID. The match is
case-insensitive and includes inactive managed providers. LDAP group-to-role
mappings require a managed LDAP provider. If `ldap_group_search_dn`, `ldap_group_search_filter`, or
`ldap_group_name_attribute` (or their `ldap_providers` equivalents) is non-empty,
legacy sign-in and identity linking return `LDAP_GROUP_MAPPING_UNSUPPORTED` (HTTP
503). Remove those settings and configure the managed provider and its group
mappings in the capability panel. Managed providers and local recovery are not
blocked by these legacy settings.

<a id="transport-and-credentials"></a>

## Transport and credentials

Use TLS with explicit trust configuration. Do not use plaintext LDAP, disable
certificate verification, or use a configuration that silently falls back to either.
The bind credential is write-only: supply it through the designated secret field and
do not place it in examples, shell history, task output, or version-controlled files.

<a id="identity-and-directory-boundaries"></a>

## Identity and directory boundaries

The directory configuration uses a fixed user-search base, static user and group
filters, an allow-listed immutable identity attribute, and bounded nested-group
resolution. Semaphore escapes user-controlled login values before they reach a
directory search filter.

LDAP identity linking never silently merges accounts by display name. Disabling LDAP
stops new directory login without deleting linked-account history.

<a id="verify-before-activation"></a>

## Verify before activation

Administration > Authentication guides the setup in five numbered steps: connection,
people, groups, test, and turning sign-in on. Active Directory and OpenLDAP presets
fill in the usual attributes.

Save the settings, then run **Test sign-in** with a directory account and the
password of a local administrator. The test reports each stage (connection and
service account, finding the person, checking the password, local recovery login)
and, on failure, the stage that failed with a redacted reason that is also logged.
Continuation references are ignored when exactly one person matches; referrals are
never followed. If LDAP is unavailable, Semaphore retains the designated local
administrator recovery path.

Turning sign-in on needs a successful test from the last 15 minutes and at least
one enabled group mapping. Directory sign-in only admits people who match an
enabled mapping; everybody else is refused with a message that names the missing
group access. People who lose every mapping lose their managed roles, sessions and
API tokens at the next reconciliation, including people removed from the directory.

<a id="group-to-role-mapping"></a>

## Group-to-role mapping

Enhanced administrators can map an LDAP group to an explicit global or project role
under Administration > Group mappings. Pick the group by searching the directory by
name; the mapping stores the immutable group ID and shows the name. A project mapping
can target built-in or custom project roles; a global mapping targets a stored global
role. Configure the group search base, static user and group filters, immutable group
identity attribute, group name attribute, membership attribute, and maximum nested
depth before adding a mapping.

Applying mappings skips directory people who have no account here yet and reports
them, instead of blocking the whole apply.

Use **Preview** to inspect additions, removals, unresolved users or groups,
collisions, and protected-administrator blockers without changing access. Semaphore
rejects stale applies when the directory or mapping configuration changes after the
preview. A directory outage retains existing managed grants and records stale
reconciliation history; it does not remove manual assignments.
