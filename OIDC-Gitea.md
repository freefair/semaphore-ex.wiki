<a id="gitea-config"></a>

```json title="config.json"
"oidc_providers": {
    "gitea": {
        "icon": "git",
        "display_name": "Sign in with gitea instance",
        "client_id": "123-456-789",
        "client_secret_file": "/run/secrets/semaphore-oidc-gitea-client-secret",
        "redirect_url": "https://your-semaphore.tld/api/auth/oidc/gitea/redirect",
        "endpoint": {
            "auth": "https://your-gitea.tld/login/oauth/authorize",
            "token": "https://your-gitea.tld/login/oauth/access_token",
            "userinfo": "https://your-gitea.tld/api/v1/user"
        },
        "scopes": ["read:user", "user:email"],
        "username_claim": "login",
        "email_claim": "email",
        "name_claim": "full_name",
        "order": 1
    }
}
```

In your `gitea` instance, go to `https://your-gitea.tld/user/settings/applications` and create a new `oauth2` application.
As redirect URI use `https://your-semaphore.tld/api/auth/oidc/gitea/redirect`.

Set `username_claim`, `email_claim`, and `name_claim` to fields returned by your
Gitea user-information endpoint. Test the complete authorization-code flow with a
non-administrator account before enabling it for a wider audience.
