<a id="kerberos-authentication"></a>

Semaphore supports Kerberos authentication when running playbooks against **Windows hosts via WinRM**.

<a id="inventory-configuration"></a>

## Inventory configuration

```ini
[windows]
hostname

[windows:vars]
ansible_port=5985
ansible_connection=winrm
ansible_winrm_server_cert_validation=validate
ansible_winrm_transport=kerberos
ansible_winrm_kinit_mode=managed
ansible_winrm_scheme=https
```

Also make sure:

* A username and password are provided (Semaphore credentials)
* The user format is `domain\\username` (e.g., `CORP\\admin`) if needed

The key setting is:

```ini
ansible_winrm_kinit_mode=managed
```

This tells Ansible to **automatically acquire a Kerberos ticket** using the provided username/password without requiring you to manually run kinit.

<a id="example-playbook"></a>

##  Example Playbook

```yaml
- hosts: all
  gather_facts: false

  tasks:
    - win_ping:
```

This verifies basic connectivity using WinRM + Kerberos.

<a id="semaphore-ui-host-requirements"></a>

## Semaphore UI host requirements

On the Semaphore host, install the following packages:

```bash
sudo apt install libkrb5-dev krb5-user
```

Then edit `/etc/krb5.conf` and set your default realm (domain name):

```ini
[libdefaults]
  default_realm = YOUR.DOMAIN.NAME
```

This must match your Active Directory domain.

<a id="notes"></a>

## Notes

* You do not need to run kinit manually — Ansible handles ticket acquisition when `ansible_winrm_kinit_mode=managed` is set.

* `ansible_winrm_transport=kerberos` is required for Kerberos. `ntlm` selects NTLM
  and does not use the Kerberos ticket acquired by `kinit`.
* Use HTTPS and validate the WinRM server certificate. Install the issuing CA on the
  runner or Semaphore host; do not disable certificate validation in a production
  inventory.
