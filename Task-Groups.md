Task groups coordinate templates that share a constrained resource, such as a Terraform state. They are available from the project sidebar in Semaphore EX v2.20.0-ex.2.1.1.

## Configure a group

1. Open **Task groups** in the owning project.
2. Create a group with a descriptive name and a concurrent execution limit. Use `1` to serialize access to one state.
3. Optionally select allowed runners. An empty selection adds no restriction to normal runner placement.
4. Add explicit project grants if templates in other projects must use the same limit.
5. Edit each participating template and search for the group in its group selector. Templates may select up to 16 groups.

The list includes groups owned by the current project and groups explicitly shared with it. The ownership indicator explains why a shared group may be read-only. Create, update, delete and share operations require their respective permissions in the owning project; write access to a receiving project alone is insufficient.

## Multiple groups and runner selection

Every selected group applies. A task starts only when every group has capacity. While waiting it reserves no group partially, so tasks cannot form a circular wait by holding different groups. Limits apply across projects and HA server nodes.

Allowed runner sets must have an intersection. Template runner tags, or inventory tags when the template inherits them, must also match. A contradictory definition is rejected. A temporarily unavailable compatible runner causes waiting rather than a fallback outside the restrictions. A group can explicitly select a runner even when that runner is not the ordinary default.

For example, group **Production state** can allow one execution and runners A or B. Group **Runner B workloads** can allow two executions on runner B. A template selecting both runs on B and occupies capacity in both groups.

## Stopping Terraform

Terraform keeps backend state locking enabled. A Stop request interrupts Terraform gracefully and waits for process exit and cleanup, including backend unlock. Stopping executions retain their group capacity. A timeout or lost runner connection does not prove that execution ended. Investigate the actual runner before removing a backend lock.

External applies do not participate in Semaphore EX task groups. Keep backend locking enabled for every writer, including workstation commands.

## API

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/project/{project_id}/task_groups` | List owned and shared groups |
| POST | `/api/project/{project_id}/task_groups` | Create an owned group |
| GET | `/api/project/{project_id}/task_groups/{group_id}` | Read a visible group |
| PUT | `/api/project/{project_id}/task_groups/{group_id}` | Replace an owned group configuration |
| DELETE | `/api/project/{project_id}/task_groups/{group_id}` | Delete an unreferenced owned group |
| GET | `/api/project/{project_id}/task_groups/runners` | List safe runner selection metadata |

PUT and DELETE include the last observed `revision`. PUT is a full replacement: send `name`, `description`, `max_parallel_tasks`, `runner_ids`, and `shared_project_ids`; omitting grants clears them. Template mutations use `task_groups` as a list of existing group IDs. Individual task requests cannot override those bindings.

Import and restore of templates containing group bindings require explicit remapping support; unsupported imports are rejected rather than dropping restrictions.

See [ADR 0023](ADR-0023-Task-Groups-and-Terraform-Shutdown) for the admission and shutdown contract.
