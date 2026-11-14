<a id="custom-project-roles"></a>

Semaphore EX lets a project administrator define project-scoped roles, assign one or more to a project member, and enforce their combined permissions at the backend API boundary.
The unwired upstream compatibility implementation retains shared interfaces and built-in roles. It is not a supported product edition.

- [Permission Contract](#permission-contract)
- [Built-in Compatibility](#built-in-compatibility)
- [Persistence and Concurrency](#persistence-and-concurrency)
- [HTTP Contract](#http-contract)
- [Enforcement and Audit](#enforcement-and-audit)
- [User Interface](#user-interface)
- [Verification](#verification)

## Permission Contract

The backend owns the assignable permission catalog (`GET /api/project/{project_id}/roles/permissions`, and `GET /api/roles/project-permissions` for the project part of global roles).
Each entry has a stable ID, an English description, a resource `group` and an `action`; both are empty strings for permissions that do not belong to a resource type.
The UI reads this catalog instead of maintaining a second checkbox model.

Project resources are granted per resource type and action. This was decided for the UX overhaul under [ADR 0061](ADR-0061-Usable-UX-Over-Minimal-UI-Change), choosing the safest model over the simplest:

| Stable ID | Group | Action | Meaning |
|---|---|---|---|
| `project.templates.view` | `templates` | `view` | View templates |
| `project.templates.create` | `templates` | `create` | Create templates |
| `project.templates.update` | `templates` | `update` | Update templates |
| `project.templates.delete` | `templates` | `delete` | Delete templates |
| `project.inventories.view` | `inventories` | `view` | View inventories |
| `project.inventories.create` | `inventories` | `create` | Create inventories |
| `project.inventories.update` | `inventories` | `update` | Update inventories |
| `project.inventories.delete` | `inventories` | `delete` | Delete inventories |
| `project.repositories.view` | `repositories` | `view` | View repositories |
| `project.repositories.create` | `repositories` | `create` | Create repositories |
| `project.repositories.update` | `repositories` | `update` | Update repositories |
| `project.repositories.delete` | `repositories` | `delete` | Delete repositories |
| `project.access_keys.view` | `access_keys` | `view` | View access key metadata |
| `project.access_keys.create` | `access_keys` | `create` | Create access keys |
| `project.access_keys.update` | `access_keys` | `update` | Update access keys |
| `project.access_keys.delete` | `access_keys` | `delete` | Delete access keys |
| `project.access_keys.use` | `access_keys` | `use` | Use access keys in task configuration and execution |
| `project.environments.view` | `environments` | `view` | View variable groups |
| `project.environments.create` | `environments` | `create` | Create variable groups |
| `project.environments.update` | `environments` | `update` | Update variable groups |
| `project.environments.delete` | `environments` | `delete` | Delete variable groups |
| `project.schedules.view` | `schedules` | `view` | View schedules |
| `project.schedules.create` | `schedules` | `create` | Create schedules |
| `project.schedules.update` | `schedules` | `update` | Update schedules |
| `project.schedules.delete` | `schedules` | `delete` | Delete schedules |
| `project.integrations.view` | `integrations` | `view` | View integrations |
| `project.integrations.create` | `integrations` | `create` | Create integrations |
| `project.integrations.update` | `integrations` | `update` | Update integrations |
| `project.integrations.delete` | `integrations` | `delete` | Delete integrations |
| `project.views.view` | `views` | `view` | View template views |
| `project.views.create` | `views` | `create` | Create template views |
| `project.views.update` | `views` | `update` | Update template views |
| `project.views.delete` | `views` | `delete` | Delete template views |

`project.access_keys.use` is separate from managing keys: it lets a role select keys in task configuration and execution without seeing or changing them.

The remaining project and workflow permissions:

| Stable ID | Group | Action | Meaning |
|---|---|---|---|
| `project.tasks.run` | `` | `` | Run project tasks |
| `project.read` | `` | `` | Read project |
| `workflow.approve` | `` | `` | Approve workflows |
| `project.settings.update` | `` | `` | Update project settings |
| `project.members.manage` | `` | `` | Manage project members and roles |
| `workflow.view` | `` | `` | View workflows and workflow runs |
| `workflow.edit` | `` | `` | Create and edit workflows |
| `workflow.start` | `` | `` | Start workflows |
| `workflow.stop` | `` | `` | Stop workflow runs |
| `workflow.administer` | `` | `` | Administer workflows |
| `project.credentials.granted.list` | `` | `` | List safe metadata for granted global credentials |
| `project.credentials.granted.consume` | `` | `` | Use granted global credentials at runtime |
| `project.deployment_windows.override` | `` | `` | Override a blocked deployment window with an emergency reference |
| `project.policy_guardrails.manage` | `` | `` | Manage project policy guardrails |
| `project.policy_guardrails.rollback` | `` | `` | Rollback project policy guardrails with a break-glass reason |
| `project.task_groups.read` | `` | `` | List task concurrency groups available to this project |
| `project.task_groups.create` | `` | `` | Create project-owned task concurrency groups |
| `project.task_groups.update` | `` | `` | Update project-owned task concurrency groups |
| `project.task_groups.delete` | `` | `` | Delete project-owned task concurrency groups |
| `project.task_groups.share` | `` | `` | Grant other projects access to task concurrency groups |

The coarse IDs `project.resources.view` and `project.resources.manage` are retired. Role writes that name them are refused with `400`.

### Masks and permission ID lists

Permissions are stored as a bit mask that now uses bits up to 2^54.
Browsers parse JSON numbers as doubles, which drop the low bits of such masks, and their bitwise operators work on 32 bits.
Every response that carries a project mask therefore also carries `permission_ids` in catalog order: the current user's role (`GET /api/project/{project_id}/role`), project members, and project and global roles.
Role create and update accept `permission_ids`; when present they are authoritative, unknown or retired IDs and a contradicting `permissions` mask return `400` naming the cause.
Numeric masks stay for existing clients. A legacy mask that still carries a coarse bit is expanded to the complete fine-grained set wherever it enters (role writes and reads, restore, import, resolution); upstream checks of the coarse bit mean the complete historic set.

The `project_roles` capability gates every custom-role read and mutation.
The clean-room Enhanced implementation exposes read and write access as active.
The unwired upstream compatibility provider returns `unavailable`, and its role controller preserves the existing empty or not-found responses without accessing a repository.

## Built-in Compatibility

Built-in roles remain deterministic and are not converted into custom-role rows. They carry the fine-grained resource permissions:

| Built-in role | Resource permissions | All permissions |
|---|---|---:|
| Owner | every view, create, update and delete, and using keys | 53 |
| Manager | as Owner | 51 |
| Task Runner | every view | 17 |
| Guest | every view | 11 |

Read `permission_ids` of `GET /api/project/{project_id}/roles/all` for the exact lists; numeric masks are not a stable reference.
Workflow policies and explicit template denies still restrict access.
Clients continue sending the built-in slugs `owner`, `manager`, `task_runner`, and `guest` when assigning those roles.

Migration `v2.20.18-ex1.3` maps every stored custom role to the equivalent fine-grained set and restores the original masks on rollback.
It grants view permissions exactly where an old route allowed the read, so no assignment gains or loses access.

## Persistence and Concurrency

EX migration `2.20.1-ex1.28` adds immutable `role_id` and revision fields to project roles and memberships.
The adapted upstream migration `2.20.12` adds the plural assignment relation while retaining those identities and revisions.
Existing project-role slugs are copied into `role_id`, existing custom-role assignments are linked within their project, and project custom roles receive the explicit view permission.
The legacy slug remains an internal compatibility key and is not editable through the custom-role UI.

Display names are unique within one project but may be reused in another project.
Every role lookup, update, delete, and assignment includes the current project ID.
A role from another project therefore behaves as absent rather than becoming assignable by ID or legacy slug.

Role and membership updates use compare-and-swap revisions.
Exactly one concurrent writer can advance a revision; stale updates return a conflict and do not overwrite the winning value.
Normal deletion refuses an assigned role.
An explicit force request removes manual assignments and template grants transactionally, updates surviving membership projections and revisions, and refuses directory-protected references or removal of the last effective administrator.

Rollback of `2.20.12` refuses multiple-role or directory-provenance state that the previous layout cannot represent.
A representable singleton membership retains its immutable identity through rollback and re-upgrade. Built-in template grants return to canonical slug references without losing their allow or deny masks. Migration preflight refuses unknown or out-of-scope legacy references before modifying schema; correct those invalid references before upgrading.

## HTTP Contract

All routes require an authenticated project member.
Custom-role routes additionally require `project.members.manage` and the `project_roles` capability.

| Operation | Route | Success |
|---|---|---:|
| List project roles | `GET /api/project/{project_id}/roles` | `200` |
| List permission catalog | `GET /api/project/{project_id}/roles/permissions` | `200` |
| Read own project role | `GET /api/project/{project_id}/role` | `200` |
| Create role | `POST /api/project/{project_id}/roles` | `201` |
| Read role | `GET /api/project/{project_id}/roles/{role_id}` | `200` |
| Update role | `PUT /api/project/{project_id}/roles/{role_id}` | `200` |
| Delete role | `DELETE /api/project/{project_id}/roles/{role_id}?revision={revision}` | `204` |
| List assignable project roles | `GET /api/project/{project_id}/roles/all` | `200` |
| Assign role to member | `PUT /api/project/{project_id}/users/{user_id}` | `204` |
| Read effective member permissions | `GET /api/project/{project_id}/users` | `200` |

Create accepts only a display name and numeric permission bitset:

```json
{
  "name": "Resource viewer",
  "permissions": 1048592
}
```

Update includes the immutable ID and current revision:

```json
{
  "id": "role_0123456789abcdef0123456789abcdef",
  "name": "Resource operator",
  "permissions": 1048596,
  "revision": 1
}
```

Single-role assignment accepts the built-in slug or immutable custom-role ID in `role` and includes the current membership revision:

```json
{
  "role": "role_0123456789abcdef0123456789abcdef",
  "revision": 3
}
```

Multiple-role assignment sends `roles` instead of `role`, with the observed membership revision:

```json
{
  "roles": ["task_runner", "deployment-reviewer"],
  "revision": 3
}
```

The role set must contain at least one valid role.
Use role slugs returned by the assignable-role endpoint; ambiguous or out-of-scope references fail.
The response contains a `roles` array; the singular compatibility field is populated only for a single role.
Member responses expose `role_id`, `revision`, and `effective_permissions` in addition to the existing role field.
The singular role field contains the immutable role ID for one custom assignment and is empty for multiple assignments.
The current-member role response additionally exposes `role_name` for one role while preserving its compatibility identity in `role`.

| Status | Stable code or meaning |
|---:|---|
| `400` | Invalid role reference, unknown permission bit, or missing delete revision |
| `403` | Missing project permission or unavailable capability |
| `404` | Role is absent from the current project |
| `409` | `PROJECT_ROLE_REVISION_CONFLICT`, `PROJECT_ROLE_ASSIGNED`, `PROJECT_MEMBERSHIP_REVISION_CONFLICT`, or `LAST_PROJECT_ADMINISTRATOR` |

## Enforcement and Audit

Every guarded project route requires its specific permission; a router walk in the tests fails when a guarded route has no entry in the permission matrix.
Reads keep the boundaries they had before the split: GET and HEAD below a project need `project.read`, template, workflow and view lists follow membership and template grants, and environments, keys, schedules, integrations, repositories and inventory hosts additionally need their view permission.
Template-scoped routes merge only that template's view, run, update and delete permissions into the request, so a template grant never reaches another resource type.

Membership mutation checks the resulting effective permissions inside the same serialized SQL boundary.
Removing, deleting, or demoting the final member with `project.members.manage` returns `LAST_PROJECT_ADMINISTRATOR`, including when a system administrator makes the request.
The invariant recognizes both the Owner built-in role and custom administrative roles.

Role create, update, delete, assignment, member add, and member removal pass through the Enhanced project audit middleware.
Audit outcomes distinguish allowed, denied, and failed operations and contain project-scoped role or membership targets without request-body data.
The existing event log remains active for project membership mutations.

## User Interface

- Roles are edited in a matrix of resource types (rows) and actions (columns), with the remaining project and workflow permissions below it, for project roles and for the project part of global roles. The form sends `permission_ids` only.
- The Roles tab lists custom roles and, read-only, the built-in roles. Generated role IDs are not shown.
- The Team page shows each member's permissions grouped by resource, says that roles combine, and reports a role change in the member's row. "Show effective permissions" lists every effective permission with the role that grants it, including roles from directory group mappings (`GET /api/project/{project_id}/users/{user_id}/effective-permissions`).
- Navigation shows each page to the people the server lets read it; list pages offer create, edit and delete according to the permission of their own resource type.
- A permission has one name everywhere: "Task Templates: View" in the matrix, the summaries and the effective view.

Global delegation and per-template inherit, allow, and deny evaluation are documented separately in [Global and Template Roles](Global-Template-Roles).

See [ADR 0042](ADR-0042-Multiple-Role-Compatibility) for the upstream migration adaptation and retained EX contracts.

## Verification

Run the focused backend and edition contracts with:

```bash
go test ./db ./db/sql ./api/projects ./api ./pro_interfaces -count=1
(cd pro && go test ./api ./pkg/features -count=1)
(cd test/edition-contract/enhanced && go test ./api ./pkg/features -count=1)
```

Run the UI contract, targeted lint, and production build with:

```bash
cd web
NODE_OPTIONS=--localstorage-file=/tmp/semaphore-ui-test-localstorage \
  yarn test:unit tests/unit/project-roles.spec.js
node_modules/.bin/eslint \
  src/App.vue src/lib/constants.js src/lib/project-permissions.js \
  src/components/ItemListPageBase.js src/components/EditRoleForm.vue \
  src/components/TeamMenu.vue src/components/TeamMemberForm.vue \
  src/views/Roles.vue src/views/project/Team.vue src/views/project/Invites.vue \
  src/lang/en.js tests/unit/project-roles.spec.js
VUE_APP_OUTPUT_DIR=/tmp/semaphore-project-roles-build yarn build
```

Browser acceptance uses two project members.
An administrator creates and assigns a viewer role, the viewer lists repositories, a direct mutation is denied, and demoting the final project administrator is rejected.

See [Workflow grants and read permissions](ADR-0056-Workflow-Grants-and-Read-Permissions) for the stable EX bit mapping and backup compatibility.
