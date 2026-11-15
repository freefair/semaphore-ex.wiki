<a id="get-started"></a>

Semaphore EX is a full-featured fork of Semaphore UI with further development.
This guide uses Semaphore EX and a small playbook in your own Git repository to verify a first task.
It requires no external demo project, role download or public ping target.

<a id="1-install-semaphore"></a>

<a id="native-package"></a>

<a id="docker-compose"></a>

<a id="binary-archive"></a>

<a id="kubernetes-with-helm"></a>

## 1. Install Semaphore EX

Use an [EX package](Package-Installation), [EX binary](Binary-Installation), or the container example below.
For Kubernetes deployments, read [Kubernetes installation](Kubernetes-Installation); this project does not publish an EX Helm chart.

Create `compose.yaml`:

```yaml
services:
  semaphore:
    image: ghcr.io/freefair/semaphore-ex:v2.20.24-ex.2.1.11
    restart: unless-stopped
    ports:
      - "127.0.0.1:3000:3000"
    volumes:
      - semaphore-data:/var/lib/semaphore
      - semaphore-config:/etc/semaphore
    environment:
      SEMAPHORE_DB_DIALECT: sqlite
      SEMAPHORE_DB_PATH: /var/lib/semaphore
      SEMAPHORE_ADMIN: admin
      SEMAPHORE_ADMIN_NAME: Admin
      SEMAPHORE_ADMIN_EMAIL: semaphore@example.com
      SEMAPHORE_ADMIN_PASSWORD: ${SEMAPHORE_ADMIN_PASSWORD:?Set an administrator password}
      SEMAPHORE_ACCESS_KEY_ENCRYPTION: ${SEMAPHORE_ACCESS_KEY_ENCRYPTION:?Set an encryption key}
volumes:
  semaphore-data:
  semaphore-config:
```

The tag is a pinned EX release example. Select your intended version from [EX releases](https://github.com/freefair/semaphore-ex/releases).
Provide a strong `SEMAPHORE_ADMIN_PASSWORD` and a stable base64-encoded 32-byte `SEMAPHORE_ACCESS_KEY_ENCRYPTION` through your environment or a local, untracked `.env` file.
Generate an encryption key with `openssl rand -base64 32`; retain it for subsequent starts and backups.
Do not commit either secret to Git.

```bash
docker compose up -d
docker compose logs semaphore
```

The data and configuration volumes preserve the database and generated configuration when the container is recreated.
The loopback port binding is for local access; use [TLS and a reverse proxy](Reverse-Proxy) for remote users.
See [Docker installation](Docker-Installation) for external databases and additional dependencies.

<a id="2-sign-in"></a>

<a id="3-create-a-project"></a>

<a id="4-understand-the-core-concepts"></a>

## 2. Sign in and create a project

1. Open [http://localhost:3000](http://localhost:3000).
2. Sign in as `admin` using the password supplied above.
3. Create a project named `Getting started`. Leave the demo-project option off.

A project holds the repositories, keys, inventories, variables and templates used by its tasks.
The first run below uses the local execution environment; that is the server unless your configuration selects a runner.
Git, Python and Ansible must be available on that execution host. The EX server image supplies the tools used by this example.

<a id="5-connect-the-repository"></a>

<a id="review-the-playbook-in-git"></a>

## 3. Prepare and connect your repository

Create a Git repository in your own Git service, or use an existing automation repository.
Add this file at its root as `get-started.yml`, then commit and push it to the branch you intend to use:

```yaml
- name: Verify Semaphore EX execution
  hosts: all
  gather_facts: false
  tasks:
    - name: Verify the local Ansible connection
      ansible.builtin.ping:
```

This module checks Ansible's execution connection and Python; it does not send an ICMP ping to an external host.
The example requires no Galaxy roles or collections.

In Semaphore EX, open **Repositories → New Repository**:

| Field | Value |
|---|---|
| Name | `Getting started` |
| URL or path | Your repository's clone URL, such as `https://git.example.com/team/automation.git` |
| Branch / Tag | The actual branch containing `get-started.yml` |
| Access Key | A suitable [Key Store](Key-Store) credential, or `None` for a public repository |

The example URL is a placeholder; replace it with your own reachable repository.
Save the Repository. It is cloned or updated on the execution host when the task runs.

<a id="6-add-an-ssh-key-for-a-remote-managed-host"></a>

<a id="7-create-the-ansible-inventory"></a>

## 4. Create a local inventory

Open **Inventory → New Inventory**, name it `Local`, and choose a static Ansible inventory.
Enter:

```ini
[local]
localhost ansible_connection=local
```

No SSH credential is needed for this connection. Save the inventory.
`localhost` means the task's execution host or job container, not your browser's computer.
For later tasks that manage remote hosts, use [Inventory](Inventory) and the appropriate SSH credential instead.

<a id="8-add-a-variable-group-optional"></a>

<a id="9-create-the-ansible-task-template"></a>

<a id="configure-the-template"></a>

## 5. Create the task template

Open **Task Templates → New template → Ansible Playbook**.
If Ansible is not offered, enable it under **New template → Applications** first.
Keep the **Task** type selected and enter:

| Field | Value |
|---|---|
| Name | `First EX task` |
| Repository | `Getting started` |
| Path to playbook file | `get-started.yml` |
| Inventory | `Local` |
| Variable Groups | Leave empty for this example |
| Runner tag | Leave empty unless your deployment explicitly requires a runner |

Enable **Skip Galaxy install** for this playbook and save the template.
[Variable Groups](Variable-Groups), [survey variables](Survey-Variables) and [prompts](Prompts) can be added when your automation needs inputs.

<a id="10-run-the-template-and-inspect-the-task"></a>

<a id="log"></a>

<a id="details-and-summary"></a>

<a id="find-previous-runs"></a>

## 6. Run and verify

1. Open the template and select **Run**.
2. Leave **Dry Run** and **Diff** off.
3. Review the selected execution and start the task.
4. Open **Log** and read the final `PLAY RECAP`.

The expected result for `localhost` is `unreachable=0` and `failed=0` with task status **Success**.
**Details** records the Git revision, user and timing; **Summary** provides the available Ansible result breakdown.
The template's task history retains each run separately.

| Failure | Check |
|---|---|
| Repository clone fails | URL, branch, credential and network access from the execution host |
| `ansible-playbook: command not found` | Installed tools or selected executor image |
| `UNREACHABLE` | Inventory connection and Python on the execution host |
| Playbook not found | File path and committed branch |
| Task waits without starting | Concurrency limits, runner selection and runner availability |

See [Tasks](Tasks), [Execution review](Execution-Review) and [Troubleshooting](Troubleshooting).

<a id="verify-the-archive-against-its-signed-checksum-file-before-continuing"></a>

<a id="11-run-the-task-on-a-schedule"></a>

<a id="what-to-try-next"></a>

## 7. Add automation

After the manual run succeeds:

- Add a [schedule](Schedules), checking its timezone and next run before saving.
- Connect templates with [Workflows](Workflows).
- Start tasks from [Integrations](Integrations) or the [API](API-Guide).
- Add [remote runners](Runners) where execution needs another network or isolated environment.

Before production use, configure TLS, back up the database and encryption keys together, and review [Security](Security), [Configuration](Configuration) and [Upgrading](Upgrading).
