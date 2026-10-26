<a id="task-templates"></a>

A task template defines what to run and how: the application, the repository and the file to execute, the inventory, variable groups, credentials, and the options a user may change when starting a task. Every [task](Tasks) is created from a template.

Templates support the following applications:

* [Ansible](Ansible)
* [Terraform/OpenTofu](Terraform-and-OpenTofu) and [Terragrunt](Terragrunt)
* [Shell](Bash-Scripts)
* [PowerShell](PowerShell)
* [Python](Python)

Administrators can enable or disable applications and add their own, see [Applications](Applications).

<a id="template-list"></a>

## Template list

The **Task Templates** section lists all templates of the project.

![Template list](https://raw.githubusercontent.com/wiki/freefair/semaphore-ex/static/assets/templates-list.webp)

| Column | Content |
|---|---|
| **Name** | Template name with the application icon. The **play** button starts a new task. |
| **Version** | The latest build version for build and deploy templates, otherwise the result icon of the last task. |
| **Status** | Status badge of the last task, or *Not launched*. |
| **Last Task** | Number of the last task and who started it. |
| **Playbook** | The file the template runs. |
| **Inventory**, **Variable Groups**, **Repository** | Resources attached to the template. |

The tabs above the list are [views](Template-Views): named groups of templates. The gear icon in the top right corner lets you choose which columns are shown. Click the arrow on the left of a row to expand the latest tasks of that template.

![Expanded template row](https://raw.githubusercontent.com/wiki/freefair/semaphore-ex/static/assets/templates-list-expanded.webp)

<a id="template-page"></a>

## Template page

Click a template name to open its page. The button in the top right corner starts a task (**Run**, **Build**, or **Deploy** depending on the type), **Stop all** stops every running or queued task of the template.

| Tab | Content |
|---|---|
| **Tasks** | Tasks of this template with a **rerun** button in every row. |
| **Details** | The playbook, type, inventory, variable groups, and repository, plus the task status chart with the same filters as [Stats](Project-Stats). |
| **Workspaces** | Terraform, OpenTofu, and Terragrunt templates only: the list of workspaces, see [Workspaces](Terraform-Workspaces). |

![Template details](https://raw.githubusercontent.com/wiki/freefair/semaphore-ex/static/assets/template-details.webp)

<a id="template-types"></a>

## Template types

| Type | Purpose |
|---|---|
| **Task** | A plain run. The default type. |
| **Build** | Produces an artifact and assigns it an auto-incremented version. |
| **Deploy** | Deploys a version produced by a build template. |

Build and deploy templates and the `semaphore_vars` they pass to playbooks are described in [Build and deploy templates](Build-and-Deploy-Templates).

<a id="template-form"></a>

## Template form

Users with the required template creation or edit permissions (including built-in **Manager** and **Owner** roles) can create and edit templates with **New Template** and the pencil icon. The form is organized in the following groups. Fields marked with an application name appear only for that application.

<a id="common-fields"></a>

### Common fields

| Field | Description |
|---|---|
| **Name** | Required. Template name. |
| **Description** | Optional text shown under the name. |
| **App** | Application to run. |
| **Repository** | Repository with the playbook or script, see [Repositories](Repositories). |
| **Branch** | Git branch to check out. Empty means the branch configured in the repository. Shared-checkout repositories always use their repository branch. |
| **Playbook / Script filename** | Path to the file relative to the repository root. For Terraform apps: the subdirectory with the configuration. |
| **Different working directory** | Run the tool from another directory of the repository. |
| **Inventory** | Ansible inventory, or a workspace for Terraform apps. |
| **Variable Groups** | One or more variable groups whose variables and secrets are injected into the task, see [Variable Groups](Variable-Groups). |
| **Vault password** (Ansible) | Keys used to unlock Ansible Vault, see [Multiple vault passwords](Ansible#multiple-vault-passwords). |
| **View** | Which [view](Template-Views) tab shows the template. |
| **CLI args** | Extra command line arguments as a JSON array, for example `["-vvv"]`. |

<a id="type-specific-fields"></a>

### Type-specific fields

| Field | Type | Description |
|---|---|---|
| **Start Version** | Build | The first version to assign, for example `1.0.0`. |
| **Build Template** | Deploy | The build template whose artifacts this template deploys. |
| **Autorun** | Deploy | Start a deploy automatically after every successful build. |

<a id="advanced-options"></a>

### Advanced options

| Field | Description |
|---|---|
| **Allow parallel tasks** | Let several tasks of this template run at the same time, see [Parallel tasks](#parallel-tasks). |
| **Alerts**, **Send on success**, **Send on error** | Whether notifications are sent for tasks of this template and on which results. Notifications also require **Allow alerts for this project** in [project settings](Project-Settings). |
| **Runner tags** | Require matching runner placement tags, see [Project runners](Project-Runners) and [tag placement](Project-Runner-Placement). |
| **Executor image** | Container image for Docker and Kubernetes runners, see [Executor image](#executor-image-docker-and-kubernetes-runners). |
| **Issue JWT to task runner**, **JWT audience**, **JWT TTL** | Give the task a signed token, see [Task JWTs](Task-JWTs). |
| **Auto-run task if new git commit have been found** | Poll the repository at the given interval and start a task when the branch moves. |
| **Survey variables** | Inputs the user fills in when starting a task, see [Survey variables](Survey-Variables). |

<a id="prompts"></a>

### Prompts

Prompts are checkboxes that let the user change built-in options in the New Task dialog: branch, inventory, CLI arguments, and, for Ansible, limit, tags, skip tags, debug level, and Galaxy installation. See [Prompts](Prompts).

<a id="application-options"></a>

### Application options

- **Ansible**: limit, tags, skip tags, and Galaxy installation options, see [Ansible](Ansible).
- **Terraform/OpenTofu/Terragrunt**: auto approve and backend override, see [Terraform/OpenTofu](Terraform-and-OpenTofu) and [HTTP backend](Terraform-State-Backend).

---

## Cross-project template sharing

Resource managers can publish an immutable template version and create a grant
for a destination project through the API. The destination must accept the grant
before a workflow can use it. Reference and execute are separate operations;
revoking or deleting a grant prevents subsequent use through that grant.

| Operation | Project-scoped endpoint |
|---|---|
| Publish or list versions | `POST` / `GET /api/project/{project_id}/templates/{template_id}/versions` |
| Offer a grant | `POST /api/project/{project_id}/templates/{template_id}/cross-project-grants` |
| List grants | `GET /api/project/{project_id}/cross-project-template-grants` |
| Accept or revoke | `POST /api/project/{project_id}/cross-project-template-grants/{grant_id}/accept` or `/revoke` |
| Inspect references | `GET /api/project/{project_id}/cross-project-template-grants/{grant_id}/references` |

Use the workflow editor's granted-template selection to pin the approved source
version. Source template edits do not silently update an existing pinned
reference. See [Workflows](Workflows) and the [API reference](API-Guide).

## Find a template

Use **Search templates** above the existing template table to filter the
templates you are allowed to see. Matching is case-insensitive and checks the
template name, description, playbook, and runner tags. Characters such as `%`
and `_` are treated as ordinary text rather than wildcards.

The result count and matching field update after a short pause in typing. The
matched text is highlighted without changing the available Run or navigation
actions. Press `/` while focus is outside another input to focus the search,
press Escape or use the clear action to restore the original list, and use the
browser Back and Forward actions to revisit searches stored in the URL.

Search applies the same template permissions as the ordinary list. A result
count therefore includes only templates that the current user can read.

---

<a id="parallel-tasks"></a>

## Parallel tasks

By default, tasks from the same template execute sequentially. To allow concurrent runs of the same template, enable the "Allow parallel tasks" option in the template settings.

<a id="executor-image-docker-and-kubernetes-runners"></a>

## Executor image (Docker and Kubernetes runners)

When a project runner uses the **Docker** or **Kubernetes** executor, each task normally runs in the default job image configured on the runner (for example `registry.example.com/automation/job:approved`). You can override that image per template.

1. Open the template settings
2. Set **Executor image** to the container image reference (for example `my-registry/ansible:2.16` or `registry.example.com/automation/job:approved`)
3. Save the template

**Behavior**:
- Only **Docker** and **Kubernetes** runner executors honor this field; the local executor ignores it
- Leave the field empty to use the runner's default image from `runner.executor.docker.image` or `runner.executor.k8s.image`
- Clearing the field in the UI removes the override

**Use cases**:
- Templates that need a different toolchain (older Ansible, a specific Terraform version, extra OS packages baked into a custom image)
- Isolated images for security-sensitive templates without changing the runner-wide default

See [Runner configuration](Configuration) for default image settings and [Project runners](Project-Runners) for executor setup.


## Repository path suggestions

The template path field accepts a manually typed path, including one absent from suggestions. Refresh suggestions after selecting a repository and branch. Suggestions follow the template application: Ansible offers YAML playbooks, Bash `.sh`, Python `.py`, and PowerShell `.ps1`. Custom applications may select any file.

Terraform, OpenTofu, Terragrunt and Pulumi offer directories. Use `.` for the repository root, or type a path ending in `/` to list its next level. Each suggestion list contains at most 30 entries; a missing suggestion does not make a manually entered path invalid. Hidden tooling directories are excluded, and directory traversal stays within the repository. Ansible also excludes its conventional roles, variable and template directories.

Repository access uses the existing project permissions and configured credentials. Local repository listings do not require decrypting an unused remote credential.

## Branch overrides with a shared checkout

For a repository with **Single checkout for all templates** enabled, the repository
branch indicator is read-only and task branch overrides are disabled. The Run dialog
uses the template's safe repository policy field; it does not require permission to
read repository details. An authorized execution preview becomes stale if the repository's
sharing policy changes before submission.

Template-scoped readers can open the template list and detail without repository
collection access. Repository names remain unavailable without that permission.
Inventory, environment and view reads retain their existing project-member rules;
scoped runners can use the inventory overrides enabled by their template.

A template saved while sharing is active clears its inactive branch override settings.
Repository settings and runtime branch enforcement remain authoritative for direct API
calls and older stored templates. See [Repositories](Repositories#shared-checkout-for-large-repositories).

Direct template API writes must explicitly clear `git_branch` and set
`allow_override_branch_in_task` to false while the repository is shared; otherwise
validation rejects the write. The form performs this normalization on save.

## Task JWT policy in template forms

Create, edit and copy dialogs use the task JWT policy loaded for the signed-in application. When issuance is enabled, the form exposes its audience and TTL controls and the configured maximum TTL hint. Task-group controls and template permissions continue to apply. These tokens are for task execution; browser sessions remain separate.
