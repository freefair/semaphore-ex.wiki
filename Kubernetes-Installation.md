<a id="kubernetes-helm-chart"></a>

Run Semaphore EX on Kubernetes using the EX container images and deployment definitions maintained for your cluster.
The product repository and release pipeline do not currently provide a Semaphore EX Helm chart.
There is therefore no EX chart repository or supported `helm install` command to copy from this guide.

## Container images

| Component | Image |
|---|---|
| Server | `ghcr.io/freefair/semaphore-ex` |
| Remote runner | `ghcr.io/freefair/semaphore-ex-runner` |

Pin the chosen EX release tag, for example `v2.20.24-ex.2.1.11`, instead of relying on a changing `latest` tag.
Use [Semaphore EX releases](https://github.com/freefair/semaphore-ex/releases) to select a release.
The server and runner are separate workloads with different startup configuration.

## Deployment requirements

Your Deployment or Helm templates must provide:

- A supported database: PostgreSQL, MySQL/MariaDB, or SQLite for a single server. BoltDB is not supported.
- Persistent database data and server configuration. The server image uses `/var/lib/semaphore` for its default data directory and `/etc/semaphore` for generated configuration.
- Stable encryption and cookie keys supplied through Kubernetes Secret references. Back them up alongside the database.
- Database and first-administrator configuration as described in [Docker installation](Docker-Installation) and [container bootstrap settings](Configuration-Schemas#container-bootstrap-settings).
- A Service for the configured HTTP port, normally `3000`, and ingress/TLS with WebSocket forwarding.
- An appropriate public `web_host`, writable task directories, and network access to the database, repositories and managed systems.

For a single-server SQLite deployment, avoid simultaneous old and new server Pods sharing the database during replacement.
For multiple server replicas, configure [High availability](High-Availability) with shared SQL, Redis and consistent configuration first. A replica count alone does not enable HA.

## Helm

You can maintain your own chart around the EX container contract above.
Inspect its rendered images, environment, Secret references, storage and rollout strategy before deploying.
A third-party chart or an image override is not an EX-maintained installation contract.
This guide does not claim that an external chart's defaults are compatible with EX.

## Verify the deployment

Check the workload rollout and server logs, sign in, and inspect authenticated `GET /api/info` for the expected version and source revision.
The full-product compatibility field is `edition: enhanced`.
Verify persistence across a controlled Pod replacement and run a non-destructive task suited to your environment.

Running the server on Kubernetes is separate from using the [Kubernetes executor](Kubernetes-Executor), which creates Pods for individual tasks.
Configure remote runners using [Runner setup](Runners).
