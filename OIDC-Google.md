<a id="google-config"></a>

```json title="config.json"
{
    "oidc_providers": {
        "google": {
            "color": "blue",
            "icon": "google",
            "display_name": "Sign in with Google",
            "provider_url": "https://accounts.google.com",
            "client_id": "***.apps.googleusercontent.com",
            "client_secret_file": "/run/secrets/semaphore-oidc-google-client-secret",
            "redirect_url": "https://your-domain.com/api/auth/oidc/google/redirect",
            "username_claim": "|",
            "name_claim": "name",
            "order": 2
        }
    }
}
```
