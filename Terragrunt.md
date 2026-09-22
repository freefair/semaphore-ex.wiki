<a id="terragrunt"></a>

[Terragrunt](https://terragrunt.gruntwork.io/) is a wrapper for Terraform and OpenTofu that keeps configurations DRY and manages dependencies between modules. Semaphore runs it the same way as [Terraform/OpenTofu](Terraform-and-OpenTofu), with a few differences described here.

<a id="prerequisites"></a>

## Prerequisites

1. Install the `terragrunt` binary and a `terraform` or `tofu` binary on the Semaphore server or on the [runner](Runners) that executes the tasks.
2. Enable the **Terragrunt Code** application: it is disabled by default. Open **Applications** from the account menu and turn the switch on, see [Applications](Applications).

<a id="creating-a-terragrunt-template"></a>

## Creating a Terragrunt template

1. Go to **Task Templates** and click **New Template**.
2. Select **Terragrunt Code** as the app.
3. Set the **Repository** and the subdirectory with your `terragrunt.hcl`.
4. Select or create a **Workspace** in the Inventory field. Terragrunt templates use inventories of the type `terragrunt-workspace`, see [Workspaces](Terraform-Workspaces).
5. Click **Create**, then **Run**.

![Terragrunt template](https://raw.githubusercontent.com/wiki/freefair/semaphore-ex/static/assets/templates-list.webp)

<a id="running-tasks"></a>

## Running tasks

The New Task dialog offers the same options as for Terraform: **Plan**, **Destroy**, **Auto Approve**, **Upgrade**, and **Reconfigure**.

Semaphore invokes Terragrunt for initialization, planning, and apply. It adds
`--tf-path=terraform` when the generated command does not already contain
`--tf-path`; it does not automatically select OpenTofu. Workspace selection uses
`terragrunt run --tf-path=terraform -- workspace select -or-create=true <name>`.
The published runner uses direct `init`, `plan`, and `apply` subcommands for the
other phases, so validate the installed Terragrunt version against those commands.

Variables from the selected **Variable Groups** are passed as environment variables, so use the `TF_VAR_` prefix for input variables. Extra variables and survey variables are passed as `-var name=value` arguments.

<a id="notes"></a>

## Notes

- `terragrunt` runs `init` automatically before every command.
- The HTTP state backend and the state list on the **Workspaces** tab work as for Terraform, see [HTTP backend](Terraform-State-Backend).
- Templates run one selected configuration directory. Adding `run-all` to CLI arguments does not replace the generated subcommand; use an explicit script template when you need a different Terragrunt command sequence.
