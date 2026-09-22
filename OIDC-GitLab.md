<a id="gitlab-config"></a>

```json title="config.json"
{
	"oidc_providers": {
        "gitlab": {
            "display_name": "Sign in with GitLab",
            "color": "orange",
            "icon": "gitlab",
            "provider_url": "https://gitlab.com",
            "client_id": "***",
            "client_secret_file": "/run/secrets/semaphore-oidc-gitlab-client-secret",
            "redirect_url": "https://your-domain.com/api/auth/oidc/gitlab/redirect",
            "username_claim": "|",
            "order": 3
        }
	}
}
```

See [OpenID Connect in Semaphore EX](OpenID-Connect) for the authentication flow and configuration contract.
