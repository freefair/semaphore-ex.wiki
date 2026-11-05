<a id="integrations"></a>

Integrations allow establishing interaction between Semaphore EX and external services, such as GitHub and GitLab.

![Integrations list](https://raw.githubusercontent.com/wiki/freefair/semaphore-ex/static/assets/integrations-list.webp)

The project webhook URL is shown above the list. Every integration has a name and the template or workflow it starts; click an integration to configure its matchers and value extractors.

![Integration details](https://raw.githubusercontent.com/wiki/freefair/semaphore-ex/static/assets/integration-detail.webp)

Using integration, you can trigger a specific template or workflow by calling a special endpoint (alias), for which you can configure one of the following authentication methods:
* GitHub Webhooks
* Bitbucket Webhooks
* Token
* HMAC (SHA-256)
* HMAC (SHA-512)
* Basic authentication
* No authentication

The alias represents a URL in the following format: `/api/integrations/<random_string>`. It accepts `GET`, `POST`, and `OPTIONS` requests.

The API accepts an empty authentication method for unauthenticated aliases, or `token`, `hmac`, `hmac-sha512`, `github`, `bitbucket` or `basic`. Select the mode that matches the sender’s signature or credential format.

## Template and workflow targets

Choose **Template** or **Workflow** in the integration form, then select a target in the same project. An integration has exactly one target. Switching to a workflow clears template-only task parameters; switching back requires a template selection. Workflow availability follows ordinary configuration and permissions, without a subscription or upgrade requirement.

A workflow integration is bound to the authenticated user who creates or saves it. That user must currently be allowed to view and start the workflow. Each delivery reloads that same user and checks current capability, membership, workflow policy and input validity before creating a run. Deleting the user or revoking the required permission prevents later executions; another project owner is not substituted. Saving the integration as another authorized user binds execution to that user.

Extracted workflow values must satisfy the workflow's declared survey input contract. Unknown variables, missing required answers or invalid types prevent a run. As with other integration dispatch failures, the webhook can still return HTTP 204; check the workflow run list and server log to confirm execution. The resulting run records immutable inputs and integration provenance and follows the normal EX execution and admission policies. Workflow integrations use the existing project matcher and extractor interface. [Workflow triggers](Workflow-Triggers) remain available independently, with their own owner, credentials and replay handling.

Reading, creating or deleting an alias for a workflow integration requires current workflow view and start permission for both the requesting user and the saved execution user. Editing its matchers or value extractors has the same requirement. A project-wide alias can reach every searchable integration, so its administration checks every searchable workflow target. Private workflow integrations do not restrict unrelated project-wide aliases. Template-only aliases retain their usual resource permissions.

Aliases are bearer credentials bound to the mutable integration or project. An authorized save that selects a workflow, or enables **Global alias** for a workflow integration, grants existing holders of matching alias URLs access to that workflow under the saved editor's execution principal. Changing a past recipient's project membership does not revoke a copied external URL. Remove old aliases before reconfiguration and create new ones afterward if those recipients must lose access.

If an alias is unavailable to the current user, the UI hides its URL and controls while keeping template integrations usable. A disabled or deleted execution user must be replaced through an authorized save of the workflow integration.

Project backup and restore preserve the workflow target by name but do not transfer its execution user. After restoring a workflow integration, an authorized user must open and save it before it can start workflows. This prevents an imported definition from silently gaining an unrelated account's execution authority.

Users who can manage integrations but cannot list workflows can still manage template integrations. The workflow name is unavailable to them; a denied workflow list does not hide the integration page.

## Auth secrets

Token, HMAC, GitHub and Bitbucket authentication compare the request with one shared secret: the value of a String key or the password of a login/password key.
Basic authentication needs a login as well and accepts only a login/password key.
Saving an integration checks that the selected key belongs to the project, is a shared Key Store key and fits the authentication method; otherwise the request is rejected with HTTP 400.
A key that cannot supply a nonempty secret at delivery time refuses the request, so an empty secret never matches a request without the header.

## HMAC authentication

Select **HMAC** (`hmac`, SHA-256) or **HMAC (SHA-512)** (`hmac-sha512`) and set **Auth header** to the request header carrying the signature, for example `X-Signature`.
Select a Key Store String key, whose value is the shared HMAC secret, or a login/password credential, whose password is used.
The sender signs the exact request-body bytes and places the lowercase hexadecimal digest in that header without a `sha256=` or `sha512=` prefix.
The GitHub and Bitbucket authentication modes keep their separate prefixed signature formats.

SHA-512 requires a nonempty header name and a credential reference when the integration is saved.
At delivery time, an absent credential, a credential of another type, or an empty secret prevents task creation.
Keep the shared secret outside request bodies and URLs.
These integration signatures are separate from the versioned [Signed Webhooks](Signed-Webhooks) protocol used by workflow triggers and outbound deliveries.

<a id="matchers"></a>

## Matchers

With matchers, you can define parameters of the incoming request. When these parameters match, the selected template or workflow will be invoked.

<a id="value-extractors"></a>

## Value Extractors

With an extractor, you can take data from the request header or body (JSON field or string) and pass it to the task. Each extracted value has a **Variable type**:

* **Environment**: the value is added to the task's environment variables, overriding a variable of the same name from the variable group.
* **Task parameter**: the value becomes a task parameter, for example a survey variable or a prompt.

For template integrations, the task parameter `git_branch` is reserved for the task Git branch.
Enable the template’s **Branch** prompt (`allow_override_branch_in_task`) to accept this override.
Leading and trailing whitespace and a leading `refs/heads/` prefix are removed; for example, `refs/heads/feature/example` selects `feature/example`.
The parameter is removed from application-specific task parameters even when branch overrides are disabled.
Blank and non-string values leave the existing integration branch unchanged.
This convention selects branches, not tags; it does not convert `refs/tags/` payloads to a branch.
Normal task validation and admission still apply; an invalid branch prevents task creation even though the webhook may return HTTP 204.
Repositories using shared checkout keep their configured repository branch.
Workflow integrations continue to treat extractor values as workflow survey answers; this template-only convention does not override workflow node branches.

<a id="task-parameters"></a>

## Task parameters

Integrations can trigger tasks with parameters. Use value extractors to build a JSON payload for task parameters and configure the template to accept prompted values.

<a id="notes-on-aliases-and-matchers"></a>

## Notes on aliases and matchers

A project alias (the URL above the integration list) is shared by integrations with **Global alias** (`searchable`) enabled. Semaphore EX checks their matchers and starts the targets whose matchers match. With **Global alias** disabled, an integration can use its own alias without evaluating matchers. A searchable integration runs through project aliases only and needs at least one matcher; all its matchers must pass. Its per-integration aliases do not execute it. Prefer token/HMAC authentication as needed and pass parameters via extractors.
