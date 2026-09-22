<a id="authentik-config"></a>

```yaml title="config.json"
{
  "oidc_providers": {
    "authentik": {
      "display_name": "Sign in with Authentik",
      "provider_url": "https://authentik.example.com/application/o/<slug>/",
      "client_id": "<client-id>",
      "client_secret_file": "/run/secrets/semaphore-oidc-authentik-client-secret",
      "redirect_url": "https://semaphore.example.com/api/auth/oidc/authentik/redirect/",
      "scopes": ["openid", "profile", "email"],
      "username_claim": "preferred_username",
      "name_claim": "preferred_username"
    }
  }
}
```

Follow the [EX OpenID Connect guide](OpenID-Connect) for provider configuration and callback behavior.
Report product problems in the [Semaphore EX issue tracker](https://github.com/freefair/semaphore-ex/issues).
