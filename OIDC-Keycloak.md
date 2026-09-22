<a id="keycloak-config"></a>

```yaml title="config.json"
{
  "oidc_providers": {
    "keycloak": {
      "display_name": "Sign in with keycloak",
      "provider_url": "https://keycloak.example.com/realms/master",
      "client_id": "***",
      "client_secret_file": "/run/secrets/semaphore-oidc-keycloak-client-secret",
      "redirect_url": "https://semaphore.example.com/api/auth/oidc/keycloak/redirect"
    }
  }
}
```

<a id="idp-initiated-login"></a>

## IdP-initiated login

Semaphore does not implement IdP-initiated login. `allow_idp_initiated` is not a
supported provider option, and there is no `/initiate` route. Start the supported
application-initiated authorization-code flow from Semaphore's provider button or
configure the Keycloak client **Home URL** (called *Base URL* in older versions) as:

```
https://semaphore.example.com/api/auth/oidc/keycloak/login
```

Opening this URL starts the normal Authorization Code flow from Semaphore.

<a id="related-github-issues"></a>
<a id="related-github-discussions"></a>

## Troubleshooting and support

Check the [EX OpenID Connect guide](OpenID-Connect) for callback paths, claims and supported flows.
Report product problems in the [Semaphore EX issue tracker](https://github.com/freefair/semaphore-ex/issues), including your EX version and redacted configuration.
