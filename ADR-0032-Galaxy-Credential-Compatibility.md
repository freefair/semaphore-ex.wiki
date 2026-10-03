## Status

Accepted

## Context

Upstream adds repository credentials to Ansible Galaxy Git dependency installation.
Semaphore EX also selects task-scoped SSH identities, provides project host mappings, redacts task output, and builds separate Docker/Kubernetes bootstrap bundles.
A textual merge alone leaves container dependencies without repository authentication and leaves encoded repository passwords outside the task-log redaction corpus.

## Decision

Share the repository rewrite and Git-parameter merge policy between the ordinary Galaxy path and container planning.
Match the repository's exact scheme, host and port, preserving Git's longest-prefix mapping behavior.
Keep existing HTTP repository compatibility; this maintenance change does not introduce a new transport policy.
Operators should use HTTPS or SSH for confidential dependencies.
Keep task-selected SSH identities, quoted configuration paths, permissions and host-key policy authoritative.

For containers, put the additional repository rewrite in a mode-0600 bootstrap credential file.
Source it only when installing dependencies; leave the normal playbook environment unchanged.
Preserve the existing protected bundle transport and cleanup lifecycle.
Local and remote task loggers register repository private values and URL-userinfo encodings, including the equals-sign escaping required by Git's configuration parser.
Public usernames remain visible.

Keep upstream's lazy installation and bounded key cleanup.
Adapt the incoming SSH path assertion to the shell's actual argument vector, retaining paths with spaces.
Isolate the real Git fixture's HOME, system/global configuration and credential helpers so authentication cannot leak between positive and negative test cases.

## Alternatives

Keeping the upstream patch without EX integration would leave different behavior across supported executors.
Duplicating URL construction in generated container shell would let escaping and precedence drift.
Adding the repository rewrite to every container task environment would broaden credential routing beyond dependency installation.
An HTTPS-only rule would change the existing repository transport contract and needs separate authorization.

## Verification contract

Run repository/mapping composition, host/port scoping, quoting, lazy installation and cleanup tests.
Exercise URL-encoded repository secrets through the actual command-log finalizer.
Inspect the generated container archive's permissions and bootstrap-only scope, and parse its environment with real Git.
Verify a real private Galaxy role installs with the merged environment and fails without the repository rewrite, using an isolated loopback fixture.
Complete dedicated Terra and independent Claude review plus all retained sync gates before publication.

## Related decisions

- [SSH identity design](ADR-0012-SSH-Identities)
- [Git SSH host policy](ADR-0017-SSH-Host-Policy)
- [Host credential mapping compatibility](ADR-0027-Host-Credential-Mapping-Compatibility)
