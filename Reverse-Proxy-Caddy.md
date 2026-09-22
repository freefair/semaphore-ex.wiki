<a id="caddy-config"></a>

Caddy's `reverse_proxy` supports WebSocket upgrades. For a public hostname,
Caddy automatically obtains and renews HTTPS certificates, so minimal
configuration is needed.

Example `/etc/caddy/Caddyfile` config:

```
example.com {
    reverse_proxy 127.0.0.1:3000 {
        header_up X-Real-IP {client_ip}
    }
}
```

If Caddy can't request a TLS cert using ACME (e.g. due to firewall or using internal domains), then add `tls internal` to the config.
