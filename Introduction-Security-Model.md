<a id="security-model"></a>

Semaphore holds the credentials to your infrastructure and runs code against it. Two
properties follow from that, and both shape every other decision on this page:
**secrets must never travel back to a browser**, and **anyone who can start a task
can run code on the machines that task reaches**.

This page explains the model. For the settings that implement it, see
[Security](Admin-Guide-Security).

<a id="trust-boundaries"></a>

## Trust boundaries

| Boundary | Crossed by | Protected by |
|---|---|---|
| Browser ↔ server | Sessions, API tokens | TLS, secure cookies, [reverse proxy](Admin-Guide-Reverse-Proxy) |
| Server ↔ database | All persistent state | Network restriction; secrets encrypted before they are written |
| Server ↔ runner | Job payloads, including secrets | HTTPS and a per-runner bearer token |
| Task ↔ managed hosts | Your automation | The keys you gave the template |

A task is on the far side of every one of those boundaries. It receives the secrets
it needs in its environment, and from that moment the code in your repository decides
what happens to them.

<a id="identity"></a>

## Identity

Users authenticate in one of three ways, and all three end in the same session:

- **Local accounts.** Passwords are hashed with Argon2id (bcrypt before 2.20, upgraded
  on first login). TOTP two-factor authentication can be required.
- **[LDAP or Active Directory](Admin-Guide-Authentication-Ldap).** The directory verifies the password;
  Semaphore keeps only the account.
- **[OpenID Connect](Admin-Guide-Authentication-Openid).** The provider authenticates and Semaphore
  maps claims onto users.

Non-interactive access uses **API tokens** created by a user, carrying that user's
permissions. Runners do not use user identity at all: they authenticate with their own
registration-issued token.

Tasks can carry identity too. With [task JWTs](User-Guide-Task-Templates-Jwt) a run
receives a short-lived signed token naming the project, template, and user, which an
external secret store can verify instead of you storing a long-lived credential.

<a id="authorization"></a>

## Authorization

Two levels exist and they are independent.

**Server level.** An administrator manages users, global runners, and server settings.
Being a server administrator does not by itself grant membership in a project.

**Project level.** Each member holds one role in each project:

| Role | May |
|---|---|
| **Owner** | Everything in the project, including members and deletion. |
| **Manager** | Run tasks and manage resources and templates. |
| **Task Runner** | Run existing tasks. |
| **Guest** | Read project resources. |

This table describes the baseline built-in roles.
Semaphore includes [custom roles](User-Guide-Team) when those four are too
coarse. They remain authorization controls: a custom role grants only its
explicit server, project, or template permissions, including an explicit
template-run grant for a Guest when configured.

The line that matters for security runs between **Task Runner** and **Manager**.
A Manager can change what a template executes, and therefore can run arbitrary code
with that project's credentials. A Task Runner can start only existing templates
unless an explicit custom role grant, template prompt, or survey variable widens that
boundary deliberately.

<a id="secrets"></a>

## Secrets

Secret values — SSH private keys, passwords, tokens, secret variables — are encrypted
with the key in `access_key_encryption` before being stored, so a database dump alone
does not disclose them. APIs do not return persisted credential values; the UI shows
that a secret is set, not what it is. The authenticated, reauthenticated TOTP
enrollment ceremony is a narrow exception: it returns its owner's one-time provisioning
URI and recovery codes, which must not be logged.

Secrets reach a task through its environment at the moment it starts. This is why
task output is worth treating as sensitive: a playbook that prints a variable prints
it into a log that other project members can read.

If you would rather not hold the secrets at all,
[external secret storages](User-Guide-Key-Store) keep values in HashiCorp Vault
or OpenBao and fetch them per run. The selected provider and its availability are
still enforced by server-side configuration and authorization.

<a id="executing-untrusted-code"></a>

## Executing untrusted code

With the default setup, a task is a process on the Semaphore server with the server's
file system and network access. That is appropriate when everyone who can edit a
template is already trusted with the server.

When they are not, move execution away from the server:

- A [runner](Admin-Guide-Runners) puts tasks on a different machine, so compromising a
  task does not compromise the web service or the database.
- The **Docker** or **Kubernetes** executor gives each job a fresh container or Pod
  and applies the configured restricted execution policy. That reduces cross-run and
  host exposure, but the runner host, Docker daemon or Kubernetes cluster, image
  allow-list, mounts, and network policy remain part of the operator's trust boundary.
- Separate projects with separate keys mean a task can only reach what its own project's
  credentials allow.

> **Warning**
>
> A repository that a project member can change is code that will run with that
> project's credentials. Protect the branch a template builds from, or point templates
> at a branch only reviewers can write to.

<a id="what-is-left-to-you"></a>

## What is left to you

Semaphore is self-hosted, so parts of the model are yours to supply:

- TLS in front of the service, whether built in or from a [reverse proxy](Admin-Guide-Reverse-Proxy).
- Network restriction of the database and of the server's admin surface.
- Backups of the database and of `access_key_encryption` — the second is useless
  without the first, and the first is unreadable without the second.
- Keeping the version current. Report vulnerabilities to the repository maintainers through a private GitHub vulnerability report.

<a id="whats-next"></a>

## What's next

- [Security](Admin-Guide-Security) — the concrete settings, hashing parameters, and hardening steps.
- [Architecture](Introduction-Architecture) — the components these boundaries separate.
- [Teams](User-Guide-Team) — assigning roles in a project.
