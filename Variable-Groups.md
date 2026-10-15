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
