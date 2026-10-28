## Status

Accepted

## Context

Operators want task SSH connections to use credentials that stay in Infisical rather than in Semaphore or on runners.
Infisical removed `infisical ssh`; SSH access now exists only as Infisical PAM, where a gateway injects the account credential.
`infisical pam access` rejects machine identities. `infisical pam agentic access` accepts them but opens an unauthenticated loopback port per account and announces ports in an agent-oriented Markdown file.
The client protocol is implemented in the MIT-licensed Infisical CLI and is not a published API.

## Decision

Implement the PAM client natively in `pkg/infisicalpam` and expose it to SSH through a per-task broker on a Unix socket in a private directory.
`semaphore infisical-pam-connect` is the `ProxyCommand`; routed hosts are written literally into the task `ssh_config` ahead of all other entries.
Sessions are opened lazily per account, reused within the task and ended when the task finishes.
Configuration is a read-only secret storage of type `infisical` with explicit host routes, because Infisical's account listing carries no target host.
Universal auth is the only identity method in this slice; the client secret uses the existing storage credential sources.
Container tasks do not apply routes and say so in the task log; Docker and Kubernetes runners receive neither routes nor secret.
The dispatching node loads routes on every runner poll, so any HA node can dispatch; runners must acknowledge support with the `X-Runner-Infisical-Pam` header, otherwise the routed task fails instead of running unrouted.
SSH multiplexing uses a task-private directory forced ahead of inherited and Ansible values, and `sftp`/`scp` receive the routing configuration, so no connection to a routed host bypasses the broker.

Host-key checking is disabled on routed hosts only. The gateway presents an ephemeral host key and does not verify the target; this is accepted and reported to Infisical.
Unlike the Infisical CLI, Semaphore requires the gateway certificate to carry the session's gateway identity; older gateways without it are rejected.

The broker relies on file permissions. It does not separate concurrent local tasks of the same OS user, which already share the service's configuration, keys and SSH agent sockets; isolation between projects remains the job of separate runners or container executors.
Relay and gateway addresses come from the configured Infisical API and are not filtered against private ranges, because gateways normally live in private networks; the configured URL is the trust anchor, as for Vault and OpenBao storages.

## Alternatives and consequences

Wrapping the CLI would rely on a supported command but expose unauthenticated ports to every process on the runner, require the CLI in every runner image and parse Markdown.
Server-side resolution like Vault would not apply: PAM credentials never leave the gateway.
The native client depends on an undocumented protocol; a change in Infisical requires an update of one package, covered by tests against an in-process stand-in.
WinRM is not possible through PAM because Infisical offers no client-side WinRM proxy.

## Verification contract

Unit and integration tests drive the real OpenSSH client through the broker, a stand-in relay and gateway with mTLS, and an in-process SSH target, including session reuse, cleanup, error categories, route conflicts, payload secrecy and container exclusion.
A product run on a loopback fixture creates the storage in the UI and runs a task whose SSH command is answered through the gateway.
A run against a licensed Infisical instance remains outstanding until one is available.
