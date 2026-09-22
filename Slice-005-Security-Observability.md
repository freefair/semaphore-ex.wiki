<a id="slice-005--enhanced-features-inherit-security-and-observability-guards"></a>

> **Engineering record:** This page preserves the scope and acceptance criteria of an implementation slice. Use [Product capabilities](Product-Capabilities) and the linked current guides for supported behavior and setup.

A denied enhanced action produces a redacted audit event and measurable result without leaking secrets through logs, metrics, traces, or errors.

| Field | Value |
|---|---|
| Selection | F06 |
| Depends on | 003–004 |
| Primary paths | `api/helpers/event_log.go`, `db/Event.go`, logging middleware, metrics |
| Out of scope | SIEM delivery and tamper-evident audit chains |

## Implementation

- [x] Define the authorization test matrix for anonymous, user, project role, and administrator callers.
- [x] Define redaction allowlists for logs, errors, metrics labels, traces, and audit payloads.
- [x] Standardize correlation, actor, action, target, outcome, and source context.
- [x] Add dependency health, failure, latency, queue-depth, and dropped-record metrics.
- [x] Provide secret tripwire fixtures reused by every later slice.

## Tests and Acceptance

| Layer | Required evidence |
|---|---|
| Unit | Required: permission and redaction matrices, including failure paths |
| Integration | Required: tripwire secrets remain absent from persisted logs and metrics |
| API | Required: allow/deny outcomes and correlation IDs for one representative route |
| UI | N/A: operator dashboards are delivered by later feature slices |

- [x] Every enhanced slice can reuse the same auth, audit, and redaction harness.
- [x] Denials are actionable without revealing protected values.
- [x] Optional dependency failure does not report the entire service unhealthy.
