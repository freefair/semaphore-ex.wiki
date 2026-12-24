<a id="inventory"></a>

![Inventory list](https://raw.githubusercontent.com/wiki/freefair/semaphore-ex/static/assets/inventory-list.webp)

An Inventory is a file that contains a list of hosts Ansible will run plays against.
An Inventory also stores variables used by playbooks. The web editor supports static INI and YAML inventories; file inventories can use formats or executable inventory plugins supported by the installed Ansible environment.
More information about Inventories can be found in the [Ansible Documentation.](https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html)

Semaphore EX can either read an Inventory from a file on the server that the Semaphore user has read access to, or a static Inventory that is edited via the web GUI.
Each Inventory also has at least one credential tied to it.
The user credential is required, and is what Ansible uses to log into hosts for that Inventory. Sudo credentials are used for escalating privileges on that host.
It is required to have a user credential that is either a username with a login, or SSH configured in the Key Store to create an Inventory.
Information about credentials can be found in the [Key Store](Key-Store) section of this site.

## Viewing hosts

Click an inventory name to open its details, or choose **View hosts** in the
edit dialog. The page shows the last successfully resolved hosts and groups.
**Refresh inventory** resolves it using a selected Ansible task template's
execution context without running the playbook. Normal task runs also update
membership automatically.

The project **Hosts** view adds search, inventory grouping, and per-host task
history with trigger information and access to task output. See [Hosts](Hosts)
for freshness, permissions, executor support, and historical-data coverage.

<a id="inventory-types"></a>

## Inventory types

| Type | Description |
|---|---|
| `static` | Inventory in INI format edited in the web UI. |
| `static-yaml` | Inventory in YAML format edited in the web UI. Use it for plugin inventories such as [NetBox](NetBox-Inventory) or [Consul](Consul-Inventory). |
| `file` | Path to an inventory file. The path must be relative and remain inside the selected repository, or the template repository when none is selected. To read a server-local file, create a local repository pointing to its containing directory and select it. |
| `terraform-workspace`, `tofu-workspace`, `terragrunt-workspace` | Not an Ansible inventory: a workspace for [Terraform/OpenTofu](Terraform-Workspaces) and [Terragrunt](Terragrunt) templates. |

Only a `file` inventory keeps an inventory repository association. Changing to
another type clears that association when saving, in both the editor and API.
Execution also ignores inactive repository references in older records and reviewed
task snapshots. Their unused repository credentials are neither resolved nor sent
to runners; file inventories retain their normal repository and credential checks.
Static inventories are materialized separately for each task so one task's cleanup
cannot remove another task's inventory. Container tasks receive the same content
inside their private bundle.

<a id="creating-an-inventory"></a>

## Creating an Inventory

1. Click on the Key Store tab and confirm you have a key that is a login_password or ssh type
2. Click on the Inventory tab and click New Inventory
3. Name the Inventory and select the correct user credential from the dropdown. Select the correct sudo credential, if needed
4. Select the Inventory type
  * If you select file, select its repository and enter a relative path, for example `inventory/linux-hosts.yaml`. For `/etc/ansible/hosts`, create a local repository at `/etc/ansible`, select it and enter `hosts`.
  * If you select static or static-yaml, paste in or type your Inventory into the form
5. Click Create.

<a id="updating-an-inventory"></a>

## Updating an Inventory

1. Click on the Inventory tab
2. Click the Pencil Icon next to the Inventory you want to edit
3. Make your changes
4. Click Save

<a id="deleting-an-inventory"></a>

## Deleting an Inventory

Before you remove an Inventory, you must remove all resources tied to it.
If you are not sure which resources are being used in an environment, follow steps 1 and 2 below. It will show you which resources are being used, with links to those resources.

1. Click on the Inventory tab
2. Click the trash can icon next to the Inventory
3. Click Yes if you are sure you want to remove the Inventory

## File-path validation

Create, update and execution reject absolute inventory paths and paths that leave the repository, including Windows and POSIX interpretations of backslashes. Previously stored invalid paths must be corrected before their next run.

When `dirs.repos` is configured, local repositories must lie within that directory. The same check applies to template and inventory repositories before local or container preparation. Leaving it empty retains unrestricted local repository locations. These are lexical path checks, not a filesystem sandbox or a symlink-containment guarantee. Task code and local repository content remain trusted operator inputs.

See [ADR 0067](ADR-0067-Inventory-Path-Validation).
