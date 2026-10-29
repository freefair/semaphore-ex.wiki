## Status

Accepted

## Context

Ansible multiplexes SSH through master connections in `~/.ansible/cp` and keeps them for 60 seconds (`ControlPersist`).
The directory belongs to the operating system user of the server or runner, so every local task shares it.
A task that connects to the same host, user and port within that time reuses the master of an earlier task, without authenticating itself.
The earlier task may have authenticated with its own routed SSH key, a password or an [Infisical PAM](Infisical-PAM) session, so the later task acts with a credential it was never given.

## Decision

Every task on the local executor gets its own control path directory, created with mode `0700` under `/tmp` (the system temporary directory where `/tmp` does not exist) when task SSH is prepared, and removed when the task's keys are destroyed.
`/tmp` keeps the socket path below OpenSSH's 104-byte limit; the project temporary directory can be arbitrarily deep.

- `ANSIBLE_SSH_CONTROL_PATH_DIR` points to the directory and `ANSIBLE_SSH_CONTROL_PATH` is `%(directory)s/%%C`.
  Both are set after the template and runner environment, so they override values a template sets.
- Every `ssh` started through the task routing wrapper receives `-o ControlPath=<directory>/%C` ahead of its own arguments, which overrides a `ControlPath` from a caller or an SSH configuration.
- Multiplexing within one task still works; masters of a finished task are unreachable once the directory is removed.

## Alternatives and consequences

The directory protects tasks from reusing each other's masters by accident, through defaults or a template setting.
It is not a boundary against a task that deliberately searches for other tasks' sockets: local tasks of the same operating system user can list `/tmp` and enter each other's directories, as they can already reach each other's task SSH agent sockets and configuration ([ADR-0050](ADR-0050-Infisical-PAM-SSH-Routing)).
Isolation against such tasks remains the job of separate runners, separate process users or container executors.

Respecting an explicit `ANSIBLE_SSH_CONTROL_PATH_DIR` from a template would let one template re-enable sharing for every task of the runner user. It is not offered.
Disabling multiplexing would remove the risk but slow down every Ansible run.
Tasks no longer reuse masters across tasks, so the first connection of each task authenticates again.
An explicit `-o ControlPath=` in `ansible.cfg` `ssh_args` of a task without task SSH routing is passed to `ssh` unchanged; that is a deliberate project choice outside these defaults.
Container tasks do not receive these runner-host values: each container has its own file system, so Ansible's default path there is already private to the task.

## Verification contract

Tests check that tasks with and without task SSH keys receive the directory, that inherited control path variables and a caller `ControlPath` are overridden (`ssh -G`), that two tasks get distinct directories, that container tasks do not receive the runner-host values, and that the directory is private, short and removed on cleanup.
