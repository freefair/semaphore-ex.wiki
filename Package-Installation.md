<a id="package-manager"></a>

Download packages from the [Semaphore EX releases](https://github.com/freefair/semaphore-ex/releases).
The package is named `semaphore-ex` and installs `/usr/bin/semaphore`.
It conflicts with the upstream `semaphore` package because both install that executable.
Plan a backed-up migration before replacing an existing installation.

## Verify the package

Choose a release and architecture, download its matching checksum file and signature, and follow [signature verification](Binary-Installation#download-and-verify) before installing.
These examples use the published EX release `v2.20.26-ex.2.1.12`.
Replace `amd64` with `arm64` for an ARM64 host.

### Debian / Ubuntu (x64)

```bash
curl -fLO https://github.com/freefair/semaphore-ex/releases/download/v2.20.26-ex.2.1.12/semaphore-ex_2.20.26-ex.2.1.12_linux_amd64.deb
# Verify the downloaded package against the signed checksum file first.
sudo apt install ./semaphore-ex_2.20.26-ex.2.1.12_linux_amd64.deb
```

### RHEL / Rocky Linux / AlmaLinux / Fedora (x64)

```bash
curl -fLO https://github.com/freefair/semaphore-ex/releases/download/v2.20.26-ex.2.1.12/semaphore-ex_2.20.26-ex.2.1.12_linux_amd64.rpm
# Verify the downloaded package against the signed checksum file first.
sudo dnf install ./semaphore-ex_2.20.26-ex.2.1.12_linux_amd64.rpm
```

<a id="debian--ubuntu-arm64"></a>
<a id="centos-x64"></a>
<a id="centos-arm64"></a>

## Configure and run

Install task dependencies and prepare a dedicated service user using [Manual installation](Manual-Installation).
The package includes Semaphore, not a complete Ansible/Terraform execution environment or a preconfigured database.
Run setup under the account that will own the configuration and data:

```bash
semaphore version
semaphore setup
semaphore server --config ./config.json
```

Use the actual configuration path printed by setup.
The default listener is [http://localhost:3000](http://localhost:3000); add [TLS](Reverse-Proxy) for remote access.
For a persistent service, follow [Run as a service](Binary-Installation#run-as-a-service).
