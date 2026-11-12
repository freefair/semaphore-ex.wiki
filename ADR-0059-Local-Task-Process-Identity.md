## Status

Accepted

## Context

Upstream removed application-level identity switching, chroot, namespaces and `no_new_privs`. Existing installations may rely on these settings to confine local tasks. The EX inventory resolver, SSH agent and SSH control directory also handled ownership for tasks running as a second OS user.

## Decision

Run local task processes with the identity and isolation of their server or runner service. Refuse startup when legacy configuration requests process restrictions. Operators migrate those restrictions to the service manager or container runtime before removing the legacy settings. An empty legacy section remains compatible.

Keep private resolver files and SSH sockets accessible to their owner only, and keep the SSH control directory private to the task. Preserve Unix process groups for stopping a task and its descendants together.

## Consequences

All local tasks on one service share its OS identity. Use separate runner identities or container executors when workloads need separate boundaries. See [Security](Security#running-untrusted-code--playbooks) for upgrade guidance and [ADR 0051](ADR-0051-Task-Private-SSH-Control-Path) for SSH multiplexing.
