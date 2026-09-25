## Quick start

1. Open a project and choose **Inventory**. Click an inventory name, or choose
   **View hosts** in its edit dialog.
2. Click **Refresh inventory**, select an Ansible task template for its execution
   context, and continue through the normal execution review. This operation
   resolves the inventory without running the playbook.
3. Open **Hosts** to search host names and inventory names, filter by inventory,
   or turn inventory grouping on and off.
4. Expand a host to see its recorded task history. **Task output** opens the
   normal task dialog, including the complete task log and execution details.

## Inventory membership

Semaphore EX resolves membership before normal Ansible playbook execution and
when an explicit refresh is requested. It uses the selected template's
repository, environment, credentials, vaults, inventory, and executor.
Static INI, static YAML, inventory files, scripts, and installed inventory
plugins are interpreted by Ansible in that context.

The displayed list is the last successfully resolved inventory, with its
resolution time. It includes hosts excluded from a particular playbook by its
host pattern or task limit. A failed or interrupted resolution does not replace
the previous complete list. The inventory detail page identifies failed
resolution attempts and links to the task.

Inventory variables are not displayed. The host view contains host names and
group membership; passwords, hostvars, and raw inventory diagnostics are not
included in the inventory result.

## Task history

Each host history shows the task, start time, status, and whether it was started
by a user, schedule, integration, or workflow run. The output action opens the
whole task log, which can contain results for other hosts in the same run.

History requires an actual structured Ansible host result and a recorded
inventory identity. Membership alone does not mean a task executed on that
host. Older reviewed runs can appear when their immutable execution snapshot
records the inventory. Runs with insufficient historical data are not guessed
from the template's current settings or unstructured log text.

Identical host aliases in different inventories retain their inventory context.
They are not automatically treated as the same physical machine. Task
retention also removes snapshots associated with the removed tasks; this view
does not maintain an independent asset registry.

## Access and executors

Viewing host data requires project-resource access and permission to read the
task template and, where applicable, workflow that produced the data. Refresh
uses normal task start permissions, reviews, and runner selection.

Local, Docker, and Kubernetes executors use the same bundled resolver. Remote
runners must explicitly advertise inventory-refresh support. An older runner
is rejected for a refresh rather than allowed to execute the playbook by
ignoring an unknown parameter. Upgrade the runner before retrying.

Cross-project workflow inventory membership is not attributed to the consumer
project. Terraform, OpenTofu, and Terragrunt workspaces do not have Ansible host
membership.

See [Inventory](Inventory), [Tasks](Tasks), and the
[inventory snapshot design](Inventory-Host-Snapshots).
