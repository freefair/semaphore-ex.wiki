<a id="adr-0063-global-secrets-for-tasks"></a>

## Status

Accepted

## Context

Secrets for tasks could be managed only per project: Variable Group secrets, Key Store entries and Vault/OpenBao storages are project resources.
Global credentials existed with project grants, immutable versions and an audited resolver, but only workflow secret parameters could use them, and tasks without a starting user were always denied.
Infisical existed only as a project storage for SSH routing through PAM; it could not supply values, and every project had to configure it again.
The goal is to configure secrets such as passwords and license keys once and pass them to any task, with Infisical as a source and Infisical configured once for the server.

## Decision

**Variable Group references.** A Variable Group can reference a global credential granted to its project as an extra variable or an environment variable.
The reference holds a name, a target and the credential ID, never a value.
When a task loads its Variable Groups, the references become task bindings; the existing resolver authorizes and resolves each one at dispatch, locally or for a runner, and records its usage.
A later group replaces an earlier reference of the same name, like its variables.
A reference whose name collides with a workflow binding, a group secret or a survey answer blocks the task with the name in the log instead of replacing a value silently.
Environment-target values are passed as process environment variables only; extra-variable values go into the encrypted secret extra-vars file.

**Who may add a reference.** Adding or changing a reference requires the project permissions to list and to consume granted credentials and a grant with both operations.
Unchanged references are not re-checked when other fields of the group change; the resolver checks the grant again at every task start.

**Unattended use.** Tasks without a starting user (schedules, integrations) may consume a credential only when its project grant carries the new operation *schedules and integrations* (bit 4), which requires *consume* and is off by default.
A schedule or integration records the user who last created, changed or activated it as its credential principal, in its own table in the shared database. At dispatch the resolver checks that principal's template-run and consume permissions as for a starting user and rejects disabled users. A user without consume permission who changes a schedule therefore takes over the responsibility and blocks its unattended use.

Every write route of a schedule, an integration, its aliases, matchers and extracted values, and the project aliases is wrapped so the principal follows the change on every node:

- The route's permission is checked first, so a refused request touches no principal.
- The change claims the trigger in the database with a random token. The claim hides the principal, so nothing is dispatched under it while the change is written, and a concurrent change receives `409 Conflict`.
- The running request renews its claim every minute; a claim expires after five minutes without renewal, and renewal ends with the request, on a lost claim or after fifteen minutes.
- A successful change makes the acting user the principal; a failed one leaves none. A change that finds its claim taken over invalidates the trigger, so neither change answers for it.
- Recording the principal of a new trigger only inserts, so a change that reached the trigger first keeps its claim or principal.

The principal also stores a SHA-256 fingerprint of the configuration its change left behind: for a schedule the template, cron, timezone, type, run time, repository and task parameters; for an integration the template or workflow, workflow user, authentication method, key and header, searchability, task parameters, matchers, extracted values, its aliases and the project aliases. The principal only counts while the trigger still has that configuration. Any later write, from any node and at any time, ends its responsibility, which claim timing alone cannot guarantee for a stalled process or a node with a skewed clock. The last seen commit, activation and names are not part of the fingerprint: the scheduler changes the first two on its own, and deactivates a one-shot schedule right after it creates the task, before dispatch. Activation only decides whether the saved configuration runs; activating through the API is a change that moves the responsibility. The resolver looks the principal up once per dispatch and uses that decision for all of the task's credentials; the task's parameters are fixed when it is created, so a later change of the trigger cannot alter the task being dispatched.

**Trust boundary.** The principal answers for the trigger, not for what the referenced template, Variable Groups, inventory and repository execute. Whoever may change those can already make an attended run by a credential consumer disclose a value, and repository contents cannot be fingerprinted. A grant therefore extends trust to everyone who can change what the project runs.

**Delivery.** Global credentials never become command-line arguments. Environment targets are process environment variables; extra-variable targets stay in Ansible's encrypted secret extra-vars file and reach Terraform and OpenTofu as `TF_VAR_<name>` and other applications as environment variables.

**Global Infisical connections.** Administrators manage Infisical connections under Administration.
The client secret is an access key without a project, so the existing encrypted key channel carries it to runners and project key lists never contain it.
A global credential can reference a secret in a connection through the provider `infisical`; the resolver logs in with universal auth and reads one secret through `GET /api/v4/secrets/{name}` at dispatch, and only inside the secret scopes (project, environment, folder) an administrator set for the connection. Delegated credential administrators therefore cannot reach everything the machine identity can.
A connection can also carry PAM routes for selected projects; tasks load them together with the project's own Infisical storages. Its machine identity reaches remote runners only when the administrator allows it per connection, because a runner of one project could otherwise reuse an identity shared by several.

## Alternatives

Copying Variable Group secrets into every project keeps everything project-scoped but multiplies rotation and leaves no single audit trail.
Letting Key Store entries hold global values would mix project and global authority in one table, which the global credential design deliberately avoids.
Configuring global Infisical connections in the configuration file, like the Vault/OpenBao global providers, avoids a database secret but makes SSH routes and project assignments, which change often, a deployment step instead of an administrative action.
Allowing unattended use through the grant operation alone would let anyone who may edit schedules trigger consumption without being allowed to consume; it was rejected in review.
A claim lease without the configuration fingerprint was the intermediate design; a stalled request could still write configuration after its lease expired, so the fingerprint became the decisive check and the lease only serializes changes.
Fingerprinting the template, Variable Groups, inventory and repository would not close the trust boundary, because repository contents change outside Semaphore; requiring consume permission to edit those resources is a possible product extension, not part of this decision.
Sending a global connection's machine identity to every runner keeps PAM working everywhere but widens the identity's trust to all runners of all granted projects.

## Consequences

A schedule or integration whose principal loses its permissions, is disabled or deleted stops receiving credentials until someone allowed to consume them changes it. Schedules restored from a backup have no principal until they are changed.
A schedule or integration also loses its principal when it is written outside a principal's change, when a change fails or collides with another, and when a request crashes while holding its claim; it fails closed until the next successful change.
Tasks blocked this way end with the status *blocked* and the message that credential access is no longer permitted.
Backups do not export Variable Group references; a restored group has none, because credential IDs are specific to one server.
Deleting a global Infisical connection makes global credentials that read from it fail closed.
