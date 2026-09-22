<a id="prompts"></a>

Prompts are predefined flags and options specific to each template type that you can enable to allow runtime customization. Unlike [Survey Variables](Survey-Variables) which are custom fields you create, prompts are built-in options that correspond to specific CLI flags for Ansible, Terraform, and other tools.

This feature allows you to:
- Override template defaults at runtime
- Target specific hosts or resources
- Control execution behavior with CLI flags
- Pass runtime options via API calls or schedules

<a id="prompts-vs-survey-variables"></a>

## Prompts vs. Survey Variables

| Feature | Prompts | Survey Variables |
|---------|---------|-----------------|
| **Definition** | Predefined template-specific options | Custom fields you create |
| **Examples** | Ansible: `--limit`, `--tags`<br/>Terraform: workspaces, `-destroy` | Environment name, version number, custom parameters |
| **Configuration** | Enable via checkboxes in template | Add in template settings with name and type |
| **Passed as** | Typed task parameters or built-in options | App-specific extra variables, or process environment when configured |

**Prompts** are standardized options built into Semaphore for specific tools, while **Survey Variables** are flexible custom fields you define yourself.

<a id="ansible-prompts"></a>

## Ansible Prompts

For Ansible playbook templates, you can enable prompts for the following CLI options:

<a id="limit"></a>

### Limit

Enable the `--limit` prompt to specify which hosts to target when running the playbook.

**CLI equivalent**: `ansible-playbook playbook.yml --limit webservers`

**Use cases**:
- Run playbook on a subset of inventory hosts
- Target specific servers for deployment
- Test changes on a single host before rolling out

**Example**:
- Your inventory contains 50 web servers
- Enable the Limit prompt
- When running the task, specify `web-01.example.com` to target only that server
- Or specify `webservers:&production` to target production web servers

<a id="tags"></a>

### Tags

Enable the `--tags` prompt to run only tasks with specific tags.

**CLI equivalent**: `ansible-playbook playbook.yml --tags deploy,restart`

**Use cases**:
- Execute only specific parts of a playbook
- Run deployment steps without configuration tasks
- Quickly restart services without full playbook execution

**Example**:
```yaml
---
- hosts: all
  tasks:
    - name: Install packages
      apt:
        name: nginx
      tags: install

    - name: Deploy application
      copy:
        src: app.tar.gz
        dest: /opt/app/
      tags: deploy

    - name: Restart service
      service:
        name: nginx
        state: restarted
      tags: restart
```

Enable the Tags prompt and enter `deploy,restart` to skip the installation step.

<a id="skip-tags"></a>

### Skip Tags

Enable the `--skip-tags` prompt to skip tasks with specific tags.

**CLI equivalent**: `ansible-playbook playbook.yml --skip-tags testing,debug`

**Use cases**:
- Skip optional tasks in production
- Exclude debug or testing tasks
- Bypass time-consuming tasks when not needed

**Example**: Using the playbook above, enable Skip Tags and enter `install` to skip package installation and only run deployment and restart tasks.

<a id="skip-galaxy-install"></a>

### Skip Galaxy install

Enable the prompt to let the user skip the `ansible-galaxy install` step for roles and collections when running the task.

**Use cases**:
- Requirements are already installed in the runner image
- Save time on repeated runs when nothing changed in `requirements.yml`

<a id="force-galaxy-install"></a>

### Force Galaxy install

There is no dedicated Force Galaxy prompt in this version.
To change installation flags, configure the template's separate Galaxy role/collection arguments; `--force` is an installation argument rather than a task `params.force_galaxy_install` field.
See [Galaxy requirements](Ansible#galaxy-requirements) for the supported install behavior.

<a id="enabling-ansible-prompts"></a>

### Enabling Ansible Prompts

To enable Ansible prompts:

1. Go to **Task Templates** and select your Ansible template
2. Look for the **Ansible Prompts** section in template settings
3. Enable checkboxes for the prompts you want:
   - ☐ **Limit** - Enable `--limit` flag
   - ☐ **Tags** - Enable `--tags` flag
   - ☐ **Skip Tags** - Enable `--skip-tags` flag
   - ☐ **Debug** - Enable verbosity (`-v`) selection
   - ☐ **Skip Galaxy install** - Allow skipping `ansible-galaxy install`
   - ☐ **Dry Run** - Show `--check` (shown by default unless hidden)
   - ☐ **Diff** - Show `--diff` (shown by default unless hidden)
4. Save the template

![](https://raw.githubusercontent.com/wiki/freefair/semaphore-ex/static/assets/ansible_2.png)

Enabled fields appear in the task and schedule forms.
For API calls, use the typed `params` members described below.
Debug supports levels 1–6, defaults to 4 when unspecified/less than 1, and caps larger values at 6.
Limit, Tags and Skip Tags are lists; add each value with the form picker.

<a id="terraformopentofu-prompts"></a>

## Terraform/OpenTofu Prompts

Terraform, OpenTofu and Terragrunt task forms expose `plan`, `destroy`, `auto_approve`, `upgrade` and `reconfigure`.
Workspace selection uses the task inventory/workspace ID rather than an app `params.workspace` member.

| Task option | Effect |
|---|---|
| Plan | Complete after planning, without apply |
| Destroy | Add `-destroy` to the execution arguments |
| Auto Approve | Apply after a successful plan when the template allows it, or when template auto-approve is already enabled |
| Upgrade | Add `-upgrade` to init |
| Reconfigure | Use `-reconfigure` instead of the default `-migrate-state` during init |

<a id="workspace-selection"></a>

### Workspace Selection

Select which Terraform workspace to use for the task execution.

**CLI equivalent**: `terraform workspace select staging`

**Use cases**:
- Manage multiple environments (dev, staging, production)
- Separate state files for different configurations
- Test infrastructure changes in isolation

**Setup**:
1. Create workspaces in the template's **Workspaces** tab
2. The workspace selector automatically appears in the task form
3. Users choose the target workspace when running tasks

See [Terraform Workspaces](Terraform-Workspaces) for detailed setup.

<a id="destroy-flag"></a>

### Destroy Flag

Enable the `-destroy` flag to tear down infrastructure.

**CLI equivalent**: `terraform apply -destroy`

**Use cases**:
- Clean up temporary test environments
- Decommission infrastructure
- Remove specific resources

**Important**: This is a destructive operation. Use with caution and consider requiring confirmation in your workflows.

<a id="migrate-state-flag"></a>

### Migrate State Flag

The task form exposes **Reconfigure**, not a separate Migrate State checkbox.
During init, `params.reconfigure: true` selects `-reconfigure`; otherwise Semaphore adds `-migrate-state`.
Use the mode appropriate to the reviewed backend change and retain a state backup before moving state.

<a id="enabling-terraform-prompts"></a>

### Enabling Terraform Prompts

The task form presents the five Terraform-family options above.
Template settings control whether task-level Auto Approve is honored and can enable Auto Approve as a template default.
Without plan-only mode, no changes, or effective Auto Approve, execution waits for confirmation after planning.
Executor restrictions also apply; the [Kubernetes executor](Kubernetes-Executor#lifecycle-and-logs) requires plan-only or auto-approve execution.

<a id="bash-powershell-and-python-prompts"></a>

## Bash, PowerShell, and Python Prompts

For Bash, PowerShell, and Python templates, prompts are minimal as most customization is handled through [Survey Variables](Survey-Variables).

Available prompts are:

- CLI args
- Branch

These template types benefit more from custom Survey Variables for passing parameters to scripts.

<a id="using-prompts"></a>

## Using Prompts

<a id="manual-task-execution"></a>

### Manual Task Execution

When running a task from a template with prompts enabled:

1. Click **Run** on the template
2. A form appears with enabled prompt fields
3. Fill in values for the prompts you want to use (optional fields can be left empty)
4. Click **Run Task**

The task executes with the allowed prompt values mapped to the corresponding execution options.

<a id="api-calls"></a>

### API Calls

To pass prompt values via API, include them in the request payload:

**Ansible request body** for `POST /api/project/{project_id}/tasks`:

```json
{
  "template_id": 123,
  "params": {
    "limit": ["webservers"],
    "tags": ["deploy", "restart"],
    "skip_tags": ["testing"],
    "debug": true,
    "debug_level": 2,
    "dry_run": true,
    "diff": true,
    "skip_galaxy_install": false
  }
}
```

`limit`, `tags` and `skip_tags` belong inside `params` and must be arrays of strings.
A comma-separated string is not the API shape.
The executor joins each list into the corresponding tool flag.
If an override is disabled, the template's value remains effective; an enabled override with an empty array clears that template list.
Debug and Skip Galaxy respect their template controls; hidden Dry Run/Diff flags are not added.

**Terraform/OpenTofu/Terragrunt request body:**

```json
{
  "template_id": 124,
  "inventory_id": 7,
  "params": {
    "plan": true,
    "destroy": false,
    "auto_approve": false,
    "upgrade": false,
    "reconfigure": false
  }
}
```

`inventory_id` identifies the selected workspace/inventory.
Common task fields include `git_branch` and `arguments`; `arguments` is a JSON-encoded array string, such as `"[\"--flag\"]"`, and is honored only when template argument overrides are enabled.
Use normal authentication and project task-start permissions for the endpoint.

<a id="scheduled-tasks"></a>

### Scheduled Tasks

Schedules can include prompt values to customize automated task execution:

**Example**: Schedule with Ansible prompts
- Daily deployment schedule with `limit: "production"` and `tags: "deploy"`
- Weekly maintenance schedule with `tags: "updates,cleanup"`

Configure prompt values in the schedule settings so each scheduled run uses the specified options.

<a id="integrations-and-webhooks"></a>

### Integrations and Webhooks

Integration extractors can target task parameters (`params`) or environment extra variables.
Preserve the target parameter type: an Ansible limit/tag extractor must yield an array, while a boolean Terraform parameter needs a boolean.
An extracted branch string is not automatically converted into a host policy or the top-level `git_branch` field.
Use the integration's configured task defaults for top-level task fields.

See [Integrations](Integrations) for webhook configuration.

<a id="best-practices"></a>

## Best Practices

<a id="enable-only-necessary-prompts"></a>

### Enable only necessary prompts

Each enabled prompt adds a field to the task form. Only enable prompts that users will actually need to customize.

✅ **Good**: Enable Limit for operations teams who need to target specific hosts
❌ **Bad**: Enable all prompts "just in case"

<a id="combine-with-survey-variables"></a>

### Combine with Survey Variables

Use prompts for tool-specific CLI options and Survey Variables for custom parameters:

**Example Ansible template:**
- **Prompts**: Limit (which hosts), Tags (which tasks)
- **Survey Variables**: `app_version` (which version), `enable_rollback` (custom logic)

<a id="document-api-usage"></a>

### Document API usage

If templates are triggered via API, document which prompts are available and their expected format:

```json
{
  "template_id": 123,
  "params": {
    "limit": ["webservers:&production"],
    "tags": ["deploy"]
  }
}
```

<a id="use-limit-for-safe-testing"></a>

### Use Limit for safe testing

Always test potentially destructive playbooks with the Limit prompt first:

1. Enable Limit prompt in template
2. First run: Specify `limit: "test-server-01"` to test on one host
3. Verify success
4. Second run: Specify `limit: "production"` to roll out to all hosts

<a id="validate-prompt-combinations"></a>

### Validate prompt combinations

Some prompt combinations may not make sense. Add documentation or validation:

- Using `--tags deploy` with `--skip-tags deploy` conflicts
- Specifying both workspace and destroy flag requires extra caution

<a id="common-use-cases"></a>

## Common Use Cases

<a id="gradual-rollout-with-limit"></a>

### Gradual Rollout with Limit

Deploy to production gradually using Ansible Limit:

1. Run 1: `limit: "web-01.example.com"` - Deploy to one server
2. Monitor for issues
3. Run 2: `limit: "webservers:&canary"` - Deploy to canary servers
4. Validate metrics
5. Run 3: `limit: "webservers:&production"` - Full rollout

<a id="selective-execution-with-tags"></a>

### Selective Execution with Tags

Use Tags to run only specific parts of a playbook:

**Morning**: `tags: "deploy"` - Deploy new version
**Afternoon**: `tags: "config"` - Update configuration
**Evening**: `tags: "restart"` - Restart services with new config

<a id="environment-management-with-workspaces"></a>

### Environment Management with Workspaces

Use Terraform workspace selection for environment management:

- **Development**: Select `dev` workspace - cheaper resources, faster iteration
- **Staging**: Select `staging` workspace - production-like for testing
- **Production**: Select `prod` workspace - full production infrastructure

<a id="cleanup-with-destroy"></a>

### Cleanup with Destroy

Use Terraform destroy for temporary infrastructure:

1. Create test environment: Run with workspace `test-branch-123`
2. Run integration tests
3. Clean up: Run with destroy flag enabled and workspace `test-branch-123`

<a id="troubleshooting"></a>

## Troubleshooting

<a id="prompt-values-ignored"></a>

### Prompt values ignored

**Problem**: Passing prompt values but they don't take effect

**Solution**: Check the typed `params` shape and the relevant template control. Ansible list overrides/Debug/Skip Galaxy require their controls; Dry Run and Diff are available unless hidden. Terraform Auto Approve also requires the applicable template setting.

<a id="cannot-specify-limit"></a>

### Cannot specify limit

**Problem**: Limit field not appearing in task form

**Solution**:
1. Edit the template
2. Find the "Ansible Prompts" section
3. Enable the "Limit" checkbox
4. Save the template

<a id="api-calls-fail-with-prompt-values"></a>

### API calls fail with prompt values

**Problem**: API requests with prompt values return errors

**Solution**:
1. Ensure prompts are enabled in template
2. Check JSON formatting in request body
3. Put app fields inside `params` and use arrays for `limit`, `tags` and `skip_tags`

<a id="tags-not-filtering-tasks"></a>

### Tags not filtering tasks

**Problem**: Specifying tags but all tasks still run

**Solution**:
1. Verify tasks in playbook have proper tags defined
2. Check for typos in tag names
3. Add each tag in the form picker, or send `params.tags` as an array such as `["deploy", "restart"]`

<a id="related-documentation"></a>

## Related Documentation

- [Survey Variables](Survey-Variables) - Custom fields for templates
- [Ansible Templates](Ansible) - Ansible-specific configuration
- [Terraform Templates](Terraform-and-OpenTofu) - Terraform-specific configuration
- [Schedules](Schedules) - Automated task execution
- [Integrations](Integrations) - Webhook-triggered tasks
- [API Documentation](API-Guide) - API reference
