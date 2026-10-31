<a id="projects"></a>

A project is the main unit of separation in Semaphore EX. Most execution resources are project-scoped: task templates, tasks, inventories, variable groups, repositories, integrations, schedules, and memberships. Global credentials and runners can be shared through explicit controls; workflows can reference approved template versions from another project.

Projects are independent from one another, so you can use them to organize unrelated systems within a single Semaphore installation: different teams, infrastructures, environments, or applications.

<a id="project-navigation"></a>

## Project navigation

After you open a project, the left sidebar shows the project switcher at the top and all project sections below it. Under the project name you see your role in this project (for example `task_runner`). The role defines which sections you can change; see [Teams](Teams).

![Project dashboard with the History tab](https://raw.githubusercontent.com/wiki/freefair/semaphore-ex/static/assets/project-dashboard-history.webp)

| Section | What it contains |
|---|---|
| **Dashboard** | Tabs [History](Project-History), [Stats](Project-Stats), [Activity](Project-Activity) and, for users with project update permission, [Settings](Project-Settings) |
| **Task Templates** | Definitions of what to run and how: [Task Templates](Task-Templates) |
| **Workflows** | Graphs of templates with approvals and branching: [Workflows](Workflows) |
| **Schedule** | Cron-like schedules for templates: [Schedules](Schedules) |
| **Inventory** | Hosts and connection settings for Ansible, workspaces for Terraform: [Inventory](Inventory) |
| **Variable Groups** | Reusable variables and secrets injected into tasks: [Variable Groups](Variable-Groups) |
| **Key Store** | Encrypted credentials and external secret storages: [Key Store](Key-Store) |
| **Repositories** | Git repositories or local paths with your playbooks and scripts: [Repositories](Repositories) |
| **Integrations** | Incoming webhooks that start tasks: [Integrations](Integrations) |
| **Team** | Members and their roles: [Teams](Teams) |
| **Runners** | Runners attached to this project: [Project runners](Project-Runners) |

The bottom of the sidebar holds the dark mode switch, the language switcher, and your [account menu](Your-Account).

<a id="creating-a-project"></a>

## Creating a project

Project creation is available to administrators. Regular users can create projects only when the server option `non_admin_can_create_project` (`SEMAPHORE_NON_ADMIN_CAN_CREATE_PROJECT`) is enabled, see [Configuration](Configuration).

1. Click the project name at the top of the sidebar and choose **New Project**.
2. Fill in the form:

| Field | Description |
|---|---|
| **Project Name** | Display name of the project. You can change it later in [Settings](Project-Settings). |
| **Max number of parallel tasks** | Optional. How many tasks of this project may run at the same time. Leave it empty for no limit. Tasks above the limit wait in the queue with the status `waiting`. |
| **Demo** | Fills the new project with sample data: a public demo repository, an inventory, a key, and several task templates. Use it to try Semaphore without configuring anything. |

3. Click **Create**.

The user who creates a project becomes its **Owner**.

The same permission controls project restore.
Without it, **New Project** and **Restore project** are hidden from navigation.
For users without project memberships, opening a project entry route shows the no-projects screen with the signed-in account instead of an unusable form.
A user without project memberships can ask an administrator for access.
The API independently rejects unauthorized create and restore requests with HTTP 403.

<a id="switching-between-projects"></a>

## Switching between projects

Click the project name at the top of the sidebar to see all projects you are a member of and switch between them. The last opened project is remembered in your browser.

<a id="backup-and-restore"></a>

## Backup and restore

A project can be exported to a JSON file and imported into the same or another Semaphore instance:

- **Export**: open **Dashboard → Settings** and click **Backup project** (see [Settings](Project-Settings)).
- **Import**: click the project name in the sidebar, choose **Restore project**, and upload the backup file.

Both operations are also available from the command line, see [CLI: Projects](CLI-Projects).

A restore creates the project completely or not at all. When an entry of the file cannot be restored, the new project is deleted again and the error names the entry, for example `error at templates[0]`. If that deletion fails as well, the response names the project that must be deleted by hand.

Semaphore EX exports address project roles by their immutable IDs and restore them with fresh IDs ([ADR-0042](ADR-0042-Multiple-Role-Compatibility)).
Backups exported by Semaphore UI in its format version 2, which refers to roles by slug, can be imported as well. Their template permissions are granted to roles defined in the same file and to the built-in roles only; a role of this instance that merely shares the slug never receives them. Permissions that cannot be assigned this way are not restored. The restore result lists them per role and template, and the dialog lets you assign them to a project, global or built-in role ([ADR-0052](ADR-0052-Upstream-Backup-Format-2-Compatibility)).
Files with a newer format version are rejected.
Integration aliases that are already taken on the instance, for example by the exported project itself, are skipped: an alias is a bearer URL and is never moved to another project.
