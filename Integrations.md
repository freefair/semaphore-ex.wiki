<a id="integrations"></a>

Integrations allow establishing interaction between Semaphore and external services, such as GitHub and GitLab.

![Integrations list](https://raw.githubusercontent.com/wiki/freefair/semaphore-ex/static/assets/integrations-list.webp)

The project webhook URL is shown above the list. Every integration has a name and the template it starts; click an integration to configure its matchers and value extractors.

![Integration details](https://raw.githubusercontent.com/wiki/freefair/semaphore-ex/static/assets/integration-detail.webp)

Using integration, you can trigger a specific template by calling a special endpoint (alias), for which you can configure one of the following authentication methods:
* GitHub Webhooks
* Bitbucket Webhooks
* Token
* HMAC (SHA-256)
* HMAC (SHA-512)
* Basic authentication
* No authentication

The alias represents a URL in the following format: `/api/integrations/<random_string>`. It accepts `GET`, `POST`, and `OPTIONS` requests.

## HMAC authentication

Select **HMAC** (`hmac`, SHA-256) or **HMAC (SHA-512)** (`hmac-sha512`) and set **Auth header** to the request header carrying the signature, for example `X-Signature`.
Select a Key Store login/password credential; its password is the shared HMAC secret.
The sender signs the exact request-body bytes and places the lowercase hexadecimal digest in that header without a `sha256=` or `sha512=` prefix.
The GitHub and Bitbucket authentication modes keep their separate prefixed signature formats.

SHA-512 requires a nonempty header name and a credential reference when the integration is saved.
At delivery time, an absent credential, a credential of another type, or an empty password prevents task creation.
Keep the shared secret outside request bodies and URLs.
These integration signatures are separate from the versioned [Signed Webhooks](Signed-Webhooks) protocol used by workflow triggers and outbound deliveries.

<a id="matchers"></a>

## Matchers

With matchers, you can define parameters of the incoming request. When these parameters match, the template will be invoked.

<a id="value-extractors"></a>

## Value Extractors

With an extractor, you can take data from the request header or body (JSON field or string) and pass it to the task. Each extracted value has a **Variable type**:

* **Environment**: the value is added to the task's environment variables, overriding a variable of the same name from the variable group.
* **Task parameter**: the value becomes a task parameter, for example a survey variable or a prompt.

<a id="task-parameters"></a>

## Task parameters

Integrations can trigger tasks with parameters. Use value extractors to build a JSON payload for task parameters and configure the template to accept prompted values.

<a id="notes-on-aliases-and-matchers"></a>

## Notes on aliases and matchers

A project alias (the URL above the integration list) is shared by all integrations of the project: Semaphore checks the matchers of every integration and starts the templates whose matchers match. An integration can also have its own alias; requests to it start that integration without evaluating matchers. Prefer token/HMAC authentication as needed and pass parameters via extractors.
