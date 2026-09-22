<a id="pocket-id-config"></a>

```json title="config.json"
"oidc_providers": {
    "pocketid": {
        "display_name": "Sign in with PocketID",
        "provider_url": "https://<your-pocket-id-url>",
        "client_id": "<client-id-from-pocket-id>",
        "client_secret_file": "/run/secrets/semaphore-oidc-pocketid-client-secret",
        "redirect_url": "https://<your-semaphore-ex-url>/api/auth/oidc/pocketid/redirect/",
        "scopes": [
            "openid",
            "profile",
            "email"
        ],
        "username_claim": "email",
        "name_claim": "given_name"
    }
}
```

Register the callback URL above in your Pocket ID OIDC client.
Use the [EX OpenID Connect guide](OpenID-Connect) for the supported authentication flow and claim mapping.
