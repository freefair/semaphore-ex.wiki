<a id="projects"></a>

A project is the main unit of separation in Semaphore UI. Every resource you work with belongs to exactly one project: task templates, tasks, inventories, variable groups, keys, repositories, integrations, schedules, runners, and team members.

Projects are independent from one another, so you can use them to organize unrelated systems within a single Semaphore installation: different teams, infrastructures, environments, or applications.

<a id="project-navigation"></a>

## Project navigation

After you open a project, the left sidebar shows the project switcher at the top and all project sections below it. Under the project name you see your role in this project (for example `task_runner`). The role defines which sections you can change; see [Teams](User-Guide-Team).

![Project dashboard with the History tab](https://raw.githubusercontent.com/wiki/freefair/semaphore-ex/static/assets/project-dashboard-history.webp)

| Section | What it contains |
|---|---|
| **Dashboard** | Tabs [History](User-Guide-Projects-History), [Stats](User-Guide-Projects-Stats), [Activity](User-Guide-Projects-Activity) and, for project owners, [Settings](User-Guide-Projects-Settings) |
| **Task Templates** | Definitions of what to run and how: [Task Templates](User-Guide-Task-Templates) |
| **Workflows** | Graphs of templates with approvals and branching: [Workflows](User-Guide-Workflows) |
| **Schedule** | Cron-like schedules for templates: [Schedules](User-Guide-Schedules) |
| **Inventory** | Hosts and connection settings for Ansible, workspaces for Terraform: [Inventory](User-Guide-Inventory) |
| **Variable Groups** | Reusable variables and secrets injected into tasks: [Variable Groups](User-Guide-Environment) |
| **Key Store** | Encrypted credentials and external secret storages: [Key Store](User-Guide-Key-Store) |
| **Repositories** | Git repositories or local paths with your playbooks and scripts: [Repositories](User-Guide-Repositories) |
| **Integrations** | Incoming webhooks that start tasks: [Integrations](User-Guide-Integrations) |
| **Team** | Members and their roles: [Teams](User-Guide-Team) |
| **Runners** | Runners attached to this project: [Project runners](User-Guide-Projects-Runners) |

The bottom of the sidebar holds the dark mode switch, the language switcher, and your [account menu](User-Guide-Account).

<a id="creating-a-project"></a>

## Creating a project

Project creation is available to administrators. Regular users can create projects only when the server option `non_admin_can_create_project` (`SEMAPHORE_NON_ADMIN_CAN_CREATE_PROJECT`) is enabled, see [Configuration](Admin-Guide-Configuration).

1. Click the project name at the top of the sidebar and choose **New Project**.
2. Fill in the form:

| Field | Description |
|---|---|
| **Project Name** | Display name of the project. You can change it later in [Settings](User-Guide-Projects-Settings). |
| **Max number of parallel tasks** | Optional. How many tasks of this project may run at the same time. Leave it empty for no limit. Tasks above the limit wait in the queue with the status `waiting`. |
| **Demo** | Fills the new project with sample data: a public demo repository, an inventory, a key, and several task templates. Use it to try Semaphore without configuring anything. |

3. Click **Create**.

The user who creates a project becomes its **Owner**.

<a id="switching-between-projects"></a>

## Switching between projects

Click the project name at the top of the sidebar to see all projects you are a member of and switch between them. The last opened project is remembered in your browser.

<a id="backup-and-restore"></a>

## Backup and restore

A project can be exported to a JSON file and imported into the same or another Semaphore instance:

- **Export**: open **Dashboard → Settings** and click **Backup project** (see [Settings](User-Guide-Projects-Settings)).
- **Import**: click the project name in the sidebar, choose **Restore project**, and upload the backup file.

Both operations are also available from the command line, see [CLI: Projects](Reference-Cli-Projects).
