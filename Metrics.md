<a id="metrics"></a>

> **Info**
>
> The metrics endpoint is available since **Semaphore version 2.20**. If you are running an older version, upgrade to use this feature.

Semaphore exposes a `GET /api/metrics` endpoint in the standard Prometheus text exposition format, so an existing Prometheus + Grafana setup can monitor the server without any external polling tool.

The endpoint exposes process/task metrics and the operational metric families listed below:

- **Process metrics:** Go runtime and process stats — goroutine count, memory (heap/resident), CPU time, GC pauses. These come for free from Prometheus's standard Go/process collectors.
- **Task metrics**, specific to Semaphore's own workload:
  - `semaphore_tasks_running` (gauge): number of tasks currently running, right now.
  - `semaphore_tasks_total{status}` (counter): total tasks that have finished, broken down by outcome: `success`, `error`, `stopped`.

Task metrics update when the current process accepts a task status transition.
They are process-local observations, not a SQL query over all historical or cluster-wide tasks.
Counters reset on process restart; scrape each server separately in HA and account for ownership changes when interpreting task gauges.

<a id="enabling-metrics"></a>

## Enabling metrics

The endpoint is disabled by default and requires HTTP Basic Auth with a static, service-level credential — not tied to any user account, since Prometheus can't do interactive login:

```json
{
  "metrics": {
    "enabled": true,
    "username": "prometheus",
    "password": "changeme"
  }
}
```

Or using environment variables:

```bash
SEMAPHORE_METRICS_ENABLED=true
SEMAPHORE_METRICS_USERNAME=prometheus
SEMAPHORE_METRICS_PASSWORD=changeme
```

<a id="metrics-options"></a>

### Metrics options

| Parameter  | Environment Variables         | Description |
| ---------- | ------------------------------ | ------------ |
| `enabled`  | `SEMAPHORE_METRICS_ENABLED`    | Turn the `/api/metrics` endpoint on or off. Disabled by default. |
| `username` | `SEMAPHORE_METRICS_USERNAME`   | Basic Auth username required to scrape the endpoint. |
| `password` | `SEMAPHORE_METRICS_PASSWORD`   | Basic Auth password required to scrape the endpoint (sensitive). |

If `enabled` is left `false` (the default), or the credentials are missing or wrong, every request to `/api/metrics` returns `401 Unauthorized`.

<a id="scraping-with-prometheus"></a>

## Scraping with Prometheus

Configure a scrape job with `basic_auth` using the credentials above:

```yaml
scrape_configs:
  - job_name: semaphore
    metrics_path: /api/metrics
    basic_auth:
      username: prometheus
      password: changeme
    static_configs:
      - targets: ["<semaphore-host>:3000"]
```

<a id="viewing-metrics-in-grafana"></a>

## Viewing metrics in Grafana

Grafana's **Explore** view lets you run any PromQL query against the metrics directly and see the raw results, without building a dashboard first:

![Grafana Explore showing scraped Semaphore metrics](https://raw.githubusercontent.com/wiki/freefair/semaphore-ex/static/assets/semaphore-grafana-explore.png)

A dashboard can then be built on top of the same metrics — this example covers both categories with four panels: tasks running, tasks total by outcome, goroutines, and process resident memory.

![Grafana dashboard with Semaphore panels](https://raw.githubusercontent.com/wiki/freefair/semaphore-ex/static/assets/semaphore-grafana-dashboard.png)

## Operational metric families

The same endpoint also exposes these registered families.
Labeled series appear when the relevant component records an observation; enabling metrics does not enable the underlying feature.
Histogram families include the standard `_bucket`, `_sum` and `_count` series.

| Metric | Meaning / label dimensions |
|---|---|
| `semaphore_enhanced_actions_total` | Audited actions by allowlisted `action`, `outcome`, `source` |
| `semaphore_enhanced_dependency_healthy` | Last observed dependency health by `dependency` |
| `semaphore_enhanced_dependency_failures_total` | Observed dependency failures by `dependency` |
| `semaphore_enhanced_dependency_latency_seconds` | Dependency latency histogram by `dependency` |
| `semaphore_enhanced_queue_depth` | Current observed depth by allowlisted `queue` |
| `semaphore_enhanced_dropped_records_total` | Dropped observability records by `sink`, `reason` |
| `semaphore_audit_export_pending_events` | Retained SQL audit events after each `destination` cursor |
| `semaphore_audit_export_oldest_pending_seconds` | Oldest pending audit event age by `destination` |
| `semaphore_audit_export_errors_total` | Failed Syslog/HEC send attempts by `destination`, counted per server process |
| `semaphore_audit_webhook_oldest_queued_age_seconds` | Age of the oldest queued audit delivery |
| `semaphore_audit_webhook_attempts_total` | Audit delivery attempts |
| `semaphore_audit_webhook_successes_total` | Successful audit deliveries |
| `semaphore_audit_webhook_permanent_failures_total` | Audit deliveries moved to terminal failure |
| `semaphore_audit_webhook_redaction_failures_total` | Audit events rejected by the export allowlist |
| `semaphore_docker_resource_cpu_usage_nanoseconds` | Latest one-shot CPU usage sample by container `role` |
| `semaphore_docker_resource_memory_bytes` | Latest one-shot memory sample by `role` |
| `semaphore_docker_resource_pids` | Latest one-shot PID sample by `role` |
| `semaphore_docker_policy_denials_total` | Denials by stable `rule` |
| `semaphore_docker_image_pull_duration_seconds` | Resolution-duration histogram by `source`, `role` |
| `semaphore_docker_cleanup_failures_total` | Cleanup failures by `resource` |
| `semaphore_docker_reconciliation_total` | Reconciliation observations by `state` |
| `semaphore_docker_orphans_total` | Orphan lifecycle reports by `state` |
| `semaphore_docker_telemetry_dropped_events_total` | Telemetry queue drops by `reason` |
| `semaphore_kubernetes_api_latency_seconds` | API-duration histogram by namespaced `operation` |
| `semaphore_kubernetes_reconnects_total` | Watch/log reconnects by `stream` |
| `semaphore_kubernetes_denials_total` | Denials by stable `rule` |
| `semaphore_kubernetes_cleanup_failures_total` | Cleanup failures by `resource` |
| `semaphore_kubernetes_reconciliation_total` | Reconciliation observations by `state` |
| `semaphore_kubernetes_orphans_total` | Observed orphan candidates |
| `semaphore_kubernetes_quarantines_total` | Reconciliation quarantines |
| `semaphore_kubernetes_telemetry_dropped_events_total` | Telemetry drops by `reason` |

Labels deliberately exclude task/runner IDs, image names, namespaces, raw error text and credentials.
Docker resource gauges hold the latest received sample for a fixed role; they are not aggregate CPU/memory usage across all containers.
Dependency health is an observed/initialized value, not a continuous external probe.

Use [audit delivery history](Audit-Webhook-Export), [Docker diagnostics](Docker-Executor#observability) and [Kubernetes diagnostics](Kubernetes-Executor#restart-reconciliation-and-garbage-collection) to investigate the associated state.

See [audit export metrics](Audit-Log#export-metrics) for HA aggregation and retention semantics. Destination labels are configured IDs; keep them free of secrets.
