<a id="binary-file"></a>

Install **Semaphore EX** from the [fork releases](https://github.com/freefair/semaphore-ex/releases).
Use the EX release assets named below to obtain this product.
Release assets use the prefix `semaphore-ex_`; the executable inside is still named `semaphore`.

## Download and verify

The commands below use the published release `v2.20.26-ex.2.1.12` as a pinned example.
Choose an EX release from the release list and keep the archive, checksum file and signature on that same version.
Native installations also need Git and the automation tools used by their tasks; see [Manual installation](Manual-Installation).

### Linux (x64)

```bash
version=2.20.26-ex.2.1.12
base="https://github.com/freefair/semaphore-ex/releases/download/v${version}"
curl -fLO "${base}/semaphore-ex_${version}_linux_amd64.tar.gz"
curl -fLO "${base}/semaphore-ex_${version}_checksums.txt"
curl -fLO "${base}/semaphore-ex_${version}_checksums.txt.sig"
curl -fLo semaphore-ex-release.asc https://raw.githubusercontent.com/freefair/semaphore-ex/develop/deployment/packaging/semaphore-ex-release.asc
gpg --import semaphore-ex-release.asc
gpg --verify "semaphore-ex_${version}_checksums.txt.sig" "semaphore-ex_${version}_checksums.txt"
sha256sum --check --ignore-missing "semaphore-ex_${version}_checksums.txt"
tar -xzf "semaphore-ex_${version}_linux_amd64.tar.gz"
./semaphore version
./semaphore setup
```

Confirm the release-signing key through a trusted copy of the product repository before trusting it.
Proceed only when signature and checksum verification succeed.

### Linux (ARM64)

Use the same procedure with `linux_arm64.tar.gz` in place of `linux_amd64.tar.gz`.
The release page also lists other supported architectures.

### Windows (x64)

Download `semaphore-ex_2.20.26-ex.2.1.12_windows_amd64.zip` and the matching signed checksum files from the same release.
Verify the signature with GnuPG and compare the archive's `Get-FileHash -Algorithm SHA256` value with the signed checksum entry before extracting.

```powershell
Expand-Archive -Path .\semaphore-ex_2.20.26-ex.2.1.12_windows_amd64.zip -DestinationPath .\semaphore-ex
Set-Location .\semaphore-ex
.\semaphore.exe setup
.\semaphore.exe server --config .\config.json
```

Ansible execution requires a suitable Linux/macOS execution environment or a remote Linux runner.
The server's operating system does not install the task applications for you.

## Start the server

Use the configuration path printed by setup:

```bash
./semaphore server --config ./config.json
```

The default listener uses [HTTP on port 3000](http://localhost:3000).
Configure [TLS or a reverse proxy](Reverse-Proxy) before exposing it to other machines.
Sign in and inspect `/api/info`; the full-product compatibility field is `edition: enhanced`.

<a id="run-as-a-service"></a>

### Run as a service

Create a dedicated service user and use the [manual service setup](Manual-Installation#extended-systemd-service).
The repository supplies [systemd examples](https://github.com/freefair/semaphore-ex/tree/develop/deployment/systemd).
A package installs `/usr/bin/semaphore`; an extracted binary can be installed at a path you manage.
Give the service user access to its configuration, data and task directories and to the required automation executables.

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now semaphore.service
sudo systemctl status semaphore.service
journalctl -u semaphore.service
```
