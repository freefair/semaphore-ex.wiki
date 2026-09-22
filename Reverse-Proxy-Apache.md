<a id="apache-config"></a>

Make sure you have enabled following Apache modules:

```bash
sudo a2enmod proxy
sudo a2enmod proxy_http
sudo a2enmod proxy_wstunnel
sudo a2enmod ssl
```

Add following virtual host to your Apache configuration:

```apache
<VirtualHost *:443>

    ServerName example.com

    ServerAdmin webmaster@localhost

    SSLEngine on
    SSLCertificateFile /path/to/example.com.crt
    SSLCertificateKeyFile /path/to/example.com.key

    ProxyPreserveHost On
    ProxyRequests Off

    # Put the WebSocket route before the catch-all route. Semaphore pings every
    # 108 seconds and closes a connection after 120 seconds without a pong.
    ProxyPass        "/api/ws" "ws://127.0.0.1:3000/api/ws" timeout=3600
    ProxyPassReverse "/api/ws" "ws://127.0.0.1:3000/api/ws"

    ProxyPass        "/" "http://127.0.0.1:3000/"
    ProxyPassReverse "/" "http://127.0.0.1:3000/"
</VirtualHost>
```

This uses `mod_proxy_wstunnel` for a route that is always WebSocket. Apache
2.4.47 and later can also proxy the upgrade through `mod_proxy_http` with
`upgrade=websocket`; keep the explicit route when supporting older Apache 2.4
installations.
