<a id="docker"></a>

Use `ghcr.io/freefair/semaphore-ex` for the server and `ghcr.io/freefair/semaphore-ex-runner` for remote runners.
Pin both to an EX release tag for controlled upgrades; `latest` follows the current final EX image.
The example below pins the published `v2.20.24-ex.2.1.11` release and uses SQLite for a single-node installation.

## Compose setup

Provide a strong administrator password and a stable access-key encryption key through your environment or a local, untracked `.env` file.
Generate a 32-byte base64 encryption key with `openssl rand -base64 32` and keep it with your protected backup material.
Use the same key when recreating the container.

Create `compose.yaml`:

```yaml
services:
  semaphore:
    image: ghcr.io/freefair/semaphore-ex:v2.20.24-ex.2.1.11
    restart: unless-stopped
    ports:
      - "127.0.0.1:3000:3000"
    environment:
      SEMAPHORE_DB_DIALECT: sqlite
      SEMAPHORE_DB_PATH: /var/lib/semaphore
      SEMAPHORE_ADMIN: admin
      SEMAPHORE_ADMIN_NAME: Admin
      SEMAPHORE_ADMIN_EMAIL: semaphore@example.com
      SEMAPHORE_ADMIN_PASSWORD: ${SEMAPHORE_ADMIN_PASSWORD:?Set an administrator password}
      SEMAPHORE_ACCESS_KEY_ENCRYPTION: ${SEMAPHORE_ACCESS_KEY_ENCRYPTION:?Set an encryption key}
    volumes:
      - semaphore-data:/var/lib/semaphore
      - semaphore-config:/etc/semaphore
volumes:
  semaphore-data:
  semaphore-config:
```

```bash
docker compose up -d
docker compose logs semaphore
```

Open [http://localhost:3000](http://localhost:3000) and sign in with the supplied administrator credentials.
The loopback binding is for local access; configure [a TLS reverse proxy](Reverse-Proxy) for remote users.
The config volume preserves setup-generated configuration and cookie keys; the data volume preserves SQLite.
Tasks may also require persistent state or file artifacts outside those volumes; see [Architecture](Architecture#file-cache).

## External databases and high availability

For MySQL/MariaDB or PostgreSQL, configure `SEMAPHORE_DB_DIALECT`, `SEMAPHORE_DB_HOST`, `SEMAPHORE_DB_PORT`, `SEMAPHORE_DB`, `SEMAPHORE_DB_USER` and `SEMAPHORE_DB_PASS` for the selected database.
Use the repository's [Compose examples](https://github.com/freefair/semaphore-ex/tree/develop/deployment/compose) as deployment examples and verify the image/version and persistence choices before use.
SQLite is not supported for [HA](High-Availability), which additionally requires shared SQL, Redis and consistent configuration across nodes.

## Secrets supplied through files

The server wrapper supports `_FILE` for database user/password, administrator login/password, LDAP password and access-key encryption.
This is a specific list, not a generic suffix supported by every setting.
A normal value and its `_FILE` variant are mutually exclusive.

For example, replace `SEMAPHORE_ADMIN_PASSWORD` in the service environment with:

```yaml
services:
  semaphore:
    environment:
      SEMAPHORE_ADMIN_PASSWORD_FILE: /run/secrets/semaphore_admin_password
    secrets:
      - semaphore_admin_password
secrets:
  semaphore_admin_password:
    file: ./semaphore_admin_password.txt
```

The example is a fragment to combine with the complete service above; protect the source file and keep it out of version control.
See [container bootstrap settings](Configuration-Schemas#container-bootstrap-settings) for the complete wrapper contract.

<a id="installing-additional-python-dependencies"></a>

## Installing Additional Python Dependencies

Some Ansible modules, collections, and Python apps need extra Python packages that are not included in the image.
Both the server image (`ghcr.io/freefair/semaphore-ex`) and the runner image (`ghcr.io/freefair/semaphore-ex-runner`) can install them automatically on container start.

To use this feature:

1. Create a `requirements.txt` file with your Python dependencies. See the [pip requirements file format](https://pip.pypa.io/en/stable/reference/requirements-file-format/).
2. Mount it into the container as `requirements.txt` inside the config directory. The config directory is set by `SEMAPHORE_CONFIG_PATH` and defaults to `/etc/semaphore`.

Example `requirements.txt`:

```
netaddr
pywinrm[kerberos]
hvac>=2.0
```

Example update to your `docker-compose.yml`:

```yaml
services:
  semaphore:
    restart: unless-stopped
    ports:
      - 3000:3000
    image: ghcr.io/freefair/semaphore-ex:latest
    volumes:
      - ./requirements.txt:/etc/semaphore/requirements.txt:ro
```

The same works for a runner container:

```yaml
services:
  runner:
    restart: unless-stopped
    image: ghcr.io/freefair/semaphore-ex-runner:latest
    volumes:
      - ./requirements.txt:/etc/semaphore/requirements.txt:ro
```

Or with plain `docker run`:

```bash
docker run -p 3000:3000 \
  -v "$(pwd)/requirements.txt:/etc/semaphore/requirements.txt:ro" \
  ghcr.io/freefair/semaphore-ex:latest
```

<a id="how-it-works"></a>

### How it works

During startup the container checks for `${SEMAPHORE_CONFIG_PATH}/requirements.txt`. If the file exists, it runs:

```bash
pip3 install --upgrade -r ${SEMAPHORE_CONFIG_PATH}/requirements.txt
```

If the file is missing, the container logs `No additional python dependencies to install` and continues.

Things to keep in mind:

- **Packages go into the Ansible virtual environment.** The image puts the bundled Ansible venv first on `PATH`, so `pip3` installs into that venv rather than the system Python. Ansible and Python apps running in the container see the packages. There is no need for `--break-system-packages`.
- **Installation runs on every start**, not only the first one. Packages are not persisted between container recreations, so a container restart with a fresh filesystem installs them again. This requires network access to PyPI (or your configured index) at startup.
- **A failed install stops the container.** If `pip3` exits with an error (a typo in a package name, a missing build dependency, or no network), the container exits before Semaphore starts. Check the container logs for the pip output.
- **Packages that need compilation** (for example some crypto or database drivers) may fail because the image does not ship a compiler. Prefer wheels, or build a custom image for those.

<a id="alternative-custom-image"></a>

### Alternative: custom image

If you have many dependencies, need system packages, or want faster and offline startups, bake the packages into your own image instead:

```dockerfile
FROM ghcr.io/freefair/semaphore-ex:latest

COPY requirements.txt /tmp/requirements.txt
RUN pip3 install --no-cache-dir -r /tmp/requirements.txt
```

No virtual environment activation is needed. The base image already sets `PATH` and `VIRTUAL_ENV` to the bundled Ansible venv and switches to the `semaphore` user, which owns that venv. `pip3` in a derived image therefore resolves to the venv's pip and installs there, exactly like the startup hook does.

The same approach works with `ghcr.io/freefair/semaphore-ex-runner` as the base image.
