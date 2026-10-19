<a id="teams"></a>

In Semaphore EX, every project is associated with a **Team**. Only team members and admins can access the project. Each member has one or more built-in or custom roles. Project permissions combine the grants of those roles; an explicit template deny still takes precedence.

Built-in roles can be extended with [custom roles](#extended-rbac-enterprise) that grant additional, fine-grained permissions on specific templates.

> **Tip**
>
> To avoid losing access to a project, it's recommended to have at least two team members with the <b>Owner</b> role.

The **Team** section of a project has two tabs: **Members** with users and their roles, and **Roles** with custom roles.

![Team members](https://raw.githubusercontent.com/wiki/freefair/semaphore-ex/static/assets/team-members.webp)

<a id="built-in-roles"></a>

## Built-in roles

The four built-in roles are:

- **Owner**
- **Manager**
- **Task Runner**
- **Guest**

Below are detailed descriptions of each role and its permissions.

<a id="owner"></a>

### Owner

- **Full permissions**<br />
  Owners can do anything within the project, including managing roles, adding/removing members, and configuring any project settings.

- **Multiple owners**<br />
  A project can have multiple Owners, ensuring there is more than one person with full privileges.

- **Restrictions on self-removal**<br />
  Removing or demoting a member cannot leave the project without an effective administrator. This includes administrative custom roles and applies even to requests from a system administrator.

- **Managing other owners**<br />
  Owners can manage (including remove or change roles of) all team members, including other Owners.

<a id="manager"></a>

### Manager

- **Broad project control:** Managers have almost the same permissions as Owners, allowing them to handle most day-to-day tasks and manage the project environment.

- Managers **cannot**:
  - Remove the project.
  - Manage project members or roles unless another assigned role grants `project.members.manage`.

- **Typical use case:** Assign the Manager role to senior team members who need extensive access but don't require the authority to delete the project or manage Owners.

<a id="task-runner"></a>

### Task Runner

- **Run tasks:** Task Runners can execute any task template that exists within the project.

- **Read-only for other resources:** While they can run tasks, they only have read‐only access to other resources such as inventory, variables, repositories, etc.

- **Typical use case:** Developers or QA engineers who need to trigger and monitor tasks but do not need the ability to modify project settings or manage team membership.

<a id="guest"></a>

### Guest

- **Read-only access:** Guests have read-only access to all project resources (e.g., viewing logs, inventories, dashboards).

- **No write permissions:** They cannot modify settings, run tasks, or change roles.

- **Typical use case:** Stakeholders or other collaborators who only need to view project status and details without making changes.

---

<a id="extended-rbac-enterprise"></a>

## Extended RBAC

> **Info**
>
> Extended RBAC is included in this product.

Extended RBAC layers additional permissions on top of the four built-in roles. The built-in roles themselves are unchanged. If you do not define custom roles, the built-in roles continue to govern project access.

With Extended RBAC, custom roles can grant individual project-wide permissions. You can also grant a role permissions on selected task templates. This lets you give a team member access to the templates they need without promoting them to a higher built-in role.

<a id="custom-roles"></a>

### Custom roles

A custom role is a named set of permissions. A member can hold a custom project role on its own or together with other roles.

Custom roles are available at two scopes:

- **Global roles** are defined at the instance level and delegate bounded system administration independently of project membership.
- **Project roles** are defined inside a single project and are available only within that project.

<a id="permission-levels"></a>

### Permission levels

Custom roles grant permissions at two levels:

- **Project-wide permissions** extend a user's access throughout a project. You choose these when you create the role.
- **Template permissions** control actions on one task template. You choose these on that template's **Permissions** tab after adding the role to the template.

<a id="create-a-custom-role"></a>

### Create a custom role

Choose the scope before opening the role form.

<a id="global-role"></a>

#### Global role

Global roles are created once and assigned directly to users. They grant only the selected system permissions; they do not grant project membership or project access. A built-in administrator or a delegated user with global role-management permission can create them.

Open the bottom-left admin menu and select **Roles**.

On the instance-wide list of roles, select **New Role**.

![Open Roles from the administrator menu, then select New Role](https://raw.githubusercontent.com/wiki/freefair/semaphore-ex/static/assets/custom-roles-navigation-to-new-role-annotated-v4.png)

<a id="project-role"></a>

#### Project role

Project roles are available only in the project where they are created. Members with `project.members.manage`, including Owners, can create them. Manager alone does not include this permission.

1. Open the project and go to **Team** > **Roles**.
2. Select **New Role**.

The **Roles** tab is empty until the first project role is created. It lists all project roles and contains the **New Role** button.

![Custom roles](https://raw.githubusercontent.com/wiki/freefair/semaphore-ex/static/assets/custom-roles-navigation-to-new-role-annotated-v4.png)

<a id="configure-a-custom-role"></a>

### Configure a custom role

Both paths open the same role form. Configure the role to match the access your team member needs.

![New Role dialog with fields and permission checkboxes](https://raw.githubusercontent.com/wiki/freefair/semaphore-ex/static/assets/custom-roles-global-role-form.jpg)

| Field | Description |
| --- | --- |
| **Name** | A human-readable label for the role. |
| **Slug** | A unique technical identifier used to reference the role. Use lowercase letters, numbers, underscores, or hyphens, for example `release_operator`. |
| **Permissions** | The project-wide or global permissions granted by the role, according to its scope. |

<a id="project-wide-permissions"></a>

#### Project-wide permissions

Choose only the project-wide permissions that the role needs:

| Permission | Description |
| --- | --- |
| **Can run project tasks** | Run project tasks. |
| **Can update project** | Edit basic project information in **Dashboard** > **Settings**. |
| **Can manage project resources** | Manage project resources, such as task templates, repositories, inventory, environments, Key Store entries, schedules, integrations, and runners. This is project-wide access. It cannot be limited to individual non-template resources. |
| **Can manage project users** | Manage project membership and role assignments. |

Project-wide permissions cannot be limited to a single inventory, repository, environment, or Key Store entry. Task templates are the only resource type that supports granular role assignments.

> **Template-only access**
>
> To create a granular role that adds access only to selected task templates, leave every project-wide permission unchecked. The role then adds no project-wide permissions of its own. Add it to the required templates and choose only the actions that role needs there.

Select **Save** when the role configuration is ready.

<a id="configure-access-to-specific-task-templates"></a>

### Configure access to specific task templates

Template permissions add access on selected task templates. The example below uses a custom role with no project-wide permissions. This least-privilege configuration is useful when a team member needs only selected template actions. You can also add template permissions to a role that already grants project-wide access.

**Open the required template**

1. Open **Task Templates** and select the target template.
2. Open the **Permissions** tab.

The **Permissions** tab lists the roles already added to the template.

![Role permissions](https://raw.githubusercontent.com/wiki/freefair/semaphore-ex/static/assets/custom-roles-template-permissions-annotated.png)

**Add the role and grant template permissions**

1. Select **Add Role** and choose the custom role to add to this template.
2. Set each template action to **Inherit**, **Allow**, or **Deny**.

This example uses a previously created role with no project-wide permissions. You can choose any custom role that is available in the project.

![Template permissions dialog with the required controls highlighted](https://raw.githubusercontent.com/wiki/freefair/semaphore-ex/static/assets/custom-roles-template-permissions-annotated.png)

To grant the same role access to additional templates, repeat these steps for each template.

> **Existing project access**
>
> **Inherit** follows the project role. **Allow** adds the action for this template, while **Deny** removes it for this template even when the project role grants the corresponding broad permission.

<a id="assign-a-custom-role-in-a-project"></a>

### Assign a custom role in a project

After creating and configuring a project role, assign it to the required team member:

1. Open the project and go to **Team**.
2. Select the role field next to the required member.
3. Select one or more roles. Each selection is saved in order; stale changes are rejected rather than overwriting another administrator.

Assign global roles from the existing global **Users** dialog. Global assignments are separate from project membership.

### Assign roles from LDAP groups

Enhanced administrators can map an LDAP group to an explicit global role or project role from the existing LDAP panel in **System Information**.
Configure the provider's group search base, static user and group filters, immutable group identity attribute, membership attribute, and maximum nested depth before adding mappings.

Select **Preview** to read the directory without changing access.
Review additions, removals, unresolved users or groups, collisions, and protected-administrator blockers before selecting **Apply**.
If the directory or mapping configuration changes after preview, Semaphore rejects the stale apply and requires a new preview.

LDAP reconciliation owns only the assignments it creates.
It does not remove a matching role assigned manually, and a directory outage retains the last known managed grants while recording stale reconciliation history.
Nested groups are supported to the configured depth, including cyclic directory graphs.

### Assign roles from OIDC groups

The instance **Roles → Mappings** tab provides a project-focused mapping editor.
Mapped roles appear as locked chips in **Team**, with provider and group provenance.
Those OIDC-managed memberships cannot be changed or removed through Team; use
the identity-provider group or mapping instead. Deleting a mapping revokes its
owned grants atomically unless it would remove the final effective administrator.
See [OIDC group mapping](OIDC-Group-Mapping#roles-page-compatibility-mappings).


Enhanced administrators can map one configured OIDC group-claim value to an explicit global role or project role from the existing enhanced panel in **System Information**.
The provider must define `group_claim_path`; matching remains case-sensitive unless `group_claim_case_insensitive` is enabled for that provider.

Enter only the selected scalar or string-array group values in **Redacted claim preview** and choose a user.
The preview shows additions, removals, unknown values, collisions, and protected-administrator blockers without accepting or displaying a raw ID token, access token, or unrelated claims.
The mappings take effect when the user next completes a successful OIDC login.

OIDC reconciliation replaces only assignments owned by the same provider and mapping set.
Manual grants, LDAP-managed grants, and grants owned by another OIDC provider remain untouched.
If the configured claim is absent, the provider's `group_claim_missing_policy` decides whether existing managed access is preserved or cleared.

### Delete an assigned role

Deleting an assigned role first shows its affected members, projects, and template grants.
**Delete with assignments** explicitly removes the manual references together with the role.
A member with another role remains in the project; a member with no remaining role is removed.
The final effective project or global administrator remains protected.
Directory-owned roles must be reconciled through their mapping instead.
Global-role deletion refuses project membership references, so global role administration cannot silently remove project access.

<a id="not-currently-supported"></a>

### Not currently supported

- **Granular permissions for non-template resources.** Only templates can be governed by custom roles at the individual-resource level today.

---

<a id="managing-team-members"></a>

## Managing team members

Project membership changes require **Manage project members and roles**.
An Owner has that permission; a custom role can delegate it explicitly.
A Manager role alone does not grant membership administration.

- **Add members:** Choose a user and an initial role. Email invitations offer the built-in roles supported by that workflow.
- **Change roles:** Select one or more roles in the member's role field. Empty role sets are rejected; use member removal instead.
- **Concurrent edits:** Changes carry the observed membership revision. A stale edit is rejected and the authoritative membership is reloaded.
- **Remove members:** A permitted administrator may remove a membership only if another effective project administrator remains.
- **Directory-managed grants:** LDAP/OIDC reconciliation owns its grants. Manual changes do not silently replace those grants.


---

<a id="best-practices"></a>

## Best practices

1. **Maintain redundancy:** Assign the **Owner** role to at least two people to ensure continuous access and prevent a single point of failure.
2. **Follow the principle of least privilege:**
   - Give team members the minimum role necessary for their tasks.
   - Use **Task Runner** or **Guest** roles for those who only need limited permissions.
   - Prefer [custom roles](#extended-rbac-enterprise) to grant access to specific templates instead of elevating a member's built-in role.
3. **Review membership regularly:**
   - As team structures change, re‐evaluate roles.
   - Revoke access or downgrade roles for users who no longer need high‐level privileges.
4. **Use managers for day-to-day administration:**
   - Reserve the Owner role for a smaller group with ultimate authority.
   - Delegate routine project management tasks to Managers to reduce the risk of accidental major changes or project deletions.

---

<a id="frequently-asked-questions"></a>

## Frequently asked questions

<a id="1-can-an-owner-remove-another-owner"></a>

### 1. Can an Owner remove another Owner?

Yes, an Owner can remove or change the role of any other Owner, unless they are the only remaining Owner in the project.

<a id="2-who-can-delete-the-project"></a>

### 2. Who can delete the project?

Only **Owners** can delete a project.

<a id="3-can-managers-add-or-remove-other-managers"></a>

### 3. Can Managers add or remove other Managers?

A Manager role alone cannot manage members. Membership changes require an Owner role or an explicit custom grant of **Manage project members and roles**.

<a id="4-what-happens-if-i-remove-all-owners-by-accident"></a>

### 4. What happens if I remove all Owners by accident?

Semaphore EX prevents a change that would remove the last effective project administrator. An administrative custom role can satisfy this invariant; a system administrator does not bypass it.

<a id="5-can-guests-run-tasks"></a>

### 5. Can Guests run tasks?

No. Guests have read‐only access and cannot trigger or manage tasks. A [custom role](#extended-rbac-enterprise) can grant a Guest permission to run individual templates.

<a id="6-do-custom-roles-replace-the-built-in-roles"></a>

### 6. Do custom roles replace the built-in roles?

A member can hold built-in roles, custom roles, or both. Project grants combine across those roles. Explicit template denies remain authoritative.

<a id="7-is-extended-rbac-available-in-the-community-edition"></a>

### 7. Is Extended RBAC included in this product?

Yes. Extended RBAC is included without subscription or entitlement checks.
