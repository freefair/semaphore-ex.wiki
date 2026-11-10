<a id="local-accounts"></a>

A local account keeps its password in the Semaphore database. Every installation
starts with one, created by `semaphore setup` or by the `SEMAPHORE_ADMIN_*`
variables, and that account is how you reach the server before any identity provider
exists.

Keep at least one local administrator even after single sign-on works. It is the only
way back in when the identity provider is unreachable.

<a id="how-passwords-are-stored"></a>

## How passwords are stored

Passwords are hashed with **bcrypt** at cost 11. Semaphore stores only the bcrypt
hash and never the plaintext password; every local-password sign-in verifies that
hash.

Semaphore does not enforce a password policy — no minimum length, no complexity, no
expiry. If you need one, use a directory or an identity provider, which is where such
policies belong.

## Change a local password

Send the new `password` and the existing `current_password` when changing your own password through the profile API. This applies to administrators and to both the profile update and dedicated password endpoint. A missing or incorrect current password rejects the change. Profile edits that omit the new password require no password confirmation.

An authorized user manager can reset another local user's password. Only a built-in administrator can reset another built-in administrator's password. External accounts manage their passwords at their identity provider.

<a id="manage-accounts"></a>

## Manage accounts

Administrators manage users in the web interface, and the same operations exist on the
command line for scripting and for recovery when nobody can sign in:

```bash
semaphore users add --admin --login jane --name "Jane Doe" \
  --email jane@example.com --password 's3cret'
semaphore users change-by-login --login jane --password 'new-s3cret'
semaphore users list
```

See [`semaphore users`](CLI-Users) for every flag, and
[Teams](Teams) for what a role lets a user do once they are in.

> **Warning**
>
> A password on the command line lands in your shell history and in the process list of
> the machine. Use it for the first administrator and for recovery, and change the
> password from the web interface afterwards.

<a id="two-factor-authentication"></a>

## Two-factor authentication

Semaphore supports TOTP: the six-digit codes produced by Google Authenticator, Aegis,
1Password, and similar apps. Administrators configure the Enhanced lifecycle in the
System Information capability panel: `disabled`, `shadow`, `optional`,
selected-required, or required. Enrollment is password-confirmed; provisioning
secrets are encrypted; recovery codes are single-use; and replay protection,
throttling, and session revocation apply throughout the ceremony.

Required mode is blocked until at least one local administrator has an acknowledged,
unused recovery code. External accounts cannot enroll while required mode is active.
The legacy `mfa.totp.enabled` and `mfa.totp.allow_recovery` switches are compatibility
settings; they do not replace lifecycle or enforcement decisions.

Use the host-local recovery command only when the designated administrator cannot
complete the authenticated web ceremony:

```bash
semaphore user totp disable --login jane
```

It resets the affected enrollment and revokes that user's sessions. It never prints a
TOTP provisioning secret or recovery-code hash.

<a id="session-lifetime"></a>

## Session lifetime

Two independent limits expire a login session. The first limit reached requires
another sign-in, regardless of the login method.

The inactivity timeout counts from the last authenticated request. Its default is
168 hours (seven days). Configure both limits in hours:

```yaml
auth:
  session_inactivity_hours: 8
  max_session_life_hours: 12
```

`session_inactivity_hours: 0` retains the seven-day default; it does not disable
inactivity expiry. `max_session_life_hours: 0` disables only the absolute limit.
Positive values must fit a Go duration, at most 2562047 whole hours. Invalid values
are rejected during startup.

The absolute limit counts from sign-in, even when the session remains active.
Background API polling in an open browser tab can refresh activity, so use an
absolute limit when sessions must end on a fixed schedule.

Use `SEMAPHORE_SESSION_INACTIVITY_HOURS` and `SEMAPHORE_SESSION_MAX_LIFE_HOURS`
for environment configuration. See [Configuration reference](Configuration-Reference)
for compatibility and precedence rules. The legacy
`SEMAPHORE_AUTH_MAX_SESSION_LIFE_HOURS` remains a fallback; the new variable wins
when both are set, including an explicit zero. Keep the same policy on every HA node.

<a id="turn-password-sign-in-off"></a>

## Turn password sign-in off

Once an identity provider is configured and you have verified that a real user can
sign in through it, `password_login_disable` rejects ordinary password login:

```json
{
  "password_login_disable": true
}
```

LDAP and OpenID Connect are unaffected. Existing local accounts keep their roles and
history. When an active or selected-user managed LDAP provider designates a recovery
administrator, only that local account can still use password login. Do not rely on
this exception until the managed provider and recovery administrator have been tested.

> **Danger**
>
> This option is honoured immediately. Confirm the managed recovery administrator, a
> second identity-provider path, or the host recovery procedure by performing it before
> you set it. Without the managed recovery exception, recovery means editing the
> configuration file on the server and restarting.

<a id="whats-next"></a>

## What's next

- [LDAP and Active Directory](LDAP) — authenticate against a directory.
- [OpenID Connect](OpenID-Connect) — single sign-on with an identity provider.
- [Security](Security) — hashing parameters, encryption, and hardening.
