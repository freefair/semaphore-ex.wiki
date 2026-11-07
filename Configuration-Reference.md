<a id="configuration-options"></a>

Keys below describe the configuration file. A row with an environment variable
can also be supplied through that variable, which takes precedence over the file.
Nested keys are written with
dots: `runner.executor.type` is `{"runner": {"executor": {"type": ...}}}`.

For named maps, `<id>` stands for an application or provider name.
All members are listed below the parent object; supply them in the
configuration file or in the parent object's JSON environment value.
They have no individual environment variables.
Boolean defaults describe an omitted value in normal startup configuration;
they do not imply that a parsed compatibility setting controls the running feature.

See [Configuration](Configuration) for loading options and
[Feature controls](Configuration#feature-controls) for the distinction
between startup settings, persisted capability lifecycles, and permission checks.

See [Loading and examples](Configuration-File) for precedence,
required deployment values and YAML examples, and [Additional configuration schemas](Configuration-Schemas)
for logger members, the encryption keys file, bootstrap environment variables and runtime settings.

Defaults show tagged or initial field values; descriptions identify additional runtime fallbacks.
Empty arrays/maps are written as []/{}; nil collections also mean no entries.
Environment loading allocates directly nested configuration objects even when omitted,
then member defaults apply. Scalar pointers can remain unset (null).
Objects inside named map entries are not allocated by environment loading;
their defaults apply when the object exists, or a consumer supplies a fallback.
Tagged defaults replace zero values, including explicitly supplied zero or false.
Map members inherit the parent environment variable as a JSON object, not individual bindings.

## Contents

- [Database](#database)
- [Web server](#web-server)
- [Paths and storage](#paths-and-storage)
- [Encryption](#encryption)
- [Authentication](#authentication)
- [Global credential providers](#global-credential-providers)
- [Git](#git)
- [Tasks](#tasks)
- [Runners](#runners)
- [Task JWT](#task-jwt)
- [Notifications](#notifications)
- [Logging and metrics](#logging-and-metrics)
- [Teams and invitations](#teams-and-invitations)
- [High availability](#high-availability)
- [Audit log](#audit-log)
- [Debugging](#debugging)

## Database

Semaphore creates and migrates its own tables on start. Pick the dialect before the first run; changing it later means migrating the data yourself.

| Option | Environment variable | Type | Default | Description |
|---|---|---|---|---|
| `mysql.host` | `SEMAPHORE_DB_HOST` | string | `0.0.0.0` | MySQL database host. |
| `mysql.user` | `SEMAPHORE_DB_USER` | string | `""` | MySQL user name. |
| `mysql.pass` | `SEMAPHORE_DB_PASS` | string | `""` | Password of the database user. Secret: keep it out of shell history and version control. |
| `mysql.name` | `SEMAPHORE_DB` | string | `semaphore` | MySQL database (schema) name. |
| `mysql.options` | `SEMAPHORE_DB_OPTIONS` | object | `{}` | Extra driver options appended to the DSN, as a JSON object of name/value pairs. |
| `postgres.host` | `SEMAPHORE_DB_HOST` | string | `0.0.0.0` | Postgres database host. |
| `postgres.user` | `SEMAPHORE_DB_USER` | string | `""` | Postgres user name. |
| `postgres.pass` | `SEMAPHORE_DB_PASS` | string | `""` | Password of the database user. Secret: keep it out of shell history and version control. |
| `postgres.name` | `SEMAPHORE_DB` | string | `semaphore` | Postgres database (schema) name. |
| `postgres.options` | `SEMAPHORE_DB_OPTIONS` | object | `{}` | Extra driver options appended to the connection string, as a JSON object of name/value pairs. Use it for `sslmode`, for example. |
| `sqlite.host` | `SEMAPHORE_DB_HOST` | string | `0.0.0.0` | Path to the SQLite database file. |
| `sqlite.user` | `SEMAPHORE_DB_USER` | string | `""` | Unused for SQLite. The database is a file and needs no credentials. |
| `sqlite.pass` | `SEMAPHORE_DB_PASS` | string | `""` | Unused for SQLite. The database is a file and needs no credentials. Secret: keep it out of shell history and version control. |
| `sqlite.name` | `SEMAPHORE_DB` | string | `semaphore` | Accepted for the shared database schema but not used for the SQLite file path. Set sqlite.host instead. |
| `sqlite.options` | `SEMAPHORE_DB_OPTIONS` | object | `{}` | Extra driver options appended to the DSN, as a JSON object of name/value pairs. |
| `dialect` | `SEMAPHORE_DB_DIALECT` | string | `sqlite` | Database engine Semaphore stores its data in. One of `mysql`, `postgres`, `sqlite`. |

## Web server

Where the HTTP server listens and how users reach it. Set `web_host` to the URL users type: redirect URIs, webhook targets, and links in notifications are built from it.

| Option | Environment variable | Type | Default | Description |
|---|---|---|---|---|
| `port` | `SEMAPHORE_PORT` | string or integer | `:3000` | HTTP listening port: `3000`, `"3000"`, and `":3000"` are equivalent in YAML/JSON. Environment values remain strings. Combined with `interface` for the bind address; an omitted or empty value uses port 3000. |
| `tls.enabled` | `SEMAPHORE_TLS_ENABLED` | boolean | `false` | Enable or disable TLS (HTTPS) for secure communication with the Semaphore server. |
| `tls.cert_file` | `SEMAPHORE_TLS_CERT_FILE` | string | `""` | Path to TLS certificate file. |
| `tls.key_file` | `SEMAPHORE_TLS_KEY_FILE` | string | `""` | Path to TLS key file. |
| `tls.http_redirect_addr` | `SEMAPHORE_TLS_HTTP_REDIRECT_ADDR` | string | `""` | Address (`host[:port]`) for the HTTP→HTTPS redirect listener. Mutually exclusive with `tls.http_redirect_port`. |
| `tls.http_redirect_port` | `SEMAPHORE_TLS_HTTP_REDIRECT_PORT` | integer | Unset; see description | Port to redirect HTTP traffic to HTTPS. Mutually exclusive with `tls.http_redirect_addr`. |
| `interface` | `SEMAPHORE_INTERFACE` | string | `""` | Listening IP address. Empty binds on all interfaces; use `127.0.0.1` for a local reverse proxy. |
| `web_host` | `SEMAPHORE_WEB_ROOT` | string | `""` | Public base URL including any path prefix, for example `https://semaphore.example.org`. Used for externally visible links and redirects. |
| `cookie_hash` | `SEMAPHORE_COOKIE_HASH` | string | `""` | Base64-encoded session-cookie authentication key. Generate once and keep it stable across restarts and identical on HA nodes. Secret: keep it out of shell history and version control. |
| `cookie_encryption` | `SEMAPHORE_COOKIE_ENCRYPTION` | string | `""` | BASE64-encoded key used to encrypt session cookies. Generate with `head -c32 /dev/urandom \| base64`. Changing it signs every user out. Secret: keep it out of shell history and version control. |

## Paths and storage

Directories used for repositories, task workspaces, secret files and SSH sockets. Secret directories may contain persistent credentials; do not treat every directory as disposable cache.

| Option | Environment variable | Type | Default | Description |
|---|---|---|---|---|
| `tmp_path` | `SEMAPHORE_TMP_PATH` | string | `/tmp/semaphore` | semaphore stores ephemeral projects here |
| `secrets_path` | `SEMAPHORE_SECRETS_PATH` | string | `""` | Legacy top-level setting for backwards compatibility. Users should prefer configuring dirs.secrets instead. |
| `home_dir_mode` | `SEMAPHORE_HOME_DIR_MODE` | string | `template_dir` | Task HOME handling: `project_home` uses the project temp directory; `template_dir` and `user_home` preserve the process HOME. Only `template_dir` additionally sets ANSIBLE_HOME to the per-template `_home/.ansible` directory, separate from the repository checkout. Default: `template_dir`. One of `user_home`, `project_home`, `template_dir`. |
| `dirs.secrets` | `SEMAPHORE_SECRETS_PATH` | string | `/tmp/semaphore` | Path to directory where secrets are stored (for example Vault token files). Default: `/tmp/semaphore`. Legacy top-level `secrets_path` is still accepted when `dirs.secrets` is unset or left at the default. |
| `dirs.repos` | `SEMAPHORE_REPOS_DIR` | string | `""` | Parsed compatibility field without a repository-path consumer in the published implementation. Repository checkout paths still use tmp_path through GetProjectTmpDir; setting this field does not relocate them. |
| `dirs.ssh_agent_sockets` | `SEMAPHORE_SSH_AGENT_SOCKETS_DIR` | string | `/tmp/semaphore` | Path to directory where SSH agent sockets are stored. Default: /tmp/semaphore |

## Encryption

Keys that protect stored secrets. Back them up separately from the database: the database is unreadable without them.

| Option | Environment variable | Type | Default | Description |
|---|---|---|---|---|
| `access_key_encryption` | `SEMAPHORE_ACCESS_KEY_ENCRYPTION` | string | `""` | Legacy base64-encoded key for encrypting stored access keys. For rotation, use encryption.keys_file and its keys/active fields. Keep every key needed to decrypt retained database records. Secret: keep it out of shell history and version control. |
| `option_encryption` | `SEMAPHORE_OPTION_ENCRYPTION` | string | `""` | BASE64 encoded key used to encrypt/decrypt DB options (the JWT signing key) with the old single-key scheme (no rotation). It is the option-keyring counterpart of AccessKeyEncryption: when set the option keyring uses this one key; rotation is configured instead via the keys file (encryption.keys_file → option_key). When unset, options fall back to the access keyring. Secret: keep it out of shell history and version control. |
| `encryption.keys_file` | `SEMAPHORE_ENCRYPTION_KEYS_FILE` | string | `""` | Path to the EncryptionKeysConfig file (the keyrings). |
| `encryption.keys_poll_interval` | `SEMAPHORE_ENCRYPTION_KEYS_POLL_INTERVAL` | string | `15s` | How often the keys file is checked for changes (a Go duration like "15s"). "0" disables polling (SIGHUP still forces a reload). |

## Authentication

How users sign in. See [Authentication](Authentication) for the provider-side setup.

| Option | Environment variable | Type | Default | Description |
|---|---|---|---|---|
| `auth.max_session_life_hours` | `SEMAPHORE_SESSION_MAX_LIFE_HOURS` | integer | `0` | Absolute login-session lifetime from sign-in, in whole hours. Zero disables only this absolute limit. The legacy `SEMAPHORE_AUTH_MAX_SESSION_LIFE_HOURS` remains a fallback; the canonical variable wins when both are set, including zero; an empty or malformed canonical value fails startup. Values above 2562047 or below zero are rejected. |
| `auth.session_inactivity_hours` | `SEMAPHORE_SESSION_INACTIVITY_HOURS` | integer | `0` | Login-session inactivity timeout in whole hours. Zero selects 168 hours (seven days); inactivity expiry cannot be disabled. Authenticated requests refresh activity. Values above 2562047 or below zero are rejected. |
| `mfa.totp.enabled` | `SEMAPHORE_TOTP_ENABLED` | boolean | `false` | Legacy compatibility setting. The Enhanced persisted TOTP lifecycle controls enrollment and login enforcement. |
| `mfa.totp.allow_recovery` | `SEMAPHORE_TOTP_ALLOW_RECOVERY` | boolean | `false` | Legacy compatibility setting. Enhanced recovery codes follow the persisted enrollment lifecycle instead. |
| `mfa.totp.app_name` | `SEMAPHORE_TOTP_ISSUER` | string | `""` | Issuer label (Semaphore title) shown in TOTP authenticator apps. |
| `mfa.email.enabled` | `SEMAPHORE_EMAIL_2TP_ENABLED` | boolean | `false` | Compatibility metadata only; email MFA is not wired in the selected implementation. |
| `mfa.email.allow_login_as_external_user` | `SEMAPHORE_EMAIL_2TP_ALLOW_LOGIN_AS_EXTERNAL_USER` | boolean | `false` | Unwired compatibility setting. |
| `mfa.email.allow_create_external_user` | `SEMAPHORE_EMAIL_2TP_ALLOW_CREATE_EXTERNAL_USER` | boolean | `false` | Unwired compatibility setting. |
| `mfa.email.allowed_domains` | `SEMAPHORE_EMAIL_2TP_ALLOWED_DOMAINS` | array | `[]` | Unwired compatibility setting. |
| `mfa.email.disable_for_oidc` | `SEMAPHORE_EMAIL_2TP_DISABLE_FOR_OIDC` | boolean | `false` | Unwired compatibility setting. |
| `ldap_enable` | `SEMAPHORE_LDAP_ENABLE` | boolean | `false` | Turns on the legacy single-directory LDAP fallback configured by the flat ldap_* settings below. Enhanced managed LDAP providers and their lifecycle are stored in the database, not enabled by this setting. |
| `ldap_binddn` | `SEMAPHORE_LDAP_BIND_DN` | string | `""` | The distinguished name (DN) used to bind to the LDAP server for authentication. |
| `ldap_bindpassword` | `SEMAPHORE_LDAP_BIND_PASSWORD` | string | `""` | Password of the bind account used to search the directory. Secret: keep it out of shell history and version control. |
| `ldap_server` | `SEMAPHORE_LDAP_SERVER` | string | `""` | The hostname and port of the LDAP server (e.g., ldap-server.com:1389). |
| `ldap_searchdn` | `SEMAPHORE_LDAP_SEARCH_DN` | string | `""` | The base distinguished name (DN) used for searching users in the LDAP directory (e.g., dc=example,dc=org). |
| `ldap_searchfilter` | `SEMAPHORE_LDAP_SEARCH_FILTER` | string | `""` | The filter used to search for users in the LDAP directory (e.g., (&(objectClass=inetOrgPerson)(uid=%s))). |
| `ldap_mappings.dn` | `SEMAPHORE_LDAP_MAPPING_DN` | string | `dn` | LDAP attribute to use as the distinguished name (DN) mapping for user authentication. |
| `ldap_mappings.mail` | `SEMAPHORE_LDAP_MAPPING_MAIL` | string | `mail` | LDAP attribute to use as the email address mapping for user authentication. |
| `ldap_mappings.uid` | `SEMAPHORE_LDAP_MAPPING_UID` | string | `uid` | LDAP attribute to use as the user ID (UID) mapping for user authentication. |
| `ldap_mappings.cn` | `SEMAPHORE_LDAP_MAPPING_CN` | string | `cn` | LDAP attribute to use as the common name (CN) mapping for user authentication. |
| `ldap_needtls` | `SEMAPHORE_LDAP_NEEDTLS` | boolean | `false` | Flag to enable or disable TLS for LDAP connections. |
| `ldap_tls_skip_verify` | `SEMAPHORE_LDAP_TLS_SKIP_VERIFY` | boolean | `false` | Disables verification of the LDAP server's TLS certificate for the legacy flat ldap_* config. Defaults to false (certificates are verified). See LdapProvider.TLSSkipVerify. |
| `ldap_providers` | `SEMAPHORE_LDAP_PROVIDERS` | object | `{}` | Configures legacy LDAP providers. The selected Enhanced managed LDAP lifecycle uses database-backed providers instead. The key is the provider ID shown in identity records; "ldap" is reserved for the legacy flat ldap_* configuration above. |
| `ldap_providers.<id>.display_name` | — | string | `""` | Legacy LDAP provider display name. Managed LDAP providers are configured separately in the database. |
| `ldap_providers.<id>.server` | — | string | `""` | LDAP hostname and port, for example `ldap.example.org:636`. |
| `ldap_providers.<id>.need_tls` | — | boolean | `false` | Enables TLS for this legacy configuration provider. It does not activate the selected database-managed LDAP lifecycle. |
| `ldap_providers.<id>.tls_skip_verify` | — | boolean | `false` | Disables verification of the LDAP server's TLS certificate. It defaults to false so certificates are verified: a network attacker cannot impersonate the LDAP server to capture bind or user credentials. Only enable it for trusted networks with self-signed certificates. |
| `ldap_providers.<id>.bind_dn` | — | string | `""` | Distinguished name of the LDAP account used to search for users. |
| `ldap_providers.<id>.bind_password` | — | string | `""` | Password of the LDAP search account. Secret: keep it out of version control. |
| `ldap_providers.<id>.search_dn` | — | string | `""` | Base distinguished name under which users are searched. |
| `ldap_providers.<id>.search_filter` | — | string | `""` | LDAP user search filter with `%s` for the escaped login name, for example `(uid=%s)`. |
| `ldap_providers.<id>.mappings.dn` | — | string | `dn` | LDAP attribute containing the distinguished name; defaults to `dn`. |
| `ldap_providers.<id>.mappings.mail` | — | string | `mail` | LDAP attribute containing email; defaults to `mail`. |
| `ldap_providers.<id>.mappings.uid` | — | string | `uid` | LDAP attribute containing username; defaults to `uid`. |
| `ldap_providers.<id>.mappings.cn` | — | string | `cn` | LDAP attribute containing display name; defaults to `cn`. |
| `ldap_providers.<id>.color` | — | string | `""` | Legacy LDAP login button color. |
| `ldap_providers.<id>.icon` | — | string | `""` | Legacy LDAP login button icon identifier. |
| `ldap_providers.<id>.order` | — | integer | `0` | Numeric legacy provider order; ties are sorted by provider ID. |
| `oidc_providers` | `SEMAPHORE_OIDC_PROVIDERS` | object | `{}` | Configures OpenID Connect sign-in. The key is the provider ID that appears in identity records and in the /auth/oidc/\<id>/login URL, so it must stay stable once users have signed in through it. |
| `oidc_providers.<id>.client_id` | — | string | `""` | OAuth client ID registered with the identity provider. A configured client_id_file takes precedence. |
| `oidc_providers.<id>.client_id_file` | — | string | `""` | File containing the OAuth client ID, read from the configured secrets directory. Overrides client_id. |
| `oidc_providers.<id>.client_secret` | — | string | `""` | OAuth client secret; prefer client_secret_file to keep secret material outside the main configuration. Never commit this value. |
| `oidc_providers.<id>.client_secret_file` | — | string | `""` | File containing the OAuth client secret, read from the configured secrets directory. Overrides client_secret. |
| `oidc_providers.<id>.redirect_url` | — | string | `""` | Callback URL registered at the identity provider, for example `https://semaphore.example.org/api/auth/oidc/company/redirect` for provider ID `company`. |
| `oidc_providers.<id>.scopes` | — | array | `[]` | Requested OAuth scopes. Empty uses `["openid", "profile", "email"]`; add the provider-specific scope needed for group claims. |
| `oidc_providers.<id>.display_name` | — | string | `""` | Label of the provider on the login page. |
| `oidc_providers.<id>.color` | — | string | `""` | Login button color. |
| `oidc_providers.<id>.icon` | — | string | `""` | Login button icon identifier. |
| `oidc_providers.<id>.provider_url` | — | string | `""` | OIDC issuer URL used for discovery. Use discovery when supported; otherwise configure endpoint fields. |
| `oidc_providers.<id>.endpoint.issuer` | — | string | `""` | Issuer URL for manually configured OIDC endpoints; must match the token issuer. |
| `oidc_providers.<id>.endpoint.auth` | — | string | `""` | OAuth authorization endpoint used to start sign-in when discovery is not configured. |
| `oidc_providers.<id>.endpoint.token` | — | string | `""` | OAuth token endpoint for exchanging the authorization code. |
| `oidc_providers.<id>.endpoint.userinfo` | — | string | `""` | OIDC user-info endpoint for manually configured providers. |
| `oidc_providers.<id>.endpoint.jwks` | — | string | `""` | JWKS endpoint used to verify provider token signatures. |
| `oidc_providers.<id>.endpoint.algorithms` | — | array | `[]` | Allowed provider signing algorithms for manual OIDC configuration, such as `["RS256"]`. |
| `oidc_providers.<id>.username_claim` | — | string | `preferred_username` | Claim containing the username. Default: `preferred_username`. |
| `oidc_providers.<id>.name_claim` | — | string | `preferred_username` | Claim containing the display name. Default: `preferred_username`. |
| `oidc_providers.<id>.email_claim` | — | string | `email` | Claim containing the email address. Default: `email`. |
| `oidc_providers.<id>.group_claim_path` | — | string | `""` | Selects the bounded OIDC claim path used for role mapping. |
| `oidc_providers.<id>.groups_claim` | — | string | `""` | Upstream-compatible alias of `group_claim_path`, with the same bounded validation. Conflicting declarations are rejected. |
| `oidc_providers.<id>.group_claim_case_insensitive` | — | boolean | `false` | Lowercases mapped group values before matching. It defaults to false. |
| `oidc_providers.<id>.group_claim_missing_policy` | — | string | `preserve` | Behavior when the configured group claim is absent: `preserve` retains existing mapped roles; `clear` removes mapped roles. Default: `preserve`. |
| `oidc_providers.<id>.order` | — | integer | `0` | Numeric order of this provider on the login page. |
| `oidc_providers.<id>.return_via_state` | — | boolean | `true` | Passes the return path via the OAuth state parameter. It defaults to true; normal default loading currently treats false as unset. |
| `oidc_providers.<id>.require_verified_email` | — | boolean | `false` | Requires email_verified=true before email matching. When false, an absent claim is accepted but an explicit false is rejected. |
| `password_login_disable` | `SEMAPHORE_PASSWORD_LOGIN_DISABLED` | boolean | `false` | Rejects ordinary password login. A configured managed LDAP provider may still allow its designated local recovery administrator. Verify that recovery path before disabling passwords. |
| `external_auth_email_matching` | `SEMAPHORE_EXTERNAL_AUTH_EMAIL_MATCHING` | string | `auto` | Controls whether an LDAP/OIDC login may be linked to an existing user by email when no external identity record exists yet: "auto" (default) - only external users without any linked identity (one-time adoption of pre-2.20 accounts); "always" - any external user (needed when the same person logs in via several providers); "never" - identities are matched strictly by provider ID. Local (password) accounts are never matched regardless of the mode. One of `auto`, `always`, `never`. |
| `non_admin_can_create_project` | `SEMAPHORE_NON_ADMIN_CAN_CREATE_PROJECT` | boolean | `false` | Allow non-admin users to create projects. |

## Global credential providers

Vault/OpenBao connection metadata. Bootstrap credentials are supplied separately through provider-specific environment variables; see [Additional schemas](Configuration-Schemas#native-process-variables).

| Option | Environment variable | Type | Default | Description |
|---|---|---|---|---|
| `global_credential_providers` | `SEMAPHORE_GLOBAL_CREDENTIAL_PROVIDERS` | object | `{}` | Intentionally a registry independent from project SecretStorage. Values are connection/auth metadata only; each bootstrap credential is read from a derived environment variable. |
| `global_credential_providers.<id>.type` | — | string | `""` | Required provider type: `vault` or `openbao`. |
| `global_credential_providers.<id>.url` | — | string | `""` | Required Vault/OpenBao base URL. HTTPS is required except for loopback addresses; credentials must not appear in the URL. |
| `global_credential_providers.<id>.namespace` | — | string | `""` | Optional Vault namespace sent with provider requests; empty selects the default namespace. |
| `global_credential_providers.<id>.ca_certificate` | — | string | `""` | Optional PEM-encoded CA certificate content for provider TLS verification (not a filename). |
| `global_credential_providers.<id>.timeout` | — | string | `""` | Request timeout as a Go duration. Empty uses `5s`; values must be positive and at most `30s`. |
| `global_credential_providers.<id>.max_response_bytes` | — | integer | `0` | Maximum provider response size in bytes. Zero uses 1048576 (1 MiB); accepted range is 1 through 4194304 (4 MiB). |
| `global_credential_providers.<id>.auth_method` | — | string | `""` | Authentication method: `token` (empty-value default), `approle`, or `kubernetes`. Bootstrap material comes from the derived credential environment variable, never this object. |
| `global_credential_providers.<id>.auth_mount` | — | string | `""` | Authentication mount name. Empty uses `approle` for AppRole or `kubernetes` for Kubernetes authentication; unused for token authentication. |
| `global_credential_providers.<id>.role_id` | — | string | `""` | Required AppRole role ID when auth_method is `approle`. The Secret ID is supplied separately via the credential environment variable. |
| `global_credential_providers.<id>.role` | — | string | `""` | Required provider role name when auth_method is `kubernetes`. |

## Git

How repositories are cloned. See [Repositories](Repositories).

| Option | Environment variable | Type | Default | Description |
|---|---|---|---|---|
| `ssh_config_path` | `SEMAPHORE_SSH_PATH` | string | `""` | Path to the custom SSH config file. Default path is ~/.ssh/config. |
| `ssh.config_path` | `SEMAPHORE_SSH_PATH` | string | `""` | SshConfigPath is a path to the custom SSH config file. Default path is ~/.ssh/config. |
| `ssh.known_hosts_file` | `SEMAPHORE_SSH_KNOWN_HOSTS_FILE` | string | `""` | SSH known_hosts file used for Git host verification. When empty, it defaults to known_hosts under tmp_path. The configured strict_host_key_checking mode is preserved: yes requires a trusted key already in the file; accept-new records new keys and rejects changed keys. Mode no ignores this path and uses /dev/null. Persist the file across restarts to retain trusted keys. Runner cache clearing removes the fallback file; configure a persistent path outside tmp_path to retain trust then. |
| `ssh.strict_host_key_checking` | — | string | `no` | Host key policy for git over SSH: `no` accepts any key, `yes` requires the key to be in the known_hosts file already, `accept-new` pins the key on first connection and rejects later changes. |
| `git_client` | `SEMAPHORE_GIT_CLIENT` | string | `cmd_git` | Implementation used to clone repositories: `cmd_git` shells out to the installed `git`, `go_git` uses the built-in Go library. One of `go_git`, `cmd_git`. |
| `git_submodule_jobs` | `SEMAPHORE_GIT_SUBMODULE_JOBS` | integer | `4` | How many submodules the command-line Git client fetches in parallel during clone and update operations. |
| `git_attempts` | `SEMAPHORE_GIT_ATTEMPTS` | integer | `4` | How many times a git clone or pull is tried before the task fails, for git servers which are intermittently unavailable. 1 tries once and does not retry. |

## Tasks

Concurrency, retention, and the environment task processes run in.

| Option | Environment variable | Type | Default | Description |
|---|---|---|---|---|
| `max_task_duration_sec` | `SEMAPHORE_MAX_TASK_DURATION_SEC` | integer | `0` | Max duration of a task in seconds. |
| `max_tasks_per_template` | `SEMAPHORE_MAX_TASKS_PER_TEMPLATE` | integer | `0` | Maximum number of recent tasks stored in the database for each template. |
| `max_parallel_tasks` | `SEMAPHORE_MAX_PARALLEL_TASKS` | integer | `9999` | task concurrency |
| `apps` | `SEMAPHORE_APPS` | object | `{}` | JSON map which contains apps configuration. |
| `apps.<id>.active` | — | boolean | `false` | Controls this configured app's UI availability. Explicit map entries default to false; auto-discovered installed tools are added active. |
| `apps.<id>.priority` | — | integer | `0` | Numeric ordering priority. At application discovery, zero or negative values use built-in priorities for ansible (1000), terraform (900), terragrunt (850), tofu (800), bash (700), powershell (600) and python (500). Other application IDs retain their configured value, or zero when omitted. |
| `apps.<id>.title` | — | string | `""` | Display name of the application in template forms. |
| `apps.<id>.icon` | — | string | `""` | Icon identifier displayed for the application. |
| `apps.<id>.color` | — | string | `""` | Application icon color for the light theme. |
| `apps.<id>.dark_color` | — | string | `""` | Application icon color for the dark theme. |
| `apps.<id>.path` | — | string | `""` | Executable path for this application on the execution host. The executable and its dependencies must be installed there. |
| `apps.<id>.args` | — | array | `[]` | Array of command arguments supplied to this application. Use separate strings for separate arguments; keep secrets out of arguments. |
| `env_vars` | `SEMAPHORE_ENV_VARS` | object | `{}` | JSON map which contains environment variables exposed to task runs. |
| `forwarded_env_vars` | `SEMAPHORE_FORWARDED_ENV_VARS` | array | `[]` | JSON array of host environment variable names forwarded into task runs and child Git processes. Proxy variables require explicit entries here or values in `env_vars`; include `NO_PROXY` for internal destinations. |
| `process.user` | `SEMAPHORE_PROCESS_USER` | string | `""` | User under which wrapped processes (such as Ansible, Terraform, or OpenTofu) will run. |
| `process.uid` | `SEMAPHORE_PROCESS_UID` | integer | Unset; see description | ID of user under which wrapped processes (such as Ansible, Terraform, or OpenTofu) will run. |
| `process.chroot` | `SEMAPHORE_PROCESS_CHROOT` | string | `""` | Chroot directory for wrapped processes. |
| `process.gid` | `SEMAPHORE_PROCESS_GID` | integer | Unset; see description | ID for group under which wrapped processes (such as Ansible, Terraform, or OpenTofu) will run. |
| `process.no_new_privs` | `SEMAPHORE_PROCESS_NO_NEW_PRIVS` | boolean | `false` | Set the `no_new_privs` flag so wrapped processes cannot gain new privileges. |
| `process.app_namespaces.user` | `SEMAPHORE_PROCESS_APP_NS_USER` | boolean | `false` | Isolates UIDs/GIDs (CLONE_NEWUSER). Enables unprivileged use of the other namespaces. |
| `process.app_namespaces.mount` | `SEMAPHORE_PROCESS_APP_NS_MOUNT` | boolean | `false` | Hides host mount points such as secret tmpfs (CLONE_NEWNS). |
| `process.app_namespaces.pid` | `SEMAPHORE_PROCESS_APP_NS_PID` | boolean | `false` | Hides host processes from child apps (CLONE_NEWPID). |
| `process.app_namespaces.ipc` | `SEMAPHORE_PROCESS_APP_NS_IPC` | boolean | `false` | Isolates SysV IPC and POSIX message queues (CLONE_NEWIPC). |
| `process.app_namespaces.uts` | `SEMAPHORE_PROCESS_APP_NS_UTS` | boolean | `false` | Isolates hostname and domain (CLONE_NEWUTS). |
| `schedule.timezone` | `SEMAPHORE_SCHEDULE_TIMEZONE` | string | `UTC` | Timezone used for scheduling tasks and cron jobs. Default: UTC |

## Runners

Server-side switches first, then the keys a runner reads from its own configuration file. See [Runners](Runners).

| Option | Environment variable | Type | Default | Description |
|---|---|---|---|---|
| `runner_registration_token` | `SEMAPHORE_RUNNER_REGISTRATION_TOKEN` | string | `""` | Deprecated, use Runners field instead of it. |
| `use_remote_runner` | `SEMAPHORE_USE_REMOTE_RUNNER` | boolean | `false` | Deprecated. Use Runners field instead of it. |
| `runner.registration_token_file` | `SEMAPHORE_RUNNER_REGISTRATION_TOKEN_FILE` | string | `""` | Path to file containing the runner registration token. |
| `runner.token` | `SEMAPHORE_RUNNER_TOKEN` | string | `""` | Authentication token this runner presents to the server. Issued by `semaphore runner register`. Secret: keep it out of shell history and version control. |
| `runner.token_file` | `SEMAPHORE_RUNNER_TOKEN_FILE` | string | `""` | Path to token file for runner registration. |
| `runner.identity_public_key` | `SEMAPHORE_RUNNER_IDENTITY_PUBLIC_KEY` | string | `""` | Non-secret Ed25519 public identity registered with secure runners. The corresponding private key remains in IdentityPrivateKeyFile. |
| `runner.identity_private_key_file` | `SEMAPHORE_RUNNER_IDENTITY_PRIVATE_KEY_FILE` | string | `""` | Stores the runner's Ed25519 private identity. When unset, a path beside the runner configuration file is used and created 0600. |
| `runner.one_off` | `SEMAPHORE_RUNNER_ONE_OFF` | boolean | `false` | Indicates than runner runs only one job and exit. It is very useful for dynamic runners. How it works? Example: 1) User starts the task. 2) Semaphore found runner for task and calls runner's webhook if it provided. 3) Your server or lambda handling the call and starts the one-off runner. 4) The runner connects to the Semaphore server and handles the enqueued task(s). |
| `runner.enabled` | `SEMAPHORE_RUNNER_ENABLED` | boolean | `false` | Initializes the registered runner's enabled state. It does not start, stop, or otherwise control the runner process. |
| `runner.webhook` | `SEMAPHORE_RUNNER_WEBHOOK` | string | `""` | Webhook URL for runner. |
| `runner.name` | `SEMAPHORE_RUNNER_NAME` | string | `""` | Runner name. |
| `runner.tags` | `SEMAPHORE_RUNNER_TAGS` | array | `[]` | JSON array of runner tags. |
| `runner.max_parallel_tasks` | `SEMAPHORE_RUNNER_MAX_PARALLEL_TASKS` | integer | `9999` | Max number of parallel tasks for the runner. Default: 9999. |
| `runner.project_id` | `SEMAPHORE_RUNNER_PROJECT_ID` | integer | Unset; see description | Restrict the runner to a single project. |
| `runner.check_interval_seconds` | `SEMAPHORE_RUNNER_CHECK_INTERVAL_SECONDS` | integer | `5` | How often the runner polls the server for new jobs. Plain int, not time.Duration, for env-binding simplicity. |
| `runner.connection.timeout_seconds` | `SEMAPHORE_RUNNER_CONNECTION_TIMEOUT_SECONDS` | integer | `3` | Separate TCP connect, TLS handshake, response-header and response-body budgets in seconds. Request upload has no overall deadline. Invalid ranges use the default. |
| `runner.connection.server_ca_cert_file` | `SEMAPHORE_RUNNER_SERVER_CA_CERT_FILE` | string | `""` | PEM bundle used to verify the Semaphore server's certificate, in addition to the system trust store. Set this when the server uses a self-signed or internal-CA cert. |
| `runner.connection.skip_tls_verify` | `SEMAPHORE_RUNNER_SKIP_TLS_VERIFY` | boolean | `false` | Disables server certificate verification entirely. This is insecure (vulnerable to MITM) — use only for testing. |
| `runner.executor` | `SEMAPHORE_RUNNER_EXECUTOR` | object | `{}` | The whole executor block as one JSON value, for deployments that configure the runner entirely through environment variables. Equivalent to setting the nested `runner.executor.*` keys. |
| `runner.executor.type` | `SEMAPHORE_RUNNER_EXECUTOR_TYPE` | string | `local` | Strategy the runner uses to execute each task: `local` (default), `k8s` or `docker`. |
| `runner.executor.k8s.kubeconfig` | `SEMAPHORE_RUNNER_K8S_KUBECONFIG` | string | `""` | Path to a kubeconfig file. When empty, in-cluster configuration is used (ServiceAccount token + CA cert mounted by Kubernetes). |
| `runner.executor.k8s.context` | `SEMAPHORE_RUNNER_K8S_CONTEXT` | string | `""` | Exact kubeconfig context selected by the runner operator. It is required whenever KubeconfigPath is set; current-context is never used. |
| `runner.executor.k8s.cluster_alias` | `SEMAPHORE_RUNNER_K8S_CLUSTER_ALIAS` | string | `""` | Non-secret operator label shown in task diagnostics. It avoids exposing Kubernetes API addresses or kubeconfig contents. |
| `runner.executor.k8s.namespace` | `SEMAPHORE_RUNNER_K8S_NAMESPACE` | string | `semaphore` | Where ephemeral task Pods are created. |
| `runner.executor.k8s.image` | `SEMAPHORE_RUNNER_K8S_IMAGE` | string | `""` | Required. Pin the default task image and any template override by OCI sha256 digest. Both must satisfy the runner policy. |
| `runner.executor.k8s.helper_image` | `SEMAPHORE_RUNNER_K8S_HELPER_IMAGE` | string | `""` | Required. Pin the helper image by OCI sha256 digest. It runs the bundle extraction init container and, for workflow outputs, the output sidecar. |
| `runner.executor.k8s.service_account` | `SEMAPHORE_RUNNER_K8S_SERVICE_ACCOUNT` | string | `""` | Dedicated workload identity for task Pods. The provider rejects the namespace default service account and disables token mounting. |
| `runner.executor.k8s.pull_secrets` | `SEMAPHORE_RUNNER_K8S_PULL_SECRETS` | string | `""` | Comma-separated list of imagePullSecrets attached to each Pod. |
| `runner.executor.k8s.poll_interval_seconds` | `SEMAPHORE_RUNNER_K8S_POLL_INTERVAL_SECONDS` | integer | `3` | Interval between Kubernetes status checks. Use 1–60 seconds, or 0 for the default. |
| `runner.executor.k8s.cleanup_grace_seconds` | `SEMAPHORE_RUNNER_K8S_CLEANUP_GRACE_SECONDS` | integer | `30` | Grace period when deleting Pods. Defaults to 30s. |
| `runner.executor.k8s.active_deadline_seconds` | `SEMAPHORE_RUNNER_K8S_ACTIVE_DEADLINE_SECONDS` | integer | `3600` | Bounds the complete Job lifetime, including image pulls. |
| `runner.executor.docker.host` | `SEMAPHORE_RUNNER_DOCKER_HOST` | string | `""` | Docker daemon URL. Supports unix://, tcp:// and npipe:// schemes. When empty the standard environment (DOCKER_HOST) and the platform default socket are used. |
| `runner.executor.docker.tls_verify` | `SEMAPHORE_RUNNER_DOCKER_TLS_VERIFY` | boolean | `false` | Enables TLS certificate verification for tcp:// connections. |
| `runner.executor.docker.cert_path` | `SEMAPHORE_RUNNER_DOCKER_CERT_PATH` | string | `""` | Directory holding ca.pem, cert.pem and key.pem for mutual TLS against a remote daemon. Setting this path requires `tls_verify: true`. |
| `runner.executor.docker.image` | `SEMAPHORE_RUNNER_DOCKER_IMAGE` | string | `semaphoreui/job:latest` | Source-declared compatibility default for the job container, not an EX-published image. Set a suitable image under your control. A template can override it within the runner policy. |
| `runner.executor.docker.helper_image` | `SEMAPHORE_RUNNER_DOCKER_HELPER_IMAGE` | string | `semaphoreui/helper:latest` | Source-declared compatibility default, not an EX-published image. Configure a suitable helper image to populate the task bundle volume. Repository checkout stays on the trusted runner. |
| `runner.executor.docker.network` | `SEMAPHORE_RUNNER_DOCKER_NETWORK` | string | `bridge` | Retained for backward-compatible parsing. The centrally delivered Docker execution policy owns the effective network and defaults to "none". |
| `runner.executor.docker.pull_policy` | `SEMAPHORE_RUNNER_DOCKER_PULL_POLICY` | string | `if-not-present` | Controls image pulling: always, if-not-present or never. |
| `runner.executor.docker.cpu_limit` | `SEMAPHORE_RUNNER_DOCKER_CPU_LIMIT` | number | `0` | Retained for backward-compatible parsing. The centrally delivered Docker execution policy owns effective CPU, memory, and PID limits. |
| `runner.executor.docker.memory_limit` | `SEMAPHORE_RUNNER_DOCKER_MEMORY_LIMIT` | string | `""` | Parsed and validated for compatibility; the central Docker execution policy supplies the effective container memory limit. |
| `runner.executor.docker.poll_interval_seconds` | `SEMAPHORE_RUNNER_DOCKER_POLL_INTERVAL_SECONDS` | integer | `2` | Accepts nonnegative values for compatibility. Docker task execution does not use the interval. |
| `runner.executor.docker.cleanup_grace_seconds` | `SEMAPHORE_RUNNER_DOCKER_CLEANUP_GRACE_SECONDS` | integer | `30` | Timeout passed to docker stop. Defaults to 30s. |
| `runner.executor.docker.privileged` | `SEMAPHORE_RUNNER_DOCKER_PRIVILEGED` | boolean | `false` | Retained for configuration compatibility. The selected Docker executor rejects privileged execution; false is the only supported value. |
| `runners.offline_timeout_sec` | `SEMAPHORE_RUNNERS_OFFLINE_TIMEOUT_SEC` | integer | `120` | Heartbeat staleness used for runner eligibility and ordinary unacknowledged-assignment recovery. Keep it comfortably above the poll interval. HA ownership recovery and executor cancellation require additional evidence; see Project Runner Reconciliation. |
| `runners.task_fail_timeout_sec` | `SEMAPHORE_RUNNERS_TASK_FAIL_TIMEOUT_SEC` | integer | `420` | Grace period used by ordinary running-task and webhook-startup reconciliation. Values below offline_timeout_sec are clamped to it. HA recovery and container cancellation may retain a nonterminal quarantine until execution evidence is sufficient. |
| `runners.reconcile_interval_sec` | `SEMAPHORE_RUNNERS_RECONCILE_INTERVAL_SEC` | integer | `30` | How often the server scans dispatched tasks against runner liveness. |
| `runners.registration_token` | `SEMAPHORE_RUNNER_REGISTRATION_TOKEN` | string | `""` | Shared registration token for the legacy runner registration flow; overrides the deprecated top-level runner_registration_token. Project one-time registration tokens are issued through the runner API instead. |
| `runners.default_global_runners_mode` | `SEMAPHORE_DEFAULT_GLOBAL_RUNNERS_MODE` | string | `""` | Controls default remote execution: disable returns false; prefer and require both return true; empty falls back to use_remote_runner. These values do not reorder or exclude project runners: remote placement still considers project and global runners and prefers eligible project runners. Explicit template/inventory tags or executor images can require remote execution independently. |

## Task JWT

Short-lived tokens that identify a task to external systems. See [Task JWTs](Task-JWTs).

| Option | Environment variable | Type | Default | Description |
|---|---|---|---|---|
| `jwt.enabled` | `SEMAPHORE_JWT_ENABLED` | boolean | `false` | Publishes the JWKS endpoint and permits task JWT issuance only for templates whose JWT parameters also enable it. |
| `jwt.issuer` | `SEMAPHORE_JWT_ISSUER` | string | `""` | Value emitted in the `iss` claim of issued JWTs. |
| `jwt.default_ttl` | `SEMAPHORE_JWT_DEFAULT_TTL` | string | `1h` | Default lifetime of an issued task JWT, as a Go duration (e.g. `30m`, `1h`). Default: 1h |
| `jwt.max_ttl` | `SEMAPHORE_JWT_MAX_TTL` | string | `24h` | Hard upper bound on per-template JWT TTL, as a Go duration. Default: 24h |

## Notifications

Delivery channels for alerts. See [Notifications](Notifications).

| Option | Environment variable | Type | Default | Description |
|---|---|---|---|---|
| `email_alert` | `SEMAPHORE_EMAIL_ALERT` | boolean | `false` | Enables the e-mail notification channel. It also requires SMTP configuration and a task or template alert selection. |
| `email_sender` | `SEMAPHORE_EMAIL_SENDER` | string | `""` | Email address of the sender. |
| `email_host` | `SEMAPHORE_EMAIL_HOST` | string | `""` | SMTP server hostname. |
| `email_port` | `SEMAPHORE_EMAIL_PORT` | string | `""` | SMTP server port. |
| `email_username` | `SEMAPHORE_EMAIL_USERNAME` | string | `""` | Username for SMTP server authentication. |
| `email_password` | `SEMAPHORE_EMAIL_PASSWORD` | string | `""` | Password used to authenticate against the SMTP server. Secret: keep it out of shell history and version control. |
| `email_secure` | `SEMAPHORE_EMAIL_SECURE` | boolean | `false` | Select authenticated SMTP. With email_tls=false, the SMTP client upgrades with STARTTLS when advertised; with email_tls=true, it connects using TLS immediately. |
| `email_tls` | `SEMAPHORE_EMAIL_TLS` | boolean | `false` | Use direct TLS from connection establishment when email_secure is true. Ignored by the anonymous SMTP branch. |
| `email_tls_min_version` | `SEMAPHORE_EMAIL_TLS_MIN_VERSION` | string | `1.2` | Minimum TLS version for the direct-TLS SMTP branch (email_secure=true and email_tls=true). It does not configure the SMTP/STARTTLS branch. |
| `telegram_alert` | `SEMAPHORE_TELEGRAM_ALERT` | boolean | `false` | Enables the Telegram notification channel. It also requires token/chat configuration and a task or template alert selection. |
| `telegram_chat` | `SEMAPHORE_TELEGRAM_CHAT` | string | `""` | Set to the Chat ID for the chat to send alerts to. Read more in [Telegram Notifications Setup](Notifications-Telegram#chat-id) |
| `telegram_token` | `SEMAPHORE_TELEGRAM_TOKEN` | string | `""` | Bot token issued by BotFather. Secret: keep it out of shell history and version control. |
| `slack_alert` | `SEMAPHORE_SLACK_ALERT` | boolean | `false` | Also requires a webhook URL and a task or template alert selection. |
| `slack_url` | `SEMAPHORE_SLACK_URL` | string | `""` | The slack webhook url. Semaphore will used it to POST Slack formatted json alerts to the provided url. |
| `rocketchat_alert` | `SEMAPHORE_ROCKETCHAT_ALERT` | boolean | `false` | Also requires a webhook URL and a task or template alert selection. |
| `rocketchat_url` | `SEMAPHORE_ROCKETCHAT_URL` | string | `""` | The rocketchat webhook url. Semaphore will used it to POST Rocket.Chat formatted json alerts to the provided url. Available since v2.9.56. |
| `microsoft_teams_alert` | `SEMAPHORE_MICROSOFT_TEAMS_ALERT` | boolean | `false` | Also requires a webhook URL and a task or template alert selection. |
| `microsoft_teams_url` | `SEMAPHORE_MICROSOFT_TEAMS_URL` | string | `""` | Microsoft Teams webhook URL. |
| `dingtalk_alert` | `SEMAPHORE_DINGTALK_ALERT` | boolean | `false` | Also requires a webhook URL and a task or template alert selection. |
| `dingtalk_url` | `SEMAPHORE_DINGTALK_URL` | string | `""` | Dingtalk messenger webhook URL. |
| `gotify_alert` | `SEMAPHORE_GOTIFY_ALERT` | boolean | `false` | Also requires URL/token configuration and a task or template alert selection. |
| `gotify_url` | `SEMAPHORE_GOTIFY_URL` | string | `""` | Gotify server URL. |
| `gotify_token` | `SEMAPHORE_GOTIFY_TOKEN` | string | `""` | Application token issued by the Gotify server. Secret: keep it out of shell history and version control. |

## Logging and metrics

Where server, event, and task logs go, and the Prometheus endpoint. See [Logs](Logs) and [Metrics](Metrics).

| Option | Environment variable | Type | Default | Description |
|---|---|---|---|---|
| `syslog.enabled` | `SEMAPHORE_SYSLOG_ENABLED` | boolean | `false` | Enable or disable writing logs to the configured syslog server. |
| `syslog.network` | `SEMAPHORE_SYSLOG_NETWORK` | string | `""` | Protocol used to connect to the Syslog server: `udp` or `tcp`. |
| `syslog.address` | `SEMAPHORE_SYSLOG_ADDRESS` | string | `""` | Hostname and port of the Syslog server. Example: `localhost:514`. |
| `syslog.tag` | `SEMAPHORE_SYSLOG_TAG` | string | `""` | The tag used to mark Semaphore EX records on the Syslog server. |
| `syslog.format` | `SEMAPHORE_SYSLOG_FORMAT` | string | `""` | Format of the Syslog messages. Can be `rfc5424` or empty for default. |
| `metrics.enabled` | `SEMAPHORE_METRICS_ENABLED` | boolean | `false` | Serve the Prometheus metrics endpoint. See [Metrics](Metrics). |
| `metrics.username` | `SEMAPHORE_METRICS_USERNAME` | string | `""` | Required username for HTTP Basic Auth. An empty username or password makes the endpoint return 401; unauthenticated scraping is not supported. |
| `metrics.password` | `SEMAPHORE_METRICS_PASSWORD` | string | `""` | Password for HTTP basic auth on the metrics endpoint. Secret: keep it out of shell history and version control. |
| `log.queue_size` | `SEMAPHORE_LOG_QUEUE_SIZE` | integer | `1024` | In-memory structured-log buffer capacity. Values at or below zero use the default of 1024. |
| `log.flush_interval` | `SEMAPHORE_LOG_FLUSH_INTERVAL` | string | `1s` | Controls periodic destination flush and sync operations. Invalid or non-positive values use the default of one second. |
| `log.rotation_interval` | `SEMAPHORE_LOG_ROTATION_INTERVAL` | string | `24h` | Controls structured-file log rotation. Invalid or non-positive values use the default of 24 hours. |
| `log.debug_filter` | `SEMAPHORE_DEBUG_FILTER` | string | `""` | Selects debug-log sources for the structured logging service. |
| `log.events.format` | `SEMAPHORE_EVENT_LOG_FORMAT` | string | `""` | Must be "json" when Enabled is true. |
| `log.events.enabled` | `SEMAPHORE_EVENT_LOG_ENABLED` | boolean | `false` | Requires Format "json" and a Logger with a filename. |
| `log.events.logger` | `SEMAPHORE_EVENT_LOGGER` | object | `{}` | File destination required when Enabled is true. |
| `log.tasks.enabled` | `SEMAPHORE_TASK_LOG_ENABLED` | boolean | `false` | Requires Format "json" and at least one filename-backed Logger or ResultLogger destination. |
| `log.tasks.format` | `SEMAPHORE_TASK_LOG_FORMAT` | string | `""` | Must be "json" when Enabled is true. |
| `log.tasks.logger` | `SEMAPHORE_TASK_LOGGER` | object | `{}` | Optional task-record file destination. When enabled, each configured destination requires a filename. |
| `log.tasks.result_logger` | `SEMAPHORE_TASK_RESULT_LOGGER` | object | `{}` | Optional task-result file destination. When enabled, each configured destination requires a filename. |
| `log.debug.enabled` | `SEMAPHORE_DEBUG_LOG_ENABLED` | boolean | `false` | Turns on structured debug file export. Requires format=json and logger.filename; log.debug_filter selects the captured components. |
| `log.debug.format` | `SEMAPHORE_DEBUG_LOG_FORMAT` | string | `""` | Must be json. Empty or other formats are unsupported by the selected structured file writer. |
| `log.debug.logger` | `SEMAPHORE_DEBUG_LOGGER` | object | `{}` | Configures the debug destination. Requires an absolute, normalized filename; see [Logs](Logs#logger-options) for rotation options. |

## Teams and invitations

How people are added to projects. See [Teams](Teams).

| Option | Environment variable | Type | Default | Description |
|---|---|---|---|---|
| `teams.invites_enabled` | `SEMAPHORE_TEAMS_INVITES_ENABLED` | boolean | `false` | Controls invitation UI visibility. Project authorization remains enforced independently by the backend. |
| `teams.invite_type` | `SEMAPHORE_TEAMS_INVITE_TYPE` | string | `username` | Type of invite: `username` (default), `email`, `both`. |
| `teams.members_can_leave` | `SEMAPHORE_TEAMS_MEMBERS_CAN_LEAVE` | boolean | `false` | Retained for configuration compatibility and has no current runtime consumer. |

## High availability

Running several nodes against one database. See [High availability](High-Availability).

| Option | Environment variable | Type | Default | Description |
|---|---|---|---|---|
| `ha.enabled` | `SEMAPHORE_HA_ENABLED` | boolean | `false` | Enable High Availability (HA) mode. |
| `ha.node_id` | `SEMAPHORE_HA_NODE_ID` | string | `""` | required stable operator-managed identity |
| `ha.engine` | `SEMAPHORE_HA_ENGINE` | string | `redis` | Select `redis` or `redis_sentinel`. Empty selects `redis`. |
| `ha.redis.addr` | `SEMAPHORE_HA_REDIS_ADDR` | string | `""` | Explicit standalone Redis endpoint. Hostnames without a port use `6379`. |
| `ha.redis.db` | `SEMAPHORE_HA_REDIS_DB` | integer | `0` | Redis database number. |
| `ha.redis.pass` | `SEMAPHORE_HA_REDIS_PASS` | string | `""` | Password for the Redis server. Secret: keep it out of shell history and version control. |
| `ha.redis.user` | `SEMAPHORE_HA_REDIS_USER` | string | `""` | Username for the Redis server. |
| `ha.redis.tls` | `SEMAPHORE_HA_REDIS_TLS` | boolean | `false` | Enable TLS for the Redis connection. |
| `ha.redis.tls_skip_verify` | `SEMAPHORE_HA_REDIS_TLS_SKIP_VERIFY` | boolean | `false` | Skip TLS certificate verification for the Redis connection. |
| `ha.redis_sentinel.master_name` | `SEMAPHORE_HA_REDIS_SENTINEL_MASTER_NAME` | string | `""` | Required monitored master name for Sentinel. Letters, digits, dots, underscores and hyphens. |
| `ha.redis_sentinel.addrs` | `SEMAPHORE_HA_REDIS_SENTINEL_ADDRS` | string array | `[]` | Required explicit Sentinel `host:port` addresses; encode the environment value as a JSON array string. |
| `ha.redis_sentinel.sentinel_user` | `SEMAPHORE_HA_REDIS_SENTINEL_SENTINEL_USER` | string | `""` | Sentinel-node ACL username. |
| `ha.redis_sentinel.sentinel_pass` | `SEMAPHORE_HA_REDIS_SENTINEL_SENTINEL_PASS` | string | `""` | Sentinel-node password. Secret: supply through the deployment secret mechanism. |
| `ha.redis_sentinel.db` | `SEMAPHORE_HA_REDIS_SENTINEL_DB` | integer | `0` | Database on the discovered Redis data nodes. |
| `ha.redis_sentinel.user` | `SEMAPHORE_HA_REDIS_SENTINEL_USER` | string | `""` | Redis data-node ACL username, distinct from Sentinel credentials. |
| `ha.redis_sentinel.pass` | `SEMAPHORE_HA_REDIS_SENTINEL_PASS` | string | `""` | Redis data-node password. Secret: supply through the deployment secret mechanism. |
| `ha.redis_sentinel.tls` | `SEMAPHORE_HA_REDIS_SENTINEL_TLS` | boolean | `false` | TLS for Sentinel and data nodes, with minimum TLS 1.2 and certificate verification. |
| `ha.redis_sentinel.tls_skip_verify` | `SEMAPHORE_HA_REDIS_SENTINEL_TLS_SKIP_VERIFY` | boolean | `false` | Explicitly disable certificate verification for both connection types. |

Enabled HA requires a stable node ID and a reachable selected backend at startup.
The unselected backend is ignored; populated endpoint fields produce a warning.
See [Redis Sentinel](High-Availability#redis-sentinel) for certificate and failover requirements.

## Audit log

[Audit logging](Audit-Log) records authentication and identity events in SQL, with optional TLS Syslog and HTTPS HEC export. It is separate from the administrator-managed signed audit webhook.

| Option | Environment variable | Type | Default | Description |
|---|---|---|---|---|
| `audit.enabled` | `SEMAPHORE_AUDIT_ENABLED` | boolean | `false` | Enable recording and configured audit exporters. |
| `audit.instance_id` | `SEMAPHORE_AUDIT_INSTANCE_ID` | string | `""` | Required when enabled: 1–255 printable ASCII characters without spaces. |
| `audit.trusted_proxy_cidrs` | `SEMAPHORE_AUDIT_TRUSTED_PROXY_CIDRS` | array of strings | `[]` | Proxy networks whose forwarding headers may supply the audit client IP. |
| `audit.retention_days` | `SEMAPHORE_AUDIT_RETENTION_DAYS` | integer | `0` | Keep all events at 0; a positive value deletes older SQL audit events at startup and approximately hourly, including events not yet exported. Use the same value on all HA nodes. |
| `audit.syslog.id` | `SEMAPHORE_AUDIT_SYSLOG_ID` | string | `""` | Stable destination identifier; retain it to resume the existing SQL cursor. |
| `audit.syslog.address` | `SEMAPHORE_AUDIT_SYSLOG_ADDRESS` | string | `""` | TLS receiver host and port. Required with a destination ID. |
| `audit.syslog.timeout` | `SEMAPHORE_AUDIT_SYSLOG_TIMEOUT` | string | `10s` | Bound connecting and writing to the receiver. |
| `audit.syslog.ca_file` | `SEMAPHORE_AUDIT_SYSLOG_CA_FILE` | string | `""` | Optional PEM CA file added to system trust. |
| `audit.syslog.server_name` | `SEMAPHORE_AUDIT_SYSLOG_SERVER_NAME` | string | `""` | Optional certificate-name override; otherwise use the receiver hostname. |

| `audit.splunk_hec.id` | `SEMAPHORE_AUDIT_SPLUNK_HEC_ID` | string | `""` | Stable destination ID, distinct from Syslog. Retain it when the URL changes. |
| `audit.splunk_hec.url` | `SEMAPHORE_AUDIT_SPLUNK_HEC_URL` | string | `""` | Full HTTPS HEC event endpoint. |
| `audit.splunk_hec.token` | `SEMAPHORE_AUDIT_SPLUNK_HEC_TOKEN` | string | `""` | Required sensitive HEC token; provide through the environment or secret injection. |
| `audit.splunk_hec.index` | `SEMAPHORE_AUDIT_SPLUNK_HEC_INDEX` | string | `""` | Optional target index; empty uses the token's default index. |
| `audit.splunk_hec.source` | `SEMAPHORE_AUDIT_SPLUNK_HEC_SOURCE` | string | `semaphore` | HEC source metadata. |
| `audit.splunk_hec.sourcetype` | `SEMAPHORE_AUDIT_SPLUNK_HEC_SOURCETYPE` | string | `semaphore:audit` | HEC sourcetype metadata. |
| `audit.splunk_hec.timeout` | `SEMAPHORE_AUDIT_SPLUNK_HEC_TIMEOUT` | string | `10s` | Bound one request and its response. |
| `audit.splunk_hec.ca_file` | `SEMAPHORE_AUDIT_SPLUNK_HEC_CA_FILE` | string | `""` | Optional PEM CA bundle added to system trust. |
| `audit.splunk_hec.server_name` | `SEMAPHORE_AUDIT_SPLUNK_HEC_SERVER_NAME` | string | `""` | Optional verified certificate-name override. |

## Debugging

Switches useful when diagnosing a problem. Do not leave them on in production.

| Option | Environment variable | Type | Default | Description |
|---|---|---|---|---|
| `debugging.api_delay` | `SEMAPHORE_API_DELAY` | string | `""` | Add delay to API responses (for debugging purposes). |
| `debugging.pprof_dump_dir` | `SEMAPHORE_PPROF_DUMP_DIR` | string | `""` | Directory for pprof dump files. |
