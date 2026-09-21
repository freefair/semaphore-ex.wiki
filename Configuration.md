<a id="configuration"></a>

Start with the loading guide and use the reference for exact parameter names.

| Guide | Contents |
|---|---|
| [Configuration file](Configuration-File) | YAML and JSON, lookup order, server/runner examples, secrets, restart behavior |
| [Environment variables](Environment-Variables) | Scalar, array and object values; override precedence |
| [Feature flags](Feature-Flags) | Feature availability, enable switches and lifecycle controls, with links to each feature |
| [Complete parameter reference](Configuration-Reference) | Every startup parameter, environment binding, type, default and meaning |
| [Additional schemas](Configuration-Schemas) | Logger fields, encryption keys file, native and Docker bootstrap variables |
| [CLI reference](CLI-Commands) | Command-line flags and defaults |

<a id="configuration-options"></a>

## Configuration options

Use the [complete parameter reference](Configuration-Reference).
It replaces the former partial table so there is one authoritative list of names and bindings.

<a id="feature-controls"></a>

## Feature controls

See [Feature flags](Feature-Flags) for the full list of reported feature flags, startup enable switches, compatibility fields and backend capabilities, with links to each feature.
Reported availability, configured enablement and user permissions are separate controls.
A feature can be included while disabled or unconfigured on a particular instance.

<a id="frequently-asked-questions"></a>
<a id="1-how-to-configure-a-public-url-for-semaphore-ui"></a>

## Public URL

Set `web_host` or `SEMAPHORE_WEB_ROOT` to the URL users open, including any path prefix.
For example, use `https://semaphore.example.org/semaphore` when that is the reverse-proxy URL.
The internal listener is configured separately using `interface` and `port`.

<a id="where-to-start"></a>

## Where to start

Create the [server configuration](Configuration-File#server-example), supply secrets through the service environment and start Semaphore.
Restart it after changing startup settings.
