<a id="kubernetes-helm-chart"></a>

Semaphore EX publishes server and runner container images, but this repository does not publish an EX-specific Helm chart.
The [upstream chart](https://artifacthub.io/packages/helm/semaphoreui/semaphore) is an external deployment option whose defaults select upstream Semaphore.
Override its image explicitly and review the rendered resources for your environment.

## Inspect and configure

```bash
helm repo add semaphoreui https://semaphoreui.github.io/charts
helm repo update
helm show chart semaphoreui/semaphore
helm show values semaphoreui/semaphore > values.yaml
```

Pin the chart version you reviewed with `--version <chart-version>` on subsequent commands.
In the reviewed chart, the image keys are `image.repository` and `image.tag`:

```yaml
image:
  repository: ghcr.io/freefair/semaphore-ex
  tag: v2.20.0-ex.2.1
```

This is an image override, not a complete production values file.
Configure database connectivity, persistent volumes, the public URL and ingress/TLS before installation.
The inspected upstream values default to `database.type: bolt`, which Semaphore EX rejects. Select a supported database and verify the rendered configuration; for an external PostgreSQL or MySQL database, use `database.type: postgres` or `database.type: mysql` and provide its connection settings and credential Secret. Changing only the image is insufficient.
Use the chart's existing-Secret references for credentials; `secrets.existingSecret` supplies the cookie and access-key encryption material using the configured key names.
Keep credentials outside versioned values files.
The chart's `appVersion` is upstream metadata and does not identify the selected EX image.

## Render, apply and verify

Render with `helm template` using your chosen chart version and values before running `helm upgrade --install`.
Review the resulting image, mounts and Secret references without printing secret contents.
For multiple server replicas, configure [High availability](High-Availability); increasing a replica count alone does not enable it.

After installation, verify rollout/readiness, sign in, and inspect authenticated `/api/info` for `edition: enhanced` and the expected version/source revision.
Confirm the configured database, persistence and a non-destructive task work in your cluster.

Installing the server on Kubernetes is separate from using the [Kubernetes executor](Kubernetes-Executor), which creates Pods for task execution.
Remote EX runners use `ghcr.io/freefair/semaphore-ex-runner` and their own [registration and configuration](Runners).
