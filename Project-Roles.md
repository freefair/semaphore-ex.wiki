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

The backend owns the assignable permission catalog.
Each catalog entry has a stable ID, English description, project scope, numeric permission bit, and a typed list of capability prerequisites.
The UI reads this catalog instead of maintaining a second checkbox model.

| Stable ID | Permission bit | Meaning |
|---|---:|---|
| `project.tasks.run` | `1` | Run project tasks |
| `project.settings.update` | `2` | Update project settings |
| `project.resources.manage` | `4` | Create, update, and delete project resources |
| `project.members.manage` | `8` | Manage project members and custom roles |
| `project.resources.view` | `16` | View project resources |
| `project.read` | `1048576` | Read project-wide resource collections |
| `workflow.approve` | `2097152` | Be eligible for workflow approval, subject to approval policies |

The `project_roles` capability gates every custom-role read and mutation.
The clean-room Enhanced implementation exposes read and write access as active.
The unwired upstream compatibility provider returns `unavailable`, and its role controller preserves the existing empty or not-found responses without accessing a repository.

## Built-in Compatibility

Built-in roles remain deterministic and are not converted into custom-role rows.
The complete masks include workflow, credential, policy, task-group, project-read, and workflow-approval permissions.
Workflow policies and explicit template denies still restrict access.

| Built-in role | Effective permission bits |
|---|---:|
| Owner | `4194303` |
| Manager | `4194293` |
| Task Runner | `3182001` |
| Guest | `3178544` |

Clients continue sending the built-in slugs `owner`, `manager`, `task_runner`, and `guest` when assigning those roles.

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

Repository access is the first complete resource path using the new view permission.
`GET /api/project/{project_id}/repositories` requires both `project.read` and `project.resources.view`, including direct API calls.
Without project-wide read, template and workflow lists expose only objects the member may read through an explicit grant, still constrained by template denies and workflow policies.
Repository mutations continue requiring `project.resources.manage`, so a resource-viewer role can list repositories but receives `403` when attempting to create, update, or delete one.
A role without the view bit receives `403` for the list route as well.

Membership mutation checks the resulting effective permissions inside the same serialized SQL boundary.
Removing, deleting, or demoting the final member with `project.members.manage` returns `LAST_PROJECT_ADMINISTRATOR`, including when a system administrator makes the request.
The invariant recognizes both the Owner built-in role and custom administrative roles.

Role create, update, delete, assignment, member add, and member removal pass through the Enhanced project audit middleware.
Audit outcomes distinguish allowed, denied, and failed operations and contain project-scoped role or membership targets without request-body data.
The existing event log remains active for project membership mutations.

## User Interface

The implementation reuses the existing Roles and Team pages.
The Roles page reads the permission catalog, uses immutable IDs for edit and delete actions, sends revisions, and shows a permission-denied state for direct navigation without member-management access.
The Team page selects multiple built-in or custom roles as chips and displays their combined project permissions. Rapid edits are queued with revision protection.
The Roles tab and repository navigation are hidden when the corresponding backend permission is absent.

No new navigation hierarchy, settings page, or alternate role editor is introduced.
This keeps the shared UI close to upstream while making backend enforcement authoritative.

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
