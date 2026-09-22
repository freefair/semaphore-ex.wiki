<a id="powershell"></a>

Semaphore runs PowerShell scripts in the server or runner execution environment where a compatible PowerShell executable is installed. To do this, create a **PowerShell** task template.

<a id="creating-a-powershell-template"></a>

## Creating a PowerShell template

1. Go to **Task Templates** section and click the **New Template** button.
2. Select **PowerShell** as the app type.
3. Configure the template:

| Field | Description |
|---|---|
| **Name** | A descriptive name for the template |
| **Repository** | Repository containing your `.ps1` script |
| **Playbook / Script** | Relative path to the script, e.g. `scripts/deploy.ps1` |
| **Variable Groups** | Variable groups whose values are injected as environment variables |

4. Click **Create**.
5. Click **Run** to execute the template.

<a id="passing-variables-to-scripts"></a>

## Passing variables to scripts

Variables from the selected **Variable Groups** are injected as environment variables before the script runs. Access them in PowerShell with `$env:VARIABLE_NAME`:

```powershell
Write-Host "Deploying to $env:TARGET_HOST"
```

<a id="running-on-windows-hosts"></a>

## Running on Windows hosts

The default executable is `powershell`, invoked with `-File`. For PowerShell Core,
set the application's **Path** to `pwsh` (or its installed absolute path) in
[Applications](Applications). The script runs locally in that execution
environment; selecting PowerShell does not itself connect to a remote Windows
host. The runner does not impose a Windows-only check for this application.

<a id="notes"></a>

## Notes

- Scripts run non-interactively. Avoid prompts that require user input.
- Exit code `0` means success; any non-zero exit code marks the task as failed.
