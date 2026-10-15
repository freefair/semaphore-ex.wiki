<a id="survey-variables"></a>

Survey variables are custom input fields you can add to task templates to collect user input when running tasks. Instead of hard-coding values in your playbooks or scripts, you can define custom variables that prompt users for values at runtime.

This feature is useful for:
- Running the same template with different parameters (e.g., configuration values)
- Accepting dynamic input via API calls
- Passing custom parameters in scheduled tasks
- Triggering tasks from integrations with extracted webhook data

<a id="survey-variables-vs-prompts"></a>

## Survey variables vs. Prompts

It's important to understand the difference between survey variables and prompts:

| Feature | Survey Variables | Prompts |
|---------|-----------------|---------|
| **Definition** | Custom fields you create | Predefined template-specific options |
| **Examples** | Environment name, version number, API endpoint | Ansible: `--limit`, `--tags`<br/>Terraform: workspaces |
| **Configuration** | Add in template settings with name and type | Enable via checkboxes in template |
| **Passed as** | App-specific extra variables, or process environment when selected | Typed task parameters or built-in options |

**Survey variables** are flexible custom fields you define yourself, while **prompts** are built-in options specific to each template type (like Ansible's `--limit` or `--tags` flags).

<a id="adding-survey-variables-to-a-template"></a>

## Adding survey variables to a template

Survey variables are configured in the template settings:

1. Go to **Task Templates** and select your template
2. Navigate to the **Survey Variables** section in template settings
3. Click **Add Survey Variable**
4. Configure the variable:
   - **Name**: Variable name (used in your code)
   - **Title**: Display label shown in the form
   - **Type**: Choose the field type
   - **Pass variable as**: Extra variable (default) or environment variable
   - **Default value**: Optional pre-filled value shown when the task form opens
   - **Required**: Whether the field must be filled
5. Save the template

When users run a task from this template, they'll see a form with your custom survey variables.

<a id="variable-types"></a>

## Variable types

Survey variables support six types:

<a id="string"></a>

### String

Text input field for string values.

**Use cases**: Environment names, branch names, hostnames, file paths

**Example**: A variable named `environment` prompts users to enter "production", "staging", or "development"

<a id="integer"></a>

### Integer

Input field whose task-form validation accepts decimal digits (non-negative whole numbers).
Form input remains a string; the downstream tool determines its numeric interpretation.

**Use cases**: Port numbers, retry counts, timeouts, resource limits

**Example**: A variable named `timeout_seconds` prompts users to enter "300" or "600"

<a id="text"></a>

### Text

Multiline textarea for longer string values.

**Use cases**: Commit messages, JSON snippets, free-form notes, multi-line configuration

**Example**: A variable named `changelog` where users paste release notes before deployment

<a id="enum-single-select"></a>

### Enum (single-select)

Dropdown menu where the user picks exactly one option from a predefined list.

**Use cases**: Environment type, deployment strategy, boolean-like choices

**Example**: A variable named `deployment_type` with options: "rolling", "blue-green", "canary"

When creating an enum variable, add each option with a display label and value in the variable editor.

<a id="select-multi-select"></a>

### Select (multi-select)

Dropdown where the user can pick one or more options from a predefined list. Selected values are passed as a JSON array (for example `["staging","production"]`), not as a single string.

**Use cases**: Target regions, feature flags, multiple host groups, tag lists

**Example**: A variable named `target_regions` with options `us-east-1`, `eu-west-1`, `ap-southeast-1`

**Constraints**:
- Default values must be chosen from the option list and can include multiple selections
- In Bash, PowerShell, and Python templates, parse the JSON array from the argument or environment value (see examples below)

<a id="secret"></a>

### Secret

Password input field where the value is hidden.

**Use cases**: API keys, passwords, tokens, sensitive configuration

**Example**: A variable named `api_token` where the entered value appears as dots for security

<a id="default-values"></a>

## Default values

You can set an optional default for most variable types. When a user opens the task run dialog, fields are pre-filled with these defaults.

- **String, integer, text**: a single default value
- **Secret**: the editor does not provide a default-value field; supply the secret for the run
- **Enum**: one option from the list
- **Select**: one or more options from the list

Defaults prefill the task and schedule forms; users can change them before saving or starting.
They are not a backend guarantee for unattended starts. API/integration clients should supply the required values explicitly rather than relying on the browser's default initialization.

<a id="pass-variable-as-target"></a>

## Pass variable as (target)

Each survey variable can be delivered in one of two ways:

| Setting | Behavior |
|---------|----------|
| **Extra variable** (default) | Passed the app-specific way: Ansible `--extra-vars`, Terraform `-var`, or `name=value` CLI arguments for shell apps |
| **Environment variable** | Set as a process environment variable whose name matches the survey variable name |

Use **Environment variable** when your script or tool reads from the environment instead of CLI flags. For Terraform variables that must follow the `TF_VAR_` convention, name the survey variable `TF_VAR_instance_type` and set the target to environment variable.

Variables with the environment target are **not** duplicated in extra-vars, `-var`, or CLI arguments. Each value is delivered exactly once.

<a id="how-survey-variables-are-passed-to-tasks"></a>

## How survey variables are passed to tasks

Survey variables are passed differently depending on the template type and the **Pass variable as** setting.

**Multi-select (`select` type) values** are JSON-encoded arrays in every delivery path (extra-vars JSON, `-var`, CLI arguments, and environment variables). A selection of options `1` and `2` becomes `["1","2"]`, not a space-separated string.

<a id="ansible-templates"></a>

### Ansible templates

Survey variables are passed as Ansible extra variables through temporary YAML files
referenced by `--extra-vars @<file>`.

**Example**: If you define a survey variable named `app_version`:

```yaml
---
- hosts: webservers
  tasks:
    - name: Deploy application
      command: deploy.sh {{ app_version }}
```

When running the task, the user enters "2.5.0" in the survey form, and Ansible receives it as:

```yaml
app_version: "2.5.0"
```

String answers remain strings even when they look like numbers, booleans, or dates.
Values with Jinja2 delimiters (`{{`, `{%`, `{#`) or a leading `#jinja2:` header
also carry `!unsafe`, so Ansible treats their expressions as literal data.
Secret answers use a separate Ansible Vault envelope with a per-task key; their
values do not appear in process arguments or plaintext extra-variable files.

<a id="terraformopentofu-templates"></a>

### Terraform/OpenTofu templates

Survey variables are passed as Terraform variables using the `-var` flag.

**Example**: If you define a survey variable named `instance_count`:

```hcl
variable "instance_count" {
  type        = number
  description = "Number of instances to create"
}

resource "aws_instance" "web" {
  count         = var.instance_count
  instance_type = "t2.micro"
  # ... other configuration
}
```

When the user enters "3", the generated planning arguments carry the equivalent of:

```bash
terraform plan -var="instance_count=3"
```

<a id="shellbash-templates"></a>

### Shell/Bash templates

Survey variables are passed to the Bash script as command-line arguments:

```bash
/bin/bash your_script.sh var1=val1 var2=val2 ... varN=valN
```

You can use following code inside the script to parse the arguments to array:

```bash
declare -A args
for arg in "$@"; do
  KEY="${arg%%=*}"
  VALUE="${arg#*=}"
  args["$KEY"]="$VALUE"
done

echo "ARG1: ${args[ARG1]}"
echo "ARG2: ${args[ARG2]}"
```

For **multi-select** variables, the value is a JSON array string. Parse it with `jq` (ensure `jq` is available in your executor image):

```bash
regions_json='["us-east-1","eu-west-1"]'
regions=$(echo "$regions_json" | jq -r '.[]')
for region in $regions; do
  echo "Deploying to $region"
done
```

<a id="powershell-templates"></a>

### PowerShell templates

Survey variables are passed to the running PowerShell script as command-line arguments:

```bash
powershell -File your_script.ps1 var1=val1 var2=val2 ... varN=valN
```

The default executable is `powershell`; for PowerShell Core, configure the application path as `pwsh`, which is also invoked with `-File`.
See [PowerShell](PowerShell) for execution-host setup.

To parse the arguments, use the following code in the running script:

```powershell
$parsed = @{}

foreach ($a in $args) {
    if ($a -match "^([^=]+)=(.*)$") {
        $key = $matches[1]
        $val = $matches[2]
        $parsed[$key] = $val
    }
}

Write-Host "Parsed arguments:"

write-host $parsed['env1']
write-host $parsed.env1
```

For **multi-select** variables, parse the JSON array from the argument value:

```powershell
$regions = $parsed['target_regions'] | ConvertFrom-Json
foreach ($region in $regions) {
    Write-Host "Deploying to $region"
}
```

<a id="python-templates"></a>

### Python templates

Survey variables are passed to the running Python script as command-line arguments:

```bash
python3 your_script.py var1=val1 var2=val2 ... varN=valN
```

To parse the argument use following code in the running script:

```python
import sys

parsed = {}

for arg in sys.argv[1:]:
    if "=" in arg:
        key, val = arg.split("=", 1)
        parsed[key] = val

print("Parsed arguments:")
print(parsed.get("env1"))
print(parsed["env1"] if "env1" in parsed else None)
```

For **multi-select** variables, parse the JSON array:

```python
import json

regions = json.loads(parsed["target_regions"])
for region in regions:
    print(f"Deploying to {region}")
```

<a id="using-survey-variables"></a>

## Using survey variables

<a id="manual-task-execution"></a>

### Manual task execution

When running a task from a template with survey variables:

1. Click **Run** on the template
2. A form appears with all defined survey variables
3. Fill in the values for each field
4. Click **Run Task**

The task executes with your provided values passed to the playbook or script.
<a id="api-calls"></a>

### API calls

Send survey extra values in the task's `environment` field and secret survey values separately in `secret`.
Both fields contain **JSON-encoded object strings**, not nested JSON objects.
For example, the request body for `POST /api/project/{project_id}/tasks` is:

```json
{
  "template_id": 123,
  "environment": "{\"app_version\":\"2.5.0\",\"target_regions\":[\"us-east-1\",\"eu-west-1\"]}"
}
```

Build the request with a JSON library, using `JSON.stringify(values)` for `environment` and `JSON.stringify(secretValues)` for `secret`.
Keep actual secret values outside saved examples and logs.
Task creation removes the secret field from the persisted/public task payload and stores its values in a task-bound encrypted secret record for execution.
A re-run does not recover the old secret from the public task response; supply it again or use a managed secret source.

`required` and integer checks in the survey form guide interactive entry; callers should validate supplied values and downstream code should still validate its inputs.

<a id="scheduled-tasks"></a>

### Scheduled tasks

Schedules can include survey variable values to run the same template with different parameters on different schedules.

**Setup:**

1. Add survey variables to your template
2. Create a schedule for that template
3. In the schedule configuration, define values for your survey variables
4. Each scheduled run uses those saved non-secret values

The persisted schedule `task_params` structure has no `secret` field.
Although the shared form can display secret survey inputs, those values are not retained for a scheduled run in this version.
Use a configured Variable Group secret or runtime secret source for unattended credentials; do not place a secret in the plain `environment` field.

**Example use case**: Run a backup playbook with different retention policies:
- Daily schedule with `retention_days=7`
- Weekly schedule with `retention_days=30`
- Monthly schedule with `retention_days=365`

See the [Schedules](Schedules) documentation for more details.

<a id="integrations-and-webhooks"></a>

### Integrations and webhooks

Integrations can extract values from incoming webhooks and map them to survey variables.

**Setup:**

1. Add survey variables to your template
2. Create an integration that triggers this template
3. Configure value extractors to pull data from the webhook payload
4. Map the extracted values to your survey variables

**Example**: Trigger a deployment when a GitHub release is created:
- Extract the release tag from the webhook payload
- Map it to a survey variable named `release_version`
- The deployment playbook receives the version number

See the [Integrations](Integrations) documentation for more details.

<a id="best-practices"></a>

## Best practices

<a id="use-descriptive-names"></a>

### Use descriptive names

Choose clear, descriptive names for your survey variables that indicate their purpose:
- ✅ Good: `target_environment`, `app_version`, `backup_retention_days`
- ❌ Bad: `env`, `ver`, `days`

<a id="provide-helpful-titles"></a>

### Provide helpful titles

The title appears in the form, so make it user-friendly:
- Variable name: `db_host`
- Title: "Database hostname or IP address"

<a id="use-enum-or-select-for-known-options"></a>

### Use enum or select for known options

When users should choose from a limited set of options, use enum or select instead of string:
- ✅ **Enum** for exactly one choice: production, staging, or development
- ✅ **Select** when multiple choices are valid: several regions or feature flags
- ❌ String field with a note "enter production or staging"

<a id="use-environment-variable-target-deliberately"></a>

### Use environment variable target deliberately

Prefer the default extra-variable delivery unless your playbook, script, or tool explicitly reads from the process environment. Name environment-target variables exactly as the downstream tool expects (for example `TF_VAR_region`).

<a id="mark-required-fields-appropriately"></a>

### Mark required fields appropriately

Only mark fields as required if they're truly necessary. Consider providing sensible defaults in your playbooks for optional fields.

<a id="validate-in-your-code"></a>

### Validate in your code

Don't assume survey variable values are always valid. Add validation logic in your playbooks or scripts:

```yaml
- name: Validate environment variable
  assert:
    that:
      - environment in ['production', 'staging', 'development']
    fail_msg: "Invalid environment: {{ environment }}"
```

<a id="use-secrets-for-sensitive-data"></a>

### Use secrets for sensitive data

Use the secret type and the task `secret` input for sensitive per-run values.
Semaphore masks recognized secret values and avoids returning task-bound survey secrets through the public task payload.
Do not print secrets from a playbook or script; derived or transformed output is not a safe delivery mechanism.
For schedules, use managed secret sources as described above.

<a id="combine-with-variable-groups"></a>

### Combine with Variable Groups

Survey variables work well with [Variable Groups](Variable-Groups):
- Use **Variable Groups** for static configuration shared across tasks
- Use **Survey variables** for values that change per task run

**Example**:
- Variable Group: Database connection details, API endpoints
- Survey variables: Deployment environment, version number, feature flags

<a id="common-use-cases"></a>

## Common use cases

<a id="environment-specific-deployments"></a>

### Environment-specific deployments

Create survey variables for:
- `environment`: enum with options "production, staging, development"
- `app_version`: string for the version to deploy
- `enable_debug`: enum with options "true, false"

<a id="database-operations"></a>

### Database operations

Create survey variables for:
- `db_name`: string for the database name
- `backup_retention_days`: integer for retention policy
- `maintenance_window`: string for the time window

<a id="infrastructure-provisioning"></a>

### Infrastructure provisioning

Create survey variables for:
- `instance_count`: integer for number of instances
- `instance_type`: enum with options "t2.micro, t2.small, t2.medium"
- `region`: enum with AWS regions

<a id="cicd-pipelines"></a>

### CI/CD pipelines

Create survey variables for:
- `git_branch`: string for the branch to build
- `build_type`: enum with options "debug, release"
- `run_tests`: enum with options "true, false"

<a id="differences-from-variable-groups"></a>

## Differences from Variable Groups

| Feature | Survey Variables | Variable Groups |
|---------|-----------------|-----------------|
| **Purpose** | Runtime input per task | Reusable static configuration |
| **When defined** | At task execution time | Pre-configured in project |
| **Use case** | Values that change per run | Shared settings across tasks |
| **Format** | Individual typed fields | JSON format with nested objects |
| **Scope** | Single task run | Multiple templates/inventories |
| **Security** | Secret type hides sensitive values | Secrets tab for sensitive data |

Use survey variables when you need flexibility at runtime, and Variable Groups when you want consistent configuration across multiple task executions.
