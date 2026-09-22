<a id="email"></a>

SMTP alerts are sent to project members whose personal email-alert preference is enabled.
The channel, project/task alert selection and template status filters must also allow the message; see [Notifications](Notifications).

## Configure SMTP

For authenticated SMTP on a submission port with STARTTLS support:

```yaml
email_alert: true
email_sender: semaphore@example.com
email_host: smtp.example.com
email_port: '587'
email_secure: true
email_tls: false
```

Supply `SEMAPHORE_EMAIL_USERNAME` and `SEMAPHORE_EMAIL_PASSWORD` through the service environment or secret store, then restart Semaphore.
Use **Test alerts** in project settings and confirm receipt by a project member who enabled email alerts.

## Transport modes

| Settings | Behavior |
|---|---|
| `email_secure: false` | Anonymous SMTP; the current branch does not use `email_tls` or attempt STARTTLS. |
| `email_secure: true`, `email_tls: false` | Authenticated SMTP using the standard SMTP client, which upgrades with STARTTLS when the server advertises it. `email_secure` is not a separate require-STARTTLS switch. |
| `email_secure: true`, `email_tls: true` | TLS from connection establishment, usually on port 465. Server-certificate verification is enabled. |

`email_tls_min_version` defaults to `1.2` and controls only the direct-TLS branch.
For that mode, configure the provider's direct-TLS port and set both `email_secure` and `email_tls` to true.
Do not combine a STARTTLS-only endpoint with `email_tls: true`.

If a test does not arrive, check the recipient's alert preference, SMTP endpoint/port and selected transport mode, then inspect the task/server log for the delivery result.
