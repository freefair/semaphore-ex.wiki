<a id="troubleshooting"></a>

<a id="runner-prints-error-404"></a>

## Runner prints error 404

<a id="how-to-fix"></a>

### How to fix

Check the configured EX server URL, any reverse-proxy subpath, and the server/runner versions. A `404` is a route or proxy issue; a `401` is an authentication failure. Follow [Runner setup](Runners) and [registration](Project-Runner-Registration) for the matching configuration.

---

<a id="gathering-facts-issue-for-localhost"></a>

## Gathering Facts issue for localhost

For [EX containers](Docker-Installation), `localhost` refers to the execution container, not the host running Docker. Verify the inventory connection and Python inside that execution environment.

```
4:10:16 PM
TASK [Gathering Facts] *********************************************************
4:10:17 PM
fatal: [localhost]: FAILED! => changed=false
```

<a id="why-this-happens"></a>

### Why this happens

For more information about localhost use in Ansible, read this article [Implicit 'localhost'](https://docs.ansible.com/ansible/latest/inventory/implicit_localhost.html).

Ansible tries to gather facts locally, but Ansible is located in a limited isolated container which doesn't allow this.

<a id="how-to-fix-this"></a>

### How to fix this

There are two ways:

1. Disable facts gathering:

```yaml
- hosts: localhost
  gather_facts: False
  roles:
    - ...
```

2. Explicitly set the connection type to **ssh**:
```
[localhost]
127.0.0.1 ansible_connection=ssh ansible_ssh_user=your_localhost_user
```
---
<a id="panic-pq-ssl-is-not-enabled-on-the-server"></a>

## panic: pq: SSL is not enabled on the server

This means the PostgreSQL server rejected an SSL connection. It commonly occurs
when Semaphore connects to a local PostgreSQL instance that was deliberately
configured without TLS.

<a id="how-to-fix-this-1"></a>

### How to fix this

For a local, non-TLS PostgreSQL server only, set `sslmode` to `disable`:

```json
{
  "postgres": {
    "host": "127.0.0.1",
    "user": "semaphore",
    "pass": "set-through-your-secret-source",
    "name": "semaphore",
    "options": {
      "sslmode": "disable"
    }
  }
}
```

Do not disable TLS for a remote, shared, or untrusted network connection. Configure
PostgreSQL with a trusted server certificate and use the TLS mode required by your
database driver and deployment policy instead.
---
<a id="fatal-bad-numeric-config-value-0-for-git_terminal_prompt-invalid-unit"></a>

## fatal: bad numeric config value '0' for 'GIT_TERMINAL_PROMPT': invalid unit

This means that you are trying to access a repository over HTTPS that requires authentication.

<a id="how-to-fix-this-2"></a>

### How to fix this

* Go to **Key Store** screen.
* Create a new key `Login with password` type.
* Specify your login for GitHub/BitBucket/etc.
* Specify the password. You can't use your account password for GitHub/BitBucket, you should use a Personal Access Token (PAT) instead of it. Read more [here](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token).
* After creating the key, go to the **Repositories** screen, find your repository and specify the key.

---

<a id="git-clone-or-pull-fails-intermittently"></a>

## Git clone or pull fails intermittently

Task logs may show messages like `Git pull failed (...), retrying in 2s` followed by either success or a final failure after several attempts.

<a id="why-this-happens-1"></a>

### Why this happens

The git server (GitHub, GitLab, Bitbucket, or a self-hosted instance) was temporarily unreachable, returned a transient HTTP error, or the network between Semaphore and the server had a brief outage. Semaphore retries clone and pull operations automatically before failing the task.

<a id="how-to-fix-this-3"></a>

### How to fix this

1. **Transient outages**: Usually resolve on their own. Semaphore retries up to `git_attempts` times (default 4) with exponential backoff between attempts.
2. **Frequent failures**: Increase the attempt budget in your configuration:

```json
{
  "git_attempts": 8
}
```

Or with an environment variable:

```bash
export SEMAPHORE_GIT_ATTEMPTS=8
```

3. **Immediate, consistent failures**: Retries will not help. Check repository URL, branch name, access keys, and network connectivity from the Semaphore server or runner host.

See [Git operations](Configuration-File#git-operations) for details on `git_client` and `git_attempts`.

---

<a id="bash-script-output-is-missing-or-incomplete"></a>

## Bash script output is missing or incomplete

A Bash task finishes successfully but the log shows little or no output from `echo`, `printf`, or other commands — especially when the script exits quickly.

<a id="why-this-happens-2"></a>

### Why this happens

Semaphore captures stdout and stderr from shell commands while they run. Very short scripts can finish before all buffered output is read, so the last lines may be dropped from the task log.

<a id="how-to-fix-this-4"></a>

### How to fix this

1. **Upgrade**: Recent Semaphore versions drain process output before marking a task complete. Update server and runners if you are on an older release.
2. **Flush output in the script** when you need guaranteed delivery:

```bash
#!/bin/bash
echo "Starting deploy"
echo "Done" >&2
```

For critical diagnostics, write to a file inside the repository workspace and `cat` it at the end of the script.
3. **Avoid silent early exit**: Use `set -euo pipefail` and explicit error messages so failures are visible even when output is brief.

---

<a id="unable-to-read-ldap-response-packet-unexpected-eof"></a>

## unable to read LDAP response packet: unexpected EOF

Most likely, you are trying to connect to the LDAP server using an insecure method, although it expects a secure connection (via TLS).

<a id="how-to-fix-this-5"></a>

### How to fix this

For the legacy flat LDAP configuration, enable StartTLS with a valid server
certificate in the trust store:

```json
{
  "ldap_enable": true,
  "ldap_needtls": true
}
```

---

<a id="ldap-result-code-49-invalid-credentials"></a>

## LDAP Result Code 49 "Invalid Credentials"

You have the wrong password or `binddn`.

<a id="how-to-fix-this-6"></a>

### How to fix this

Use `ldapwhoami` tool and check if your binddn works:

```bash
ldapwhoami \
  -H ldaps://ldap.example.com:636 \
  -D "CN=service-account,OU=Service Accounts,DC=example,DC=com" \
  -x \
  -W
```

It will ask interactively for the password and should return code **0** and echo out the **DN** as specified.

You also can read the following articles:
* [ldapsearch: Invalid credentials (49)](https://serverfault.com/q/771549/443463)
* [LDAP configuration in EX](LDAP)

---

<a id="ldap-result-code-32-no-such-object"></a>

## LDAP Result Code 32 "No Such Object"

The directory has no entry at the distinguished name Semaphore asked about. It is
almost always a wrong `ldap_searchdn`, less often a wrong `ldap_binddn`.

<a id="how-to-fix-this-7"></a>

### How to fix this

Check that the search base exists, using the same credentials Semaphore uses:

```bash
ldapsearch \
  -H ldaps://ldap.example.com:636 \
  -D "CN=service-account,OU=Service Accounts,DC=example,DC=com" \
  -b "OU=People,DC=example,DC=com" \
  -x \
  -W \
  -s base
```

- Result code **32** from this command means the base itself does not exist.
  Correct `ldap_searchdn` in `config.json`; a typo in a component such as
  `OU=Users` against an actual `OU=People` is the usual cause.
- Result code **0** means the base is fine and the problem is in
  `ldap_searchfilter`: it matches no entry below that base.

See [LDAP and AD](LDAP) for the meaning of each option.
