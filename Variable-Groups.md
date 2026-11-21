<a id="variable-groups"></a>

![Variable groups list](https://raw.githubusercontent.com/wiki/freefair/semaphore-ex/static/assets/variable-groups-list.webp)

Variable Groups store reusable extra variables, environment variables, and secrets for task templates. The editor supports a table, JSON, and YAML for extra variables; the API stores the non-secret variable documents as JSON strings.

Variable groups are optional in the built-in template forms. A template can select multiple groups; later groups override earlier values with the same name.

Ansible receives extra variables through temporary YAML files. Strings stay strings,
including values such as `2026.08`, `00123`, or `true`. Values containing Jinja2
delimiters or a leading `#jinja2:` header carry an `!unsafe` tag and remain literal
data. Secret variables travel in a separate per-task Ansible Vault envelope.

<a id="create-a-variable-group"></a>

## Create a variable group

1. Click on the Variable Group tab.
2. Click on the New Variable Group button.
3. Name the Variable Group and enter variables through the table, JSON, or YAML editor. Use the **Secrets** tab for secret values. An empty JSON object `{}` represents an empty variable document.

<a id="updating-a-variable-group"></a>

## Updating a variable group

1. Click on the Variable Groups tab.
2. Click the pencil icon.
3. Make changes and click save.

<a id="deleting-the-variable-group"></a>

## Deleting the variable group

Before you remove a variable group, you must remove all resources tied to it.
If you are not sure which resources are being used in a variable group, follow steps 1 and 2 below. It will show you which resources are being used, with links to those resources.

1. Click on the Variable Group.
2. Click the trash can icon next to the Variable Group.
3. Click Yes if you are sure you want to remove the variable group.

<a id="using-variable-groups---terraformopentofu"></a>

## Using Variable Groups - Terraform/OpenTofu

For **environment variables** and environment secrets, prefix names with `TF_VAR_` so Terraform reads them as input variables. Extra variables use their ordinary variable names and are supplied as `-var` arguments.

**Example**
Passing Hetzner Cloud API key to OpenTofu/Terraform playbook.

1. Click on Variable Group
2. Click `New Group`
3. Click on `Secrets` tab
4. Under **Environment Variables** on that tab, add `TF_VAR_hcloud_token` and its secret value
5. Click Save

We will call our secret `TF_VAR_hcloud_token` as `var.hcloud_token` in
hetzner.tf
```hcl
terraform {
  required_providers {
    hcloud = {
      source  = "hetznercloud/hcloud"
      version = "~> 1.45"
    }
  }
}

# Declare the variable
variable "hcloud_token" {
  type        = string
  description = "Hetzner Cloud API token"
  sensitive   = true  # Redacts normal Terraform UI output; state may still contain the value
}

provider "hcloud" {
  token = var.hcloud_token
}

# Create a new server running Ubuntu
resource "hcloud_server" "webserver" {
  name        = "webserver"
  image       = "ubuntu-24.04"
  server_type = "cpx11"
  location    = "ash"
  ssh_keys = [ "mysshkey" ]
  public_net {
    ipv4_enabled = true
    ipv6_enabled = true
  }
}
```

<a id="global-credentials-and-secrets"></a>

## Global credentials and secrets

A Variable Group can pass [global credentials](Global-Credential-Grants) to its tasks. A global credential is configured once for the server, by an administrator, and granted to projects; its value can be stored in Semaphore or read from Vault, OpenBao or [Infisical](Global-Secret-Storages) when the task starts.

1. Open the Variable Group and the **Secrets** tab.
2. Under **Global credentials and secrets**, add a row: the name, the target and the credential, or **Secret from &lt;connection&gt;…** to pick a secret straight from a [global secret storage](Global-Secret-Storages#projects-that-read-secrets-directly) that grants the project direct reads. The secret is picked in the secret browser, inside the project's scopes; the pencil next to the row picks another one.
   - **Environment variable:** the task's process receives `NAME=value`, for example `TF_VAR_license_key` for Terraform. Letters, digits and `_`, not starting with a digit.
   - **Extra variable:** Ansible receives the value in the encrypted secret extra variables, Terraform and OpenTofu as `TF_VAR_<name>`, other applications as an environment variable of that name. Lowercase letters, digits and `_`, starting with a letter.
3. Save the Variable Group.

The list offers the credentials granted to the project for both reference and consume. Adding or changing a row needs the project permissions to list and consume granted credentials; without them the rows are shown read-only.
The Variable Group stores only the reference. The value is resolved for every task at dispatch, after the grant and the starting user's permissions are checked again, and redacted in the task log. A global credential never becomes a command-line argument.

A task is blocked, with the name in the log, when a reference has the same name as a secret of its Variable Groups, a workflow input or a survey answer, and when its credential no longer exists or its secret is no longer granted. Such a reference stays in the Variable Group and is marked as broken; choose another credential or secret for it. Names may not differ only by case. A later Variable Group of a template replaces an earlier reference of the same name.
Schedules and integrations have no starting user. The user who last created or changed a schedule or integration answers for it: its tasks receive the value only when that user is active, may run the template and consume granted credentials, and the credential's grant allows *schedules and integrations*; a secret read directly from a global secret storage needs the project's grant to allow *schedules, integrations and Key Store* instead. That responsibility covers the schedule or integration exactly as the user saved it; a later change by someone else or a failed change ends it, and the tasks are blocked until someone allowed to consume the credential saves the schedule or integration again. Two people changing the same schedule or integration at the same moment: the second receives *409 Conflict* and saves again.
References are not part of project backups.

## Runtime secret references

For a secret backed by Vault/OpenBao, configure a provider in **Key Store → Storages** first.
Configure per-secret provider references through the project environment API.
The published Variable Group editor exposes secret names and values, but does not have provider-reference controls for each secret.
The **Key Store** key editor does expose those controls for shared keys.

For example, create a Variable Group with `POST /api/project/42/environment` using this shape. Replace both occurrences of the project ID and use your project's configured `storage_id`:

```json
{
  "project_id": 42,
  "name": "Deployment secrets",
  "json": "{}",
  "env": "{}",
  "secrets": [
    {
      "operation": "create",
      "type": "env",
      "name": "TF_VAR_hcloud_token",
      "storage_id": 7,
      "mount": "secret",
      "path": "applications/deploy",
      "field": "token",
      "version": 0
    }
  ]
}
```

The Variable Group stores the reference; the task reads the field while preparing execution.
Omit plaintext `secret` when supplying a provider reference.
Use the `secrets` collection for sensitive values rather than ordinary `json` or `env` values.

For an environment secret used by Terraform, keep the name such as `TF_VAR_hcloud_token`; the provider reference changes the value source, not Terraform's variable naming.
No remote folder is imported into a Variable Group.
See [Runtime secrets](Runtime-Secrets#value-free-references) for the API contract and [Vault setup](Secrets-Hashicorp-Vault) or [OpenBao setup](Secrets-OpenBao).
