<a id="high-availability"></a>

> **Info**
>
> High Availability is included in Semaphore EX and must be configured before use.

Semaphore EX supports active-active high availability (HA) deployments where multiple instances run simultaneously behind a load balancer. Ready instances serve UI/API traffic and coordinate scheduled work. Surviving nodes recover ownership through fenced SQL leases; remote executions are retained or reconciled using runner evidence. A failed local process does not move its running subprocess to another server, and ambiguous remote execution can remain quarantined.

<a id="architecture"></a>

## Architecture

A typical active-active deployment consists of the following components:

**Load Balancer** — Users connect through a load balancer (e.g. NGINX, HAProxy, or a cloud load balancer). The load balancer distributes HTTP and WebSocket traffic across the available Semaphore nodes.

**Semaphore Nodes** — Each node runs an identical instance of Semaphore EX. Any node can receive user requests, start automation jobs, process scheduled tasks, and send real-time updates. All nodes are equal — there is no primary or standby node.

**Shared Database** — All instances connect to a shared PostgreSQL or MySQL database. The database acts as the single source of truth for projects, templates, inventories, schedules, task history, user accounts, and RBAC configuration.

> **Warning**
>
> SQLite and BoltDB are not supported for HA deployments. Use PostgreSQL or MySQL.

**SQL coordination** — Schedule occurrences, workflow ownership and remote-task control use durable SQL records and fenced leases. Task history remains in SQL. Each server uses a process-local runtime task-state store; Redis is not the durable task queue.

**Redis** — A configured Redis endpoint supplies expiring membership heartbeats and bounded Pub/Sub notifications for live UI updates. Durable correctness does not rely on receiving every Pub/Sub event. Redis degradation can suspend coordinated-work acceptance while SQL-backed HTTP reads remain ready.

<a id="prerequisites"></a>

## Prerequisites

Before setting up HA you need:

* High Availability enabled in the server configuration.
* A shared **PostgreSQL** or **MySQL** database accessible from all nodes.
* A **Redis endpoint** accessible from all nodes. Choose a single Redis address or Sentinel discovery. Redis Cluster is not supported by these settings.
* A **load balancer** that supports HTTP and WebSocket traffic.
* Two or more servers to run Semaphore instances.

All Semaphore nodes must use the same database, Redis backend, and configuration (except for `ha.node_id`, which must be unique per node).

<a id="configuration"></a>

## Configuration

Enable HA by adding the `ha` block to your `config.json` on each node:

```json
{
  "dialect": "postgres",
  "postgres": {
    "host": "db.example.com:5432",
    "name": "semaphore",
    "user": "semaphore",
    "pass": "***"
  },

  "ha": {
    "enabled": true,
    "node_id": "node-1",
    "redis": {
      "addr": "redis.example.com:6379",
      "db": 0,
      "pass": "***"
    }
  },

  "cookie_hash": "...",
  "cookie_encryption": "...",
  "access_key_encryption": "..."
}
```

Each node must have a unique `ha.node_id`. All other configuration should be identical across nodes.

## Redis Sentinel

The example uses YAML (`--config config.yaml`); the same keys also work in `config.json`.
Set `ha.engine` to `redis_sentinel` to discover the current primary through Sentinel and reconnect after promotion without restarting Semaphore.
An omitted or empty engine selects the existing single-address `redis` mode.

```yaml
ha:
  enabled: true
  node_id: node-1
  engine: redis_sentinel
  redis_sentinel:
    master_name: semaphore
    addrs:
      - sentinel-1.example.com:26379
      - sentinel-2.example.com:26379
      - sentinel-3.example.com:26379
    db: 0
    tls: true
```

Supply data-node credentials through `SEMAPHORE_HA_REDIS_SENTINEL_USER` and `SEMAPHORE_HA_REDIS_SENTINEL_PASS`.
Sentinel's own credentials use the distinct `SEMAPHORE_HA_REDIS_SENTINEL_SENTINEL_USER` and `SEMAPHORE_HA_REDIS_SENTINEL_SENTINEL_PASS` variables.
Keep their values in the deployment's secret mechanism, outside committed configuration.
The address environment variable is a JSON array string, for example `SEMAPHORE_HA_REDIS_SENTINEL_ADDRS='["sentinel-1.example.com:26379","sentinel-2.example.com:26379"]'`.

Sentinel addresses require explicit ports.
Master names accept letters, digits, dots, underscores and hyphens.
Single-address `ha.redis.addr` retains its default port `6379` for a hostname, a hostname with an empty port, or a bracketed IPv6 address with an omitted or empty port; an empty address remains invalid for enabled HA.
Unknown engines and unusable selected backends fail startup.
Settings for the inactive backend are ignored, with a warning when its endpoint fields are populated.

TLS covers both Sentinel and discovered data nodes and verifies certificates by default, with TLS 1.2 as the minimum version.
The operating system trust store must trust the issuing CA, and data-node certificates must match the addresses Sentinel announces, including IP SANs when it announces IP addresses.
`tls_skip_verify` explicitly disables that verification and defaults to `false`.

Each server owns one shared connection pool for heartbeat, live-event and audit-lease consumers.
Redis failure can temporarily delay notifications and coordinated readiness; SQL/API refresh remains the recovery path for durable task and workflow state.
Redis replication and Sentinel promotion do not provide strong consistency for short-lived Redis leases.
The cluster dashboard shows the configured Sentinel backend identity rather than a stale primary address.
See [ADR 0047](ADR-0047-Redis-Sentinel-Compatibility) for the compatibility boundaries.

## Cluster membership dashboard

The Cluster Dashboard at `/cluster` is the operator view of Enhanced cluster membership.
It records one durable SQL row for every process lifetime and derives live state from a Redis heartbeat, so a restarted node is never confused with its earlier process.
The configured `ha.node_id` is the stable operator-managed identity and is required when HA is enabled.
Each process receives a fresh cryptographic boot identity at startup.

The dashboard refreshes its heartbeat every 10 seconds with a 30-second Redis TTL.
Redis `TIME`, rather than a node-local clock, supplies registration, observed, and liveness timestamps.
SQL history is retained for seven days after its last server-timed heartbeat, then removed; boot identities are never reused.

A node is Ready only if its SQL registration and live Redis heartbeat are both present, it uses the current cluster protocol and schema, it advertises the `cluster-dashboard` capability, and it is not draining.
Expired heartbeats appear as Stale.
Schema, protocol, or capability mismatches appear as Incompatible and cannot be Ready.
The schema identity includes both the upstream and EX migration heads. EX migration `2.20.11-ex1.2` provides storage for the complete identity; migrations must finish before a node registers. See [the migration decision](ADR-Independent-Migration-Histories#ha-schema-identity-storage).
Draining is an operator-controlled durable state that also prevents readiness.

The existing dashboard table shows node identity, state, last heartbeat, start time, version context, aggregate health counts, Redis diagnostics, and the separate live-event transport state.
No new navigation surface is required.

## Cross-node schedule coordination

The scheduler derives one immutable occurrence for every intended schedule fire.
Its identity binds the schedule ID, a digest of the relevant schedule definition, and the intended UTC instant.
An edit therefore cannot reuse a claim made for an older definition.

The occurrence is claimed in SQL with the configured node's boot identity, a monotonically increasing fencing token, and a database-server-derived lease expiry.
Every task creation re-checks that exact lease immediately before the insert.
The created task persists the occurrence key under a unique SQL constraint, then the occurrence records the task as complete.
If a node fails between these operations, a later claim discovers the unique task key and repairs the occurrence instead of creating another logical run.

Redis Pub/Sub distributes only bounded, lossy live-event notifications between WebSocket nodes.
It has a fixed channel name, message-size and subscriber-queue limits, echo/duplicate suppression, and reconnect backoff.
A missed Redis event can delay a browser update but cannot change or lose durable state: clients recover from the existing SQL-backed API refresh.

The cluster API returns `coordinator.sql_authoritative: true` independently of `coordinator.live_events`.
`healthy`, `degraded`, and `unavailable` describe only the live-notification path.
Operators should investigate a degraded Redis path, but must not infer that completed task or schedule state has become unavailable.

### Admin API

All cluster-node endpoints require an authenticated administrator.

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/api/cluster` | Dashboard summary with health aggregation and Redis diagnostics. |
| `GET` | `/api/cluster/nodes?limit=20&offset=0` | Paginated node history. `limit` is capped at 100. |
| `GET` | `/api/cluster/nodes/{boot_id}` | One process lifetime by immutable boot identity. |
| `POST` | `/api/cluster/nodes/{boot_id}/draining` | Persist an operator drain transition with `{"draining": true}` or `{"draining": false}`. |

The drain API is intentionally separate from the small dashboard table to keep the upstream UI surface unchanged.

> **Important:** The membership dashboard is an observability and readiness boundary only.
> Workflow progression and resilience verification remain separate boundaries and must not be inferred from a Ready dashboard state.

<a id="environment-variables"></a>

### Environment variables

Alternatively, configure HA using environment variables:

```bash
SEMAPHORE_HA_ENABLED=true
SEMAPHORE_HA_NODE_ID=node-1
SEMAPHORE_HA_REDIS_ADDR=redis.example.com:6379
SEMAPHORE_HA_REDIS_DB=0
SEMAPHORE_HA_REDIS_PASS=***
```

<a id="configuration-reference"></a>

### Configuration reference

| Config file option | Environment variable | Description |
| --- | --- | --- |
| `ha.enabled` | `SEMAPHORE_HA_ENABLED` | Enable High Availability mode. |
| `ha.node_id` | `SEMAPHORE_HA_NODE_ID` | Unique identifier for this node. |
| `ha.redis.addr` | `SEMAPHORE_HA_REDIS_ADDR` | Redis server address (e.g. `localhost:6379`). |
| `ha.redis.db` | `SEMAPHORE_HA_REDIS_DB` | Redis database number. |
| `ha.redis.pass` | `SEMAPHORE_HA_REDIS_PASS` | Redis server password. |
| `ha.redis.user` | `SEMAPHORE_HA_REDIS_USER` | Redis server username. |
| `ha.redis.tls` | `SEMAPHORE_HA_REDIS_TLS` | Enable TLS for the Redis connection. |
| `ha.redis.tls_skip_verify` | `SEMAPHORE_HA_REDIS_TLS_SKIP_VERIFY` | Skip TLS certificate verification for Redis. |

See [Configuration](Configuration) for the full list of available options.

## Task ownership recovery

Every remote-runner assignment receives a stable execution identity derived from the runner, task, and assignment generation.
The dispatching Semaphore process claims a renewable SQL task-control lease with its boot identity and a monotonically increasing fencing token before a runner can observe the assignment.
The lease is renewed only while that process is Ready and is released before the process finishes draining.

After an owner disappears, another Ready process may claim the expired control with a higher fence.
The takeover and the task row's recovery fence are committed atomically, so a paused former owner cannot later change task state.
The new owner then waits for a complete runner snapshot observed strictly after the ownership transfer.
A missed Semaphore heartbeat alone never proves that the remote execution stopped.

Recovery follows these evidence rules:

| Runner evidence | Recovery behavior |
| --- | --- |
| The exact execution is still running | Keep observing it without creating a replacement. |
| The exact execution reports a terminal status | Persist that same terminal result and finalize the task. |
| A complete post-transfer snapshot proves the exact execution absent | Requeue a not-yet-running task, stop a canceled task, or fail a running task without starting a duplicate execution. |
| Evidence is missing, stale, incomplete, or otherwise ambiguous | Keep the task nonterminal and quarantine recovery for operator review. |

For a not-yet-running assignment, recovery first revokes the assignment without enqueueing a replacement.
It requeues only after a strictly later complete runner snapshot proves that the revoked generation is absent.
This two-step transition prevents an old runner from starting work concurrently with a replacement.

Task Details uses the existing runner-details area to show the current and previous boot owner, fence, runner generation, evidence, recovery decision, and operator-safe reason.
A quarantined task offers **Retry safe recovery check**.
That action re-evaluates current evidence only while the receiving process still owns the current fence; it does not force a replacement or convert ambiguity into a terminal result.

The task endpoints use the existing project task permissions:

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/api/project/{project_id}/tasks/{task_id}/recovery` | Return value-free ownership, evidence, and recovery diagnostics. |
| `POST` | `/api/project/{project_id}/tasks/{task_id}/retry-recovery` | Retry the server-declared safe recovery check for a quarantined task. |

Recovery diagnostics never include task output, executor environment values, credentials, or the internal stable execution identifier.

## Workflow progression ownership

Every nonterminal workflow transition is serialized by a renewable SQL ownership lease.
The lease identifies the owning process by boot identity and carries a monotonically increasing fencing token.
A task-completion callback, approval decision, stop request, or periodic scan only wakes reconciliation; the durable SQL task, approval, desired-state, and node rows remain authoritative.

Before changing a run, a Semaphore process claims ownership and reloads all readiness from SQL.
Task creation, approval opening and completion, planner finalization, and run-status changes verify the same live fence in their database transaction.
If the lease expires during a transition, that transition is rejected and the next owner rebuilds progress from SQL.
The unique run/node task boundary and conditional approval boundary ensure that replay cannot create a second logical task or approval.

The periodic scan interleaves runs across projects rather than exhausting one project's backlog first.
When a node begins draining, it stops taking start and progression ownership, waits for in-flight transitions, releases their leases, and only then persists the node's Draining state.
If any worker or the persisted drain transition fails, already-drained workers resume so the node is not left partially drained.

Run payloads expose value-free `reconciliation_ownership` diagnostics with the current and previous boot owner, fence, lease age, transfer count, recovered state, and reconciliation lag.
The existing run view shows a compact recovery notice only after ownership actually transfers.
The cluster summary exposes `coordinator.workflow_progression` for nonterminal runs:

| Field | Meaning |
| --- | --- |
| `current_ownerships` | Nonterminal runs with a live reconciliation lease. |
| `expired_ownerships` | Nonterminal runs whose persisted lease can be recovered. |
| `transfer_count` | Ownership changes between different boot identities. Same-boot lease renewal or reclaim is not a transfer. |
| `max_lag_seconds` | Greatest SQL-derived time since a nonterminal run was last reconciled or first acquired. Terminal history is excluded. |
| `observed_at` | Database server time used for this summary. |

The cluster dashboard renders this as one small workflow-progression status chip in the existing coordinator header.
An expired ownership or growing lag is an operator signal to inspect node readiness and reconciliation errors; it is not evidence that a duplicate transition occurred.

## Operator runbooks

Use these runbooks for planned changes and HA incidents.
The shared SQL database is the durable authority; Redis heartbeat and Pub/Sub state are coordination and live-update signals.
Do not infer that a task stopped merely because a Semaphore node or runner heartbeat disappeared.

Before every procedure:

1. Confirm that at least one other node is Ready in `/cluster` and through its direct `/api/ready` endpoint.
2. Record the target node's stable node ID and current boot ID.
3. Check that `coordinator.sql_authoritative` is `true`, no workflow ownership is expired, and no task recovery is quarantined without an assigned operator.
4. Keep the load balancer health check on `/api/ready`; `/api/ping` is liveness only and remains successful during a database outage.
5. Stop the procedure if the surviving capacity cannot serve authenticated reads and one reversible write through the load balancer.

### Scale out a node

1. Deploy the same edition, cluster protocol, database schema, required capabilities, and shared configuration as the Ready nodes.
2. Assign a unique `ha.node_id`; never reuse the boot ID because Semaphore creates it for each process lifetime.
3. Start the node outside the load-balancer pool.
4. Wait for its direct `/api/ready` response to return HTTP `200` with `ready: true` and `accepting_coordinated_work: true`.
5. Confirm in `/cluster` that the new boot ID is Ready and compatibility is not Incompatible.
6. Add the node to the load balancer and verify authenticated reads, a reversible write, and live task updates through the shared address.

If readiness reports an edition, protocol, schema, or capability mismatch, keep the node out of traffic and deploy a compatible build.
If only Redis is degraded, follow the degraded Redis runbook before adding coordinated-work capacity.

### Drain a node

1. Resolve the target boot ID from `/cluster`; the drain transition addresses a process lifetime, not only the stable node ID.
2. Send `POST /api/cluster/nodes/{boot_id}/draining` with `{"draining": true}` as an administrator.
3. Wait for the target's direct `/api/ready` endpoint to return HTTP `503`.
4. Confirm that schedule claims, task ownership, workflow ownership, and workflow-trigger scheduling have stopped accepting new work and released their existing leases.
5. Remove the node from load-balancer traffic, then stop or replace it.

If any drain participant fails, Semaphore resumes already-drained participants and does not persist a partially drained Ready state.
Investigate the failing subsystem and repeat the drain instead of stopping an un-drained process for planned maintenance.

### Perform a rolling upgrade

Application version and build metadata may differ during one rolling replacement only when the edition and HA protocol are identical, the database schema is identical, and every required capability remains present.
Any edition, protocol, schema, or required-capability mismatch fails readiness and is not a supported rolling skew.

1. Back up the shared database and verify the restore procedure before an upgrade that includes migrations.
2. Verify the candidate against the HA resilience release report for the exact core revision.
3. Drain one node and wait for HTTP `503` readiness as described above.
4. Replace only that node, retaining its unique stable node ID and shared configuration.
5. Wait for a new boot ID to become Ready, then return the node to the load balancer.
6. Verify that the previous boot ID remains in cluster history, API probes have no failures, and accepted writes are present.
7. Repeat one node at a time; never advance while a replacement is Incompatible, Stale, Draining, or has degraded SQL readiness.

Abort the rollout and restore the previous application build if a replacement cannot join without changing the shared schema again.
Do not roll the database backward while a newer node can still write to it.

### Operate with degraded Redis

Expected symptoms are `degraded_live_events`, `accepting_coordinated_work: false`, delayed WebSocket updates, and SQL-backed API traffic that remains Ready.

1. Confirm directly on each node that `/api/ready` still returns HTTP `200`, `ready: true`, and `accepting_coordinated_work: false`.
2. Verify an authenticated SQL-backed read through the load balancer.
3. Pause planned drains, scale changes, scheduled coordination, and workflow-trigger changes until Redis recovers.
4. Restore Redis connectivity without clearing the shared SQL database.
5. Wait for every node to report `accepting_coordinated_work: true` and for live-event health to recover.
6. Refresh the cluster, task, and workflow views and confirm that their SQL-backed state converges without duplicate work.

If SQL-backed reads also fail, treat the incident as a database or broader network outage rather than Redis degradation.

### Recover a failed or partitioned node

1. Remove the failed node from the load balancer and prevent a partitioned process from reaching shared state until its ownership is understood.
2. Confirm that a surviving node remains Ready and that expired task or workflow leases move to a higher fencing token before recovery writes occur.
3. Inspect task recovery and workflow reconciliation diagnostics for the previous boot owner.
4. Restart the process only with its existing stable node ID and shared configuration, or replace it with a compatible build.
5. Wait for the new boot ID to become Ready before returning it to traffic.
6. Verify schedule occurrence, task, workflow-node, approval-decision, and audit cardinality after convergence.

A stale process cannot write through an older fence after another node takes ownership.
Do not bypass that rejection or manually lower a fencing token.

### Resolve ambiguous execution

Ambiguous execution means that ownership moved but complete runner evidence cannot prove whether the exact remote execution is still active or absent.

1. Keep the task quarantined and nonterminal; do not create a replacement execution.
2. In Task Details, compare the current and previous boot owner, task-control fence, runner assignment generation, observation time, and recovery reason.
3. Restore the original runner connection when possible and wait for a complete snapshot observed strictly after ownership transfer or assignment revocation.
4. Use **Retry safe recovery check** only after new evidence exists.
5. Accept the server-selected outcome: observe the same execution, persist its exact terminal result, requeue a proven not-started assignment, or keep the task quarantined.

Never mark an ambiguous task failed merely to unblock a queue and never start a replacement based only on a missing heartbeat.

### Verify the release evidence

The required `Enhanced HA resilience contract` CI job retains `dist/ha-resilience/report.json` for 14 days.
The report is valid only when `result` is `passed`, all seven named fault scenarios contain passing assertions, duplicate counts are zero, every accepted write is present, the rolling-replacement probe has zero failures, and the audit count is continuous.
The Clean-room Enhanced fixture implements the published repository contracts and does not depend on access to a separate Pro or Enterprise module.

<a id="load-balancer"></a>

## Load balancer

Place a load balancer in front of the Semaphore nodes to distribute traffic. The load balancer must support **WebSocket connections** for real-time UI updates.

<a id="nginx-example"></a>

### NGINX example

```nginx
upstream semaphore {
    server node1.example.com:3000 max_fails=3 fail_timeout=10s;
    server node2.example.com:3000 max_fails=3 fail_timeout=10s;
    server node3.example.com:3000 max_fails=3 fail_timeout=10s;
}

server {
    listen 443 ssl;
    server_name semaphore.example.com;

    ssl_certificate     /etc/ssl/certs/semaphore.crt;
    ssl_certificate_key /etc/ssl/private/semaphore.key;

    location / {
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        proxy_pass http://semaphore;

        proxy_connect_timeout 3s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;

        proxy_next_upstream error timeout invalid_header http_500 http_502 http_503 http_504;
        proxy_next_upstream_tries 3;
    }

    location /api/ws {

        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_pass http://semaphore;

        proxy_connect_timeout 3s;
        proxy_send_timeout 1h;
        proxy_read_timeout 1h;

        proxy_next_upstream error timeout http_502 http_503 http_504;
        proxy_next_upstream_tries 3;
    }
}
```

See [Reverse Proxy](Reverse-Proxy-Nginx) for more NGINX configuration details.

<a id="how-job-execution-works"></a>

## How job execution works

1. **Accept the request.** Any authorized node can validate a task start and persist task metadata in SQL.
2. **Reserve work.** A node uses its runtime queue and the SQL assignment predicates to select a runner and reserve capacity. Scheduled starts additionally use the unique SQL occurrence contract.
3. **Establish ownership.** Remote assignments carry an assignment generation and a renewable, fenced SQL task-control lease.
4. **Execute and report.** The runner performs the task and reports progress for that exact assignment. SQL remains authoritative for accepted status changes and history.
5. **Publish live updates.** Redis Pub/Sub forwards bounded updates across WebSocket nodes. Clients recover durable state through API refresh when an update is lost.
6. **Recover safely.** A surviving node can take an expired ownership lease, then checks fresh runner evidence. It does not start a duplicate merely because the former owner disappeared.

<a id="scaling-with-runners"></a>

## Scaling with runners

HA also enables horizontal scaling of task execution. Instead of running jobs only on the Semaphore nodes themselves, execution can be delegated to multiple [runners](Runners). This allows you to:

* Distribute workload across your infrastructure.
* Scale automation capacity independently from the web/API layer.
* Isolate execution environments to limit blast radius.
* Run tasks across many nodes in parallel.

See [Runners](Runners) for setup instructions.

<a id="benefits"></a>

## Benefits

* **Improved reliability** — If one instance fails, others continue serving traffic and executing jobs.
* **Zero-downtime maintenance** — Nodes can be updated or restarted individually without stopping the system.
* **Horizontal scalability** — Add Semaphore nodes behind the load balancer to increase capacity.
* **No primary node dependency** — All nodes are equal, removing complex failover mechanisms.
* **Consistent cluster state** — Shared database and Redis coordination keep all instances synchronized.

<a id="faq"></a>

## FAQ

<a id="what-is-active-active-high-availability"></a>

### What is active-active high availability?

Active-active HA means multiple application instances run simultaneously, and all of them serve requests. There is no primary node — any instance can handle traffic and execute jobs.

<a id="why-does-semaphore-use-redis-in-ha-mode"></a>

### Why does Semaphore use Redis in HA mode?

Redis provides membership heartbeats and cross-node live notifications. Durable schedule/task/workflow coordination uses SQL identities, uniqueness constraints and fenced leases; runtime task queues are process-local.

<a id="what-database-should-i-use-for-ha-deployments"></a>

### What database should I use for HA deployments?

Semaphore supports PostgreSQL and MySQL as the shared database. SQLite is not a supported shared HA database, and BoltDB is no longer supported by this product.

<a id="what-happens-if-one-semaphore-node-fails"></a>

### What happens if one Semaphore node fails?

The load balancer routes traffic to surviving Ready nodes. Remote jobs can continue on their original runner while SQL ownership transfers. A takeover requires fresh execution evidence; ambiguous work stays quarantined. Local subprocesses are not migrated between servers.

<a id="can-i-scale-horizontally"></a>

### Can I scale horizontally?

Yes. You can add Semaphore nodes behind the load balancer to increase web/API capacity, and add [runners](Runners) to increase task execution capacity.
