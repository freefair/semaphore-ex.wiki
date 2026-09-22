<a id="shellbash-scripts"></a>

Semaphore can run shell scripts using `bash` from the execution environment's `PATH`, or the binary path configured in [Applications](Applications). To do this, create a **Bash Script** task template.

<a id="creating-a-bash-template"></a>

## Creating a Bash template

1. Go to **Task Templates** section and click the **New Template** button.
2. Select **Bash** as the app type.
3. Configure the template:

| Field | Description |
|---|---|
| **Name** | A descriptive name for the template |
| **Repository** | Repository containing your shell script |
| **Playbook / Script** | Relative path to the script, e.g. `scripts/deploy.sh` |
| **Variable Groups** | Variable groups whose values are injected as environment variables |

4. Click **Create**.
5. Click **Run** to execute the template. The New Task dialog for a script template has only the optional message, plus survey variables and prompts if the template defines them.

![New Task dialog for a Bash template](https://raw.githubusercontent.com/wiki/freefair/semaphore-ex/static/assets/task-new-bash.webp)

<a id="passing-variables-to-scripts"></a>

## Passing variables to scripts

Variables from the selected **Variable Groups** are injected as environment variables. Access them in the script with `$VARIABLE_NAME`:

```bash
#!/bin/bash
echo "Deploying to $TARGET_HOST"
```

<a id="notes"></a>

## Notes

- Semaphore passes the script filename to Bash. The file must be readable; a shebang and executable bit are useful when running it directly outside Semaphore but are not required for this invocation.
- Scripts run non-interactively. Avoid prompts that wait for user input.
- Exit code `0` means success; any non-zero exit code marks the task as failed.
- If a very short script produces no log output, see [Bash script output is missing or incomplete](Troubleshooting#bash-script-output-is-missing-or-incomplete) in the troubleshooting guide.
- To run commands on remote hosts, use [Ansible](Ansible) instead.
