<a id="api-endpoint-reference"></a>

See [API authentication and examples](API-Guide) and [all data models](API-Data-Models).
The YAML blocks preserve the complete authored operation contract, including nested request schemas, defaults, enums and response codes.
References beginning with `#/definitions/` name entries in the data-model reference.
References beginning with `#/parameters/` or `#/responses/` name reusable entries in the shared contract below.
These schemas document the checked-in API contract; consult feature guides for lifecycle and authorization requirements.
The authored specification does not include every registered route. See [additional feature routes](API-Feature-Routes) for implemented API groups outside this schema inventory.
For API tokens, the implementation additionally accepts `expires_at` on creation; see [API token usage](API-Guide).

## Shared contract

```yaml
basePath: /api
consumes:
    - application/json
parameters:
    alias_id:
        description: Integration Alias ID
        in: path
        name: alias_id
        required: true
        type: integer
        x-example: 15
    artifact_id:
        description: Workflow file artifact ID
        in: path
        minimum: 1
        name: artifact_id
        required: true
        type: integer
        x-example: 21
    credential_id:
        description: Global credential ID
        in: path
        name: credential_id
        required: true
        type: integer
        x-example: 21
    delivery_id:
        description: Audit webhook delivery ID
        in: path
        name: delivery_id
        required: true
        type: integer
        x-example: 24
    environment_id:
        description: environment ID
        in: path
        name: environment_id
        required: true
        type: integer
        x-example: 6
    extractvalue_id:
        description: extractValue ID
        in: path
        name: extractvalue_id
        required: true
        type: integer
        x-example: 12
    global_runner_id:
        description: Global runner ID
        in: path
        name: runner_id
        required: true
        type: integer
        x-example: 17
    grant_id:
        description: Global credential grant ID
        in: path
        name: grant_id
        required: true
        type: integer
        x-example: 22
    history_before:
        description: Return history records with an ID lower than this cursor
        in: query
        minimum: 1
        name: before
        required: false
        type: integer
    history_count:
        default: 25
        description: Maximum number of newest history records to return
        in: query
        maximum: 100
        minimum: 1
        name: count
        required: false
        type: integer
    integration_id:
        description: integration ID
        in: path
        name: integration_id
        required: true
        type: integer
        x-example: 11
    inventory_id:
        description: inventory ID
        in: path
        name: inventory_id
        required: true
        type: integer
        x-example: 5
    invite_id:
        description: Invite ID
        in: path
        name: invite_id
        required: true
        type: integer
        x-example: 14
    key_id:
        description: key ID
        in: path
        name: key_id
        required: true
        type: integer
        x-example: 3
    matcher_id:
        description: matcher ID
        in: path
        name: matcher_id
        required: true
        type: integer
        x-example: 13
    node_id:
        description: workflow node ID
        in: path
        name: node_id
        required: true
        type: integer
        x-example: 20
    project_id:
        description: Project ID
        in: path
        name: project_id
        required: true
        type: integer
        x-example: 1
    repository_id:
        description: repository ID
        in: path
        name: repository_id
        required: true
        type: integer
        x-example: 4
    run_id:
        description: workflow run ID
        in: path
        name: run_id
        required: true
        type: integer
        x-example: 19
    runner_id:
        description: Project runner ID
        in: path
        name: runner_id
        required: true
        type: integer
        x-example: 16
    schedule_id:
        description: schedule ID
        in: path
        name: schedule_id
        required: true
        type: integer
        x-example: 9
    task_id:
        description: task ID
        in: path
        name: task_id
        required: true
        type: integer
        x-example: 8
    template_id:
        description: template ID
        in: path
        name: template_id
        required: true
        type: integer
        x-example: 7
    trigger_id:
        description: Workflow trigger ID
        in: path
        name: trigger_id
        required: true
        type: integer
        x-example: 23
    user_id:
        description: User ID
        in: path
        name: user_id
        required: true
        type: integer
        x-example: 2
    view_id:
        description: view ID
        in: path
        name: view_id
        required: true
        type: integer
        x-example: 10
    workflow_id:
        description: workflow template ID
        in: path
        name: workflow_id
        required: true
        type: integer
        x-example: 18
produces:
    - application/json
    - text/plain; charset=utf-8
security:
    - bearer: []
    - cookie: []
securityDefinitions:
    bearer:
        in: header
        name: Authorization
        type: apiKey
    cookie:
        in: header
        name: Cookie
        type: apiKey
```

## Endpoints

- [`/api/capabilities/runtime-secrets`](#endpoint-runtime-secrets)
- [`/api/apps`](#endpoint-1)
- [`/api/audit-webhook`](#endpoint-2)
- [`/api/audit-webhook/deliveries`](#endpoint-3)
- [`/api/audit-webhook/deliveries/{delivery_id}/attempts`](#endpoint-4)
- [`/api/audit-webhook/pause`](#endpoint-5)
- [`/api/audit-webhook/resume`](#endpoint-6)
- [`/api/audit-webhook/signing-secret`](#endpoint-7)
- [`/api/audit-webhook/signing-secret/next`](#endpoint-8)
- [`/api/audit-webhook/signing-secret/promote`](#endpoint-9)
- [`/api/audit-webhook/signing-secret/stage`](#endpoint-10)
- [`/api/audit-webhook/test`](#endpoint-11)
- [`/api/auth/login`](#endpoint-12)
- [`/api/auth/logout`](#endpoint-13)
- [`/api/auth/oidc/{provider_id}/login`](#endpoint-14)
- [`/api/auth/oidc/{provider_id}/redirect`](#endpoint-15)
- [`/api/events`](#endpoint-16)
- [`/api/events/last`](#endpoint-17)
- [`/api/global-credentials`](#endpoint-18)
- [`/api/global-credentials/grant-projects`](#endpoint-19)
- [`/api/global-credentials/{credential_id}`](#endpoint-20)
- [`/api/global-credentials/{credential_id}/enabled`](#endpoint-21)
- [`/api/global-credentials/{credential_id}/grants`](#endpoint-22)
- [`/api/global-credentials/{credential_id}/grants/{grant_id}`](#endpoint-23)
- [`/api/global-credentials/{credential_id}/grants/{grant_id}/restore`](#endpoint-24)
- [`/api/global-credentials/{credential_id}/grants/{grant_id}/revoke`](#endpoint-25)
- [`/api/global-credentials/{credential_id}/impact`](#endpoint-26)
- [`/api/global-credentials/{credential_id}/rotate`](#endpoint-27)
- [`/api/global-credentials/{credential_id}/usage`](#endpoint-28)
- [`/api/info`](#endpoint-29)
- [`/api/ping`](#endpoint-30)
- [`/api/policy-guardrails`](#endpoint-31)
- [`/api/policy-guardrails/diff`](#endpoint-32)
- [`/api/policy-guardrails/draft`](#endpoint-33)
- [`/api/policy-guardrails/evaluations`](#endpoint-34)
- [`/api/policy-guardrails/impact`](#endpoint-35)
- [`/api/policy-guardrails/publish`](#endpoint-36)
- [`/api/policy-guardrails/revisions`](#endpoint-37)
- [`/api/policy-guardrails/rollback`](#endpoint-38)
- [`/api/policy-guardrails/test`](#endpoint-39)
- [`/api/policy-guardrails/validate`](#endpoint-40)
- [`/api/project/{project_id}/`](#endpoint-41)
- [`/api/project/{project_id}/backup`](#endpoint-42)
- [`/api/project/{project_id}/environment`](#endpoint-43)
- [`/api/project/{project_id}/environment/{environment_id}`](#endpoint-44)
- [`/api/project/{project_id}/events`](#endpoint-45)
- [`/api/project/{project_id}/granted-credentials`](#endpoint-46)
- [`/api/project/{project_id}/integrations`](#endpoint-47)
- [`/api/project/{project_id}/integrations/aliases`](#endpoint-48)
- [`/api/project/{project_id}/integrations/aliases/{alias_id}`](#endpoint-49)
- [`/api/project/{project_id}/integrations/{integration_id}`](#endpoint-50)
- [`/api/project/{project_id}/integrations/{integration_id}/aliases`](#endpoint-51)
- [`/api/project/{project_id}/integrations/{integration_id}/aliases/{alias_id}`](#endpoint-52)
- [`/api/project/{project_id}/integrations/{integration_id}/matchers`](#endpoint-53)
- [`/api/project/{project_id}/integrations/{integration_id}/matchers/{matcher_id}`](#endpoint-54)
- [`/api/project/{project_id}/integrations/{integration_id}/values`](#endpoint-55)
- [`/api/project/{project_id}/integrations/{integration_id}/values/{extractvalue_id}`](#endpoint-56)
- [`/api/project/{project_id}/inventory`](#endpoint-57)
- [`/api/project/{project_id}/inventory/{inventory_id}`](#endpoint-58)
- [`/api/project/{project_id}/inventory/{inventory_id}/terraform/aliases`](#endpoint-59)
- [`/api/project/{project_id}/inventory/{inventory_id}/terraform/aliases/{alias_id}`](#endpoint-60)
- [`/api/project/{project_id}/keys`](#endpoint-61)
- [`/api/project/{project_id}/keys/generate`](#endpoint-62)
- [`/api/project/{project_id}/keys/{key_id}`](#endpoint-63)
- [`/api/project/{project_id}/keys/{key_id}/rotate`](#endpoint-64)
- [`/api/project/{project_id}/notifications/test`](#endpoint-65)
- [`/api/project/{project_id}/policy-guardrails`](#endpoint-66)
- [`/api/project/{project_id}/policy-guardrails/diff`](#endpoint-67)
- [`/api/project/{project_id}/policy-guardrails/draft`](#endpoint-68)
- [`/api/project/{project_id}/policy-guardrails/evaluations`](#endpoint-69)
- [`/api/project/{project_id}/policy-guardrails/impact`](#endpoint-70)
- [`/api/project/{project_id}/policy-guardrails/publish`](#endpoint-71)
- [`/api/project/{project_id}/policy-guardrails/revisions`](#endpoint-72)
- [`/api/project/{project_id}/policy-guardrails/rollback`](#endpoint-73)
- [`/api/project/{project_id}/policy-guardrails/test`](#endpoint-74)
- [`/api/project/{project_id}/policy-guardrails/validate`](#endpoint-75)
- [`/api/project/{project_id}/repositories`](#endpoint-76)
- [`/api/project/{project_id}/repositories/{repository_id}`](#endpoint-77)
- [`/api/project/{project_id}/role`](#endpoint-78)
- [`/api/project/{project_id}/runner_tags`](#endpoint-79)
- [`/api/project/{project_id}/runners`](#endpoint-80)
- [`/api/project/{project_id}/runners/{runner_id}`](#endpoint-81)
- [`/api/project/{project_id}/runners/{runner_id}/active`](#endpoint-82)
- [`/api/project/{project_id}/runners/{runner_id}/cache`](#endpoint-83)
- [`/api/project/{project_id}/runners/{runner_id}/registration-token`](#endpoint-84)
- [`/api/project/{project_id}/schedules`](#endpoint-85)
- [`/api/project/{project_id}/schedules/validate`](#endpoint-86)
- [`/api/project/{project_id}/schedules/{schedule_id}`](#endpoint-87)
- [`/api/project/{project_id}/tasks`](#endpoint-88)
- [`/api/project/{project_id}/tasks/last`](#endpoint-89)
- [`/api/project/{project_id}/tasks/preflight`](#endpoint-90)
- [`/api/project/{project_id}/tasks/{task_id}`](#endpoint-91)
- [`/api/project/{project_id}/tasks/{task_id}/ansible/summary`](#endpoint-92)
- [`/api/project/{project_id}/tasks/{task_id}/ansible/summary/errors`](#endpoint-93)
- [`/api/project/{project_id}/tasks/{task_id}/ansible/summary/hosts`](#endpoint-94)
- [`/api/project/{project_id}/tasks/{task_id}/ansible/summary/stages`](#endpoint-95)
- [`/api/project/{project_id}/tasks/{task_id}/credential-usage`](#endpoint-96)
- [`/api/project/{project_id}/tasks/{task_id}/output`](#endpoint-97)
- [`/api/project/{project_id}/tasks/{task_id}/raw_output`](#endpoint-98)
- [`/api/project/{project_id}/tasks/{task_id}/runner-attempts`](#endpoint-99)
- [`/api/project/{project_id}/tasks/{task_id}/stop`](#endpoint-100)
- [`/api/project/{project_id}/templates`](#endpoint-101)
- [`/api/project/{project_id}/templates/{template_id}`](#endpoint-102)
- [`/api/project/{project_id}/templates/{template_id}/perms/catalog`](#endpoint-103)
- [`/api/project/{project_id}/templates/{template_id}/stop_all_tasks`](#endpoint-104)
- [`/api/project/{project_id}/users`](#endpoint-105)
- [`/api/project/{project_id}/users/{user_id}`](#endpoint-106)
- [`/api/project/{project_id}/views`](#endpoint-107)
- [`/api/project/{project_id}/views/{view_id}`](#endpoint-108)
- [`/api/project/{project_id}/views/{view_id}/templates`](#endpoint-109)
- [`/api/project/{project_id}/workflow-artifact-retention`](#endpoint-110)
- [`/api/project/{project_id}/workflows`](#endpoint-111)
- [`/api/project/{project_id}/workflows/{workflow_id}`](#endpoint-112)
- [`/api/project/{project_id}/workflows/{workflow_id}/preflight`](#endpoint-113)
- [`/api/project/{project_id}/workflows/{workflow_id}/run`](#endpoint-114)
- [`/api/project/{project_id}/workflows/{workflow_id}/runs`](#endpoint-115)
- [`/api/project/{project_id}/workflows/{workflow_id}/runs/{run_id}`](#endpoint-116)
- [`/api/project/{project_id}/workflows/{workflow_id}/runs/{run_id}/approvals`](#endpoint-117)
- [`/api/project/{project_id}/workflows/{workflow_id}/runs/{run_id}/approvals/{node_id}`](#endpoint-118)
- [`/api/project/{project_id}/workflows/{workflow_id}/runs/{run_id}/artifacts`](#endpoint-119)
- [`/api/project/{project_id}/workflows/{workflow_id}/runs/{run_id}/file-artifacts`](#endpoint-120)
- [`/api/project/{project_id}/workflows/{workflow_id}/runs/{run_id}/file-artifacts/{artifact_id}`](#endpoint-121)
- [`/api/project/{project_id}/workflows/{workflow_id}/runs/{run_id}/file-artifacts/{artifact_id}/content`](#endpoint-122)
- [`/api/project/{project_id}/workflows/{workflow_id}/runs/{run_id}/file-artifacts/{artifact_id}/finalize`](#endpoint-123)
- [`/api/project/{project_id}/workflows/{workflow_id}/runs/{run_id}/stop`](#endpoint-124)
- [`/api/project/{project_id}/workflows/{workflow_id}/triggers`](#endpoint-125)
- [`/api/project/{project_id}/workflows/{workflow_id}/triggers/{trigger_id}/history`](#endpoint-126)
- [`/api/project/{project_id}/workflows/{workflow_id}/triggers/{trigger_id}/webhook-signing/bootstrap`](#endpoint-127)
- [`/api/project/{project_id}/workflows/{workflow_id}/triggers/{trigger_id}/webhook-signing/promote`](#endpoint-128)
- [`/api/project/{project_id}/workflows/{workflow_id}/triggers/{trigger_id}/webhook-signing/revoke`](#endpoint-129)
- [`/api/project/{project_id}/workflows/{workflow_id}/triggers/{trigger_id}/webhook-signing/stage`](#endpoint-130)
- [`/api/projects`](#endpoint-131)
- [`/api/projects/restore`](#endpoint-132)
- [`/api/roles/project-permissions`](#endpoint-133)
- [`/api/runner_tags`](#endpoint-134)
- [`/api/runners`](#endpoint-135)
- [`/api/runners/{runner_id}`](#endpoint-136)
- [`/api/runners/{runner_id}/active`](#endpoint-137)
- [`/api/runners/{runner_id}/cache`](#endpoint-138)
- [`/api/runners/{runner_id}/registration-token`](#endpoint-139)
- [`/api/terraform/{alias}`](#endpoint-140)
- [`/api/user/`](#endpoint-141)
- [`/api/user/options`](#endpoint-142)
- [`/api/user/tokens`](#endpoint-143)
- [`/api/user/tokens/{api_token_id}`](#endpoint-144)
- [`/api/users`](#endpoint-145)
- [`/api/users/{user_id}/`](#endpoint-146)
- [`/api/users/{user_id}/password`](#endpoint-147)
- [`/api/workflow-artifact-retention`](#endpoint-148)
- [`/api/workflow-triggers/{project_id}/{workflow_id}/{trigger_id}/webhook`](#endpoint-149)
- [`/api/ws`](#endpoint-150)

<a id="endpoint-1"></a>

## `/api/apps`

### GET

```yaml
responses:
    "200":
        description: Apps
        schema:
            items:
                $ref: '#/definitions/App'
            type: array
summary: Get apps
```

<a id="endpoint-2"></a>

## `/api/audit-webhook`

### GET

```yaml
responses:
    "200":
        description: Safe configuration and current/next signing metadata
        schema:
            $ref: '#/definitions/AuditWebhookConfiguration'
    "403":
        description: Administrator permission required
    "404":
        description: Audit webhook export is unavailable in this edition
summary: Read the non-secret audit webhook configuration and signing status
tags:
    - signed-webhook
```

### PUT

```yaml
parameters:
    - in: body
      name: configuration
      required: true
      schema:
        $ref: '#/definitions/AuditWebhookConfigurationInput'
responses:
    "200":
        description: Updated non-secret configuration
        schema:
            $ref: '#/definitions/AuditWebhookConfiguration'
    "400":
        description: Invalid endpoint, credential, unknown field, or body
    "403":
        description: Administrator permission required
    "404":
        description: Audit webhook export is unavailable in this edition
summary: Configure the HTTPS audit receiver and optional legacy Bearer credential
tags:
    - signed-webhook
```

<a id="endpoint-3"></a>

## `/api/audit-webhook/deliveries`

### GET

```yaml
parameters:
    - default: 25
      in: query
      maximum: 100
      minimum: 1
      name: count
      required: false
      type: integer
    - default: 0
      in: query
      minimum: 0
      name: offset
      required: false
      type: integer
responses:
    "200":
        description: Bounded delivery history
        schema:
            items:
                $ref: '#/definitions/AuditWebhookDelivery'
            maxItems: 100
            type: array
    "400":
        description: Invalid pagination
    "403":
        description: Administrator permission required
summary: List newest audit webhook deliveries without payloads or signing material
tags:
    - signed-webhook
```

<a id="endpoint-4"></a>

## `/api/audit-webhook/deliveries/{delivery_id}/attempts`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/delivery_id'
```

### GET

```yaml
parameters:
    - default: 25
      in: query
      maximum: 100
      minimum: 1
      name: count
      required: false
      type: integer
    - default: 0
      in: query
      minimum: 0
      name: offset
      required: false
      type: integer
responses:
    "200":
        description: Attempt metadata without payloads, secrets, signatures, headers, bodies, or raw errors
        schema:
            items:
                $ref: '#/definitions/AuditWebhookDeliveryAttempt'
            maxItems: 100
            type: array
    "400":
        description: Invalid delivery ID or pagination
    "403":
        description: Administrator permission required
    "404":
        description: Delivery does not exist
summary: List redacted signed attempts for one audit delivery
tags:
    - signed-webhook
```

<a id="endpoint-5"></a>

## `/api/audit-webhook/pause`

### POST

```yaml
responses:
    "200":
        description: Updated non-secret configuration
        schema:
            $ref: '#/definitions/AuditWebhookConfiguration'
    "403":
        description: Administrator permission required
    "409":
        description: Audit webhook is not configured
summary: Pause background audit delivery claims
tags:
    - signed-webhook
```

<a id="endpoint-6"></a>

## `/api/audit-webhook/resume`

### POST

```yaml
responses:
    "200":
        description: Updated non-secret configuration
        schema:
            $ref: '#/definitions/AuditWebhookConfiguration'
    "403":
        description: Administrator permission required
    "409":
        description: Audit webhook is not configured
summary: Resume background audit delivery claims
tags:
    - signed-webhook
```

<a id="endpoint-7"></a>

## `/api/audit-webhook/signing-secret`

### POST

```yaml
parameters:
    - in: query
      minimum: 0
      name: revision
      required: true
      type: integer
      x-example: 0
responses:
    "201":
        description: One-time secret and safe signing status
        schema:
            $ref: '#/definitions/AuditWebhookSigningSecret'
    "400":
        description: Invalid revision or signing operation
    "403":
        description: Administrator permission required
    "409":
        description: Signing state changed or already has a current key
summary: Create and reveal the initial audit signing secret once
tags:
    - signed-webhook
```

<a id="endpoint-8"></a>

## `/api/audit-webhook/signing-secret/next`

### DELETE

```yaml
parameters:
    - in: query
      minimum: 0
      name: revision
      required: true
      type: integer
      x-example: 0
responses:
    "200":
        description: Safe signing status after revocation
        schema:
            $ref: '#/definitions/WebhookSigningStatus'
    "400":
        description: Invalid revision or signing operation
    "403":
        description: Administrator permission required
    "409":
        description: Signing state changed
summary: Revoke the staged or retired audit next key
tags:
    - signed-webhook
```

<a id="endpoint-9"></a>

## `/api/audit-webhook/signing-secret/promote`

### POST

```yaml
parameters:
    - in: query
      minimum: 0
      name: revision
      required: true
      type: integer
      x-example: 0
responses:
    "200":
        description: Safe signing status after promotion
        schema:
            $ref: '#/definitions/WebhookSigningStatus'
    "400":
        description: Invalid revision or signing operation
    "403":
        description: Administrator permission required
    "409":
        description: Signing state changed or next key is not staged
summary: Promote a staged audit key and retain the old current key for overlap
tags:
    - signed-webhook
```

<a id="endpoint-10"></a>

## `/api/audit-webhook/signing-secret/stage`

### POST

```yaml
parameters:
    - in: query
      minimum: 0
      name: revision
      required: true
      type: integer
      x-example: 0
responses:
    "201":
        description: One-time next secret and safe signing status
        schema:
            $ref: '#/definitions/AuditWebhookSigningSecret'
    "400":
        description: Invalid revision or signing operation
    "403":
        description: Administrator permission required
    "409":
        description: Signing state changed or next-key slot is occupied
summary: Stage and reveal the next audit signing secret once
tags:
    - signed-webhook
```

<a id="endpoint-11"></a>

## `/api/audit-webhook/test`

### POST

```yaml
parameters:
    - default: current
      enum:
        - current
        - next
      in: query
      name: key
      required: false
      type: string
responses:
    "201":
        description: Persisted delivery; inspect its status and attempt history
        schema:
            $ref: '#/definitions/AuditWebhookDelivery'
    "400":
        description: Invalid key selection
    "403":
        description: Administrator permission required
    "409":
        description: Endpoint or selected signing key is not configured
summary: Persist and send one controlled signed audit delivery
tags:
    - signed-webhook
```

<a id="endpoint-12"></a>

## `/api/auth/login`

### GET

```yaml
description: Fetches metadata for login, such as available OIDC providers
responses:
    "200":
        description: Login metadata
        schema:
            $ref: '#/definitions/LoginMetadata'
security: []
summary: Fetches login metadata
tags:
    - authentication
```

### POST

```yaml
description: Upon success you will be logged in
parameters:
    - in: body
      name: Login Body
      required: true
      schema:
        $ref: '#/definitions/Login'
responses:
    "204":
        description: You are logged in
    "400":
        description: something in body is missing / is invalid
security: []
summary: Performs Login
tags:
    - authentication
```

<a id="endpoint-13"></a>

## `/api/auth/logout`

### POST

```yaml
responses:
    "204":
        description: Your session was successfully nuked
summary: Destroys current session
tags:
    - authentication
```

<a id="endpoint-14"></a>

## `/api/auth/oidc/{provider_id}/login`

Parameters shared by all methods at this path:

```yaml
- in: path
  name: provider_id
  required: true
  type: string
  x-example: mysso
```

### GET

```yaml
description: The user agent is redirected to this endpoint when chosing to sign in via OIDC
responses:
    "302":
        description: Redirection to the OIDC provider on success, or to the login page on error
summary: Begin OIDC authentication flow and redirect to OIDC provider
tags:
    - authentication
```

<a id="endpoint-15"></a>

## `/api/auth/oidc/{provider_id}/redirect`

Parameters shared by all methods at this path:

```yaml
- in: path
  name: provider_id
  required: true
  type: string
  x-example: mysso
```

### GET

```yaml
description: The user agent is redirected here by the OIDC provider to complete authentication
responses:
    "302":
        description: Redirection to the Semaphore root URL on success, or to the login page on error
summary: Finish OIDC authentication flow, upon succes you will be logged in
tags:
    - authentication
```

<a id="endpoint-16"></a>

## `/api/events`

### GET

```yaml
responses:
    "200":
        description: Array of events in chronological order
        schema:
            items:
                $ref: '#/definitions/Event'
            type: array
summary: Get Events related to Semaphore and projects you are part of
```

<a id="endpoint-17"></a>

## `/api/events/last`

### GET

```yaml
responses:
    "200":
        description: Array of events in chronological order
        schema:
            items:
                $ref: '#/definitions/Event'
            type: array
summary: Get last 200 Events related to Semaphore and projects you are part of
```

<a id="endpoint-18"></a>

## `/api/global-credentials`

### GET

```yaml
description: Requires global audit or any global credential metadata, rotation, or grant permission. Values and external reference coordinates are never returned.
parameters:
    - default: 25
      in: query
      maximum: 100
      minimum: 1
      name: count
      type: integer
    - default: 0
      in: query
      minimum: 0
      name: offset
      type: integer
responses:
    "200":
        description: Bounded value-free summaries
        schema:
            items:
                $ref: '#/definitions/GlobalCredentialSummary'
            type: array
    "400":
        description: Invalid or ambiguous pagination
    "403":
        description: Missing global credential permission
summary: List global credential summaries
tags:
    - global-credential
```

### POST

```yaml
description: Requires both global.credentials.metadata.manage and global.credentials.rotate. Material is write-only.
parameters:
    - in: body
      name: Credential
      required: true
      schema:
        $ref: '#/definitions/GlobalCredentialCreateRequest'
responses:
    "201":
        description: Value-free credential summary
        schema:
            $ref: '#/definitions/GlobalCredentialSummary'
    "400":
        description: Invalid input
    "403":
        description: Either required permission is missing
    "503":
        description: Local material encryption is unavailable
summary: Create a global credential and its first immutable version
tags:
    - global-credential
```

<a id="endpoint-19"></a>

## `/api/global-credentials/grant-projects`

### GET

```yaml
description: Requires global.credentials.grant and returns at most 200 projects with only ID and name.
responses:
    "200":
        description: Ordered project selectors
        schema:
            items:
                $ref: '#/definitions/GlobalCredentialGrantProject'
            type: array
    "403":
        description: Missing global.credentials.grant
summary: List bounded project grant targets
tags:
    - global-credential
```

<a id="endpoint-20"></a>

## `/api/global-credentials/{credential_id}`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/credential_id'
```

### GET

```yaml
description: Requires global.credentials.metadata.manage. Local material and ciphertext are always omitted.
responses:
    "200":
        description: Detailed value-free metadata
        schema:
            $ref: '#/definitions/GlobalCredentialDetail'
    "403":
        description: Missing metadata-management permission
    "404":
        description: Credential not found
summary: Get detailed global credential metadata
tags:
    - global-credential
```

### PUT

```yaml
description: Requires global.credentials.metadata.manage. Material cannot be included.
parameters:
    - in: body
      name: Metadata
      required: true
      schema:
        $ref: '#/definitions/GlobalCredentialMetadataUpdateRequest'
responses:
    "200":
        description: Updated value-free summary
        schema:
            $ref: '#/definitions/GlobalCredentialSummary'
    "400":
        description: Invalid input
    "403":
        description: Missing metadata-management permission
    "404":
        description: Credential not found
    "409":
        description: Stale revision
summary: Update global credential display metadata
tags:
    - global-credential
```

### DELETE

```yaml
description: Requires global.credentials.metadata.manage. The credential must be disabled and have no grants.
parameters:
    - in: query
      minimum: 1
      name: expected_revision
      required: true
      type: integer
      x-example: 1
responses:
    "204":
        description: Credential deleted
    "400":
        description: Invalid or ambiguous revision
    "403":
        description: Missing metadata-management permission
    "404":
        description: Credential not found
    "409":
        description: Stale revision or dependency guard
summary: Delete a disabled, ungranted global credential
tags:
    - global-credential
```

<a id="endpoint-21"></a>

## `/api/global-credentials/{credential_id}/enabled`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/credential_id'
```

### POST

```yaml
description: Requires global.credentials.metadata.manage and records the explicit reversible transition.
parameters:
    - in: body
      name: State
      required: true
      schema:
        $ref: '#/definitions/GlobalCredentialEnabledRequest'
responses:
    "200":
        description: Updated value-free summary
        schema:
            $ref: '#/definitions/GlobalCredentialSummary'
    "400":
        description: Invalid input
    "403":
        description: Missing metadata-management permission
    "404":
        description: Credential not found
    "409":
        description: Stale revision
summary: Enable or disable a global credential
tags:
    - global-credential
```

<a id="endpoint-22"></a>

## `/api/global-credentials/{credential_id}/grants`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/credential_id'
```

### GET

```yaml
description: Requires global.credentials.grant.
parameters:
    - default: 25
      in: query
      maximum: 100
      minimum: 1
      name: count
      type: integer
    - default: 0
      in: query
      minimum: 0
      name: offset
      type: integer
responses:
    "200":
        description: Credential grants
        schema:
            items:
                $ref: '#/definitions/GlobalCredentialGrant'
            type: array
    "403":
        description: Missing grant permission
summary: List project grants for one credential
tags:
    - global-credential
```

### POST

```yaml
description: Requires global.credentials.grant. One grant per credential/project pair is allowed.
parameters:
    - in: body
      name: Grant
      required: true
      schema:
        $ref: '#/definitions/GlobalCredentialGrantInput'
responses:
    "201":
        description: Grant created
        schema:
            $ref: '#/definitions/GlobalCredentialGrant'
    "400":
        description: Invalid input
    "403":
        description: Missing grant permission
    "404":
        description: Credential not found
    "409":
        description: Grant already exists or a dependency changed
summary: Grant a project explicit operations on one credential
tags:
    - global-credential
```

<a id="endpoint-23"></a>

## `/api/global-credentials/{credential_id}/grants/{grant_id}`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/credential_id'
- $ref: '#/parameters/grant_id'
```

### PUT

```yaml
description: Requires global.credentials.grant and preserves the current grant status.
parameters:
    - in: body
      name: Grant
      required: true
      schema:
        $ref: '#/definitions/GlobalCredentialGrantUpdateRequest'
responses:
    "200":
        description: Grant updated
        schema:
            $ref: '#/definitions/GlobalCredentialGrant'
    "400":
        description: Invalid input
    "403":
        description: Missing grant permission
    "404":
        description: Grant not found for this credential
    "409":
        description: Stale grant revision
summary: Update allowed operations or expiry
tags:
    - global-credential
```

### DELETE

```yaml
description: Requires global.credentials.grant. Active grants must be revoked first.
parameters:
    - in: query
      minimum: 1
      name: expected_revision
      required: true
      type: integer
      x-example: 1
responses:
    "204":
        description: Grant deleted
    "400":
        description: Invalid input or active grant
    "403":
        description: Missing grant permission
    "404":
        description: Grant not found for this credential
    "409":
        description: Stale grant revision
summary: Delete a revoked grant
tags:
    - global-credential
```

<a id="endpoint-24"></a>

## `/api/global-credentials/{credential_id}/grants/{grant_id}/restore`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/credential_id'
- $ref: '#/parameters/grant_id'
```

### POST

```yaml
description: Requires global.credentials.grant.
parameters:
    - in: body
      name: Revision
      required: true
      schema:
        $ref: '#/definitions/GlobalCredentialRevisionRequest'
responses:
    "200":
        description: Restored grant
        schema:
            $ref: '#/definitions/GlobalCredentialGrant'
    "403":
        description: Missing grant permission
    "404":
        description: Grant not found for this credential
    "409":
        description: Stale grant revision
summary: Restore a revoked project grant
tags:
    - global-credential
```

<a id="endpoint-25"></a>

## `/api/global-credentials/{credential_id}/grants/{grant_id}/revoke`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/credential_id'
- $ref: '#/parameters/grant_id'
```

### POST

```yaml
description: Requires global.credentials.grant. Revocation is explicit and reversible.
parameters:
    - in: body
      name: Revision
      required: true
      schema:
        $ref: '#/definitions/GlobalCredentialRevisionRequest'
responses:
    "200":
        description: Revoked grant
        schema:
            $ref: '#/definitions/GlobalCredentialGrant'
    "403":
        description: Missing grant permission
    "404":
        description: Grant not found for this credential
    "409":
        description: Stale grant revision
summary: Revoke a project grant
tags:
    - global-credential
```

<a id="endpoint-26"></a>

## `/api/global-credentials/{credential_id}/impact`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/credential_id'
```

### GET

```yaml
description: Requires any global credential administration or audit permission.
responses:
    "200":
        description: Value-free usage and active-grant counts
        schema:
            $ref: '#/definitions/GlobalCredentialImpact'
    "403":
        description: Missing global credential permission
    "404":
        description: Credential not found
summary: Preview credential transition impact
tags:
    - global-credential
```

<a id="endpoint-27"></a>

## `/api/global-credentials/{credential_id}/rotate`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/credential_id'
```

### POST

```yaml
description: Requires global.credentials.rotate. New material is write-only and the response contains only a random opaque fingerprint.
parameters:
    - in: body
      name: Rotation
      required: true
      schema:
        $ref: '#/definitions/GlobalCredentialRotateRequest'
responses:
    "200":
        description: Rotated value-free summary
        schema:
            $ref: '#/definitions/GlobalCredentialSummary'
    "400":
        description: Invalid input
    "403":
        description: Missing rotation permission
    "404":
        description: Credential not found
    "409":
        description: Stale revision
    "503":
        description: Local material encryption is unavailable
summary: Append a new immutable credential version
tags:
    - global-credential
```

<a id="endpoint-28"></a>

## `/api/global-credentials/{credential_id}/usage`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/credential_id'
```

### GET

```yaml
description: Requires global.audit.read. Material and external provider coordinates are never returned.
parameters:
    - default: 25
      in: query
      maximum: 100
      minimum: 1
      name: count
      type: integer
    - in: query
      minimum: 1
      name: before_id
      type: integer
    - in: query
      minimum: 1
      name: project_id
      type: integer
    - in: query
      minimum: 1
      name: task_id
      type: integer
    - enum:
        - allowed
        - denied
        - failure
      in: query
      name: outcome
      type: string
responses:
    "200":
        description: Bounded newest-first usage history
        schema:
            items:
                $ref: '#/definitions/GlobalCredentialUsage'
            type: array
    "400":
        description: Invalid or ambiguous filters
    "403":
        description: Missing global.audit.read
    "404":
        description: Credential not found
summary: List value-free credential resolution history
tags:
    - global-credential
    - audit
```

<a id="endpoint-29"></a>

## `/api/info`

### GET

```yaml
description: you must be authenticated to use this
responses:
    "200":
        description: ok
        schema:
            $ref: '#/definitions/InfoType'
summary: Fetches information about semaphore
```

<a id="endpoint-30"></a>

## `/api/ping`

### GET

```yaml
produces:
    - text/plain
responses:
    "200":
        description: Successful "PONG" reply
        headers:
            content-type:
                type: string
                x-example: text/plain; charset=utf-8
        schema:
            $ref: '#/definitions/Pong'
security: []
summary: PING test
```

<a id="endpoint-31"></a>

## `/api/policy-guardrails`

### GET

```yaml
description: Requires the policy_guardrails read capability and global.policy_guardrails.manage.
responses:
    "200":
        description: Current global draft and optional active immutable revision
        schema:
            $ref: '#/definitions/PolicyGuardrailState'
    "403":
        description: Missing global policy-management permission
    "404":
        description: Capability unavailable
summary: Read the global policy draft and active revision
tags:
    - policy-guardrail
```

<a id="endpoint-32"></a>

## `/api/policy-guardrails/diff`

Parameters shared by all methods at this path:

```yaml
- in: query
  minimum: 1
  name: from_revision
  required: true
  type: integer
  x-example: 1
- in: query
  minimum: 1
  name: to_revision
  required: true
  type: integer
  x-example: 2
```

### GET

```yaml
responses:
    "200":
        description: Added, removed, and structurally changed rule IDs
        schema:
            $ref: '#/definitions/PolicyGuardrailDiff'
    "400":
        description: Invalid, equal, duplicated, or unexpected query values
    "403":
        description: Missing global policy-management permission
    "404":
        description: A global revision does not exist
summary: Compare two immutable global policy revisions
tags:
    - policy-guardrail
```

<a id="endpoint-33"></a>

## `/api/policy-guardrails/draft`

### PUT

```yaml
parameters:
    - in: body
      name: draft
      required: true
      schema:
        $ref: '#/definitions/PolicyGuardrailDraftRequest'
responses:
    "200":
        description: Saved global draft
        schema:
            $ref: '#/definitions/PolicyGuardrailDraft'
    "400":
        description: Invalid or ambiguous input
    "403":
        description: Missing global policy-management permission
    "409":
        description: Draft revision conflict
    "413":
        description: Request or YAML source exceeds its bound
summary: Save the global policy draft using optimistic concurrency
tags:
    - policy-guardrail
```

<a id="endpoint-34"></a>

## `/api/policy-guardrails/evaluations`

### GET

```yaml
parameters:
    - $ref: '#/parameters/history_count'
    - $ref: '#/parameters/history_before'
responses:
    "200":
        description: Newest value-free evaluation records first
        schema:
            items:
                $ref: '#/definitions/PolicyGuardrailEvaluationRecord'
            maxItems: 100
            type: array
    "400":
        description: Invalid or unexpected pagination query
    "403":
        description: Missing global policy-management permission
summary: List immutable policy evaluations across projects
tags:
    - policy-guardrail
```

<a id="endpoint-35"></a>

## `/api/policy-guardrails/impact`

### POST

```yaml
parameters:
    - in: body
      name: impact
      required: true
      schema:
        $ref: '#/definitions/PolicyGuardrailImpactRequest'
responses:
    "200":
        description: Per-fixture evaluations and allow/deny totals
        schema:
            $ref: '#/definitions/PolicyGuardrailImpact'
    "400":
        description: Invalid fixture collection
    "403":
        description: Missing global policy-management permission
    "413":
        description: Request exceeds 2 MiB
summary: Evaluate the global draft against up to 100 value-free fixtures
tags:
    - policy-guardrail
```

<a id="endpoint-36"></a>

## `/api/policy-guardrails/publish`

### POST

```yaml
parameters:
    - in: body
      name: publish
      required: true
      schema:
        $ref: '#/definitions/PolicyGuardrailPublishRequest'
responses:
    "201":
        description: New immutable active global revision
        schema:
            $ref: '#/definitions/PolicyGuardrailRevision'
    "400":
        description: Invalid request or draft policy
    "403":
        description: Missing global policy-management permission
    "409":
        description: Draft or publish revision conflict
summary: Compile and publish the current global draft
tags:
    - policy-guardrail
```

<a id="endpoint-37"></a>

## `/api/policy-guardrails/revisions`

### GET

```yaml
parameters:
    - $ref: '#/parameters/history_count'
    - $ref: '#/parameters/history_before'
responses:
    "200":
        description: Newest revisions first
        schema:
            items:
                $ref: '#/definitions/PolicyGuardrailRevision'
            maxItems: 100
            type: array
    "400":
        description: Invalid or unexpected pagination query
    "403":
        description: Missing global policy-management permission
summary: List immutable global policy revisions
tags:
    - policy-guardrail
```

<a id="endpoint-38"></a>

## `/api/policy-guardrails/rollback`

### POST

```yaml
description: Requires global.policy_guardrails.rollback independently of the manage permission.
parameters:
    - in: body
      name: rollback
      required: true
      schema:
        $ref: '#/definitions/PolicyGuardrailRollbackRequest'
responses:
    "201":
        description: New immutable rollback revision
        schema:
            $ref: '#/definitions/PolicyGuardrailRevision'
    "400":
        description: Invalid revision or rollback reason
    "403":
        description: Missing global rollback permission
    "404":
        description: Source global revision does not exist
    "409":
        description: Draft revision conflict
summary: Publish a new global revision copied from an earlier revision
tags:
    - policy-guardrail
```

<a id="endpoint-39"></a>

## `/api/policy-guardrails/test`

### POST

```yaml
parameters:
    - in: body
      name: fixture
      required: true
      schema:
        $ref: '#/definitions/PolicyGuardrailFixtureRequest'
responses:
    "200":
        description: Deterministic evaluation
        schema:
            $ref: '#/definitions/PolicyGuardrailEvaluation'
    "400":
        description: Invalid policy or fixture
    "403":
        description: Missing global policy-management permission
    "413":
        description: Request exceeds 2 MiB or YAML exceeds 64 KiB
summary: Evaluate global policy YAML against one value-free fixture
tags:
    - policy-guardrail
```

<a id="endpoint-40"></a>

## `/api/policy-guardrails/validate`

### POST

```yaml
parameters:
    - in: body
      name: source
      required: true
      schema:
        $ref: '#/definitions/PolicyGuardrailSourceRequest'
responses:
    "200":
        description: Bounded validation result
        schema:
            $ref: '#/definitions/PolicyGuardrailValidation'
    "400":
        description: Invalid request shape
    "403":
        description: Missing global policy-management permission
    "413":
        description: Request or YAML source exceeds its bound
summary: Validate and fingerprint global policy YAML without saving it
tags:
    - policy-guardrail
```

<a id="endpoint-41"></a>

## `/api/project/{project_id}/`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### GET

```yaml
responses:
    "200":
        description: Project
        schema:
            $ref: '#/definitions/Project'
summary: Fetch project
tags:
    - project
```

### PUT

```yaml
parameters:
    - in: body
      name: Project
      required: true
      schema:
        allOf:
            - $ref: '#/definitions/ProjectRequest'
            - properties:
                id:
                    minimum: 1
                    type: integer
responses:
    "204":
        description: Project saved
summary: Update project
tags:
    - project
```

### DELETE

```yaml
responses:
    "204":
        description: Project deleted
summary: Delete project
tags:
    - project
```

<a id="endpoint-42"></a>

## `/api/project/{project_id}/backup`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### GET

```yaml
responses:
    "200":
        description: Backup
        schema:
            $ref: '#/definitions/ProjectBackup'
summary: Backup A Project
tags:
    - project
```

<a id="endpoint-43"></a>

## `/api/project/{project_id}/environment`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### GET

```yaml
parameters:
    - description: sorting name
      format: name
      in: query
      name: sort
      required: true
      type: string
      x-example: name
    - description: ordering manner
      format: asc/desc
      in: query
      name: order
      required: true
      type: string
      x-example: desc
responses:
    "200":
        description: environment
        schema:
            items:
                $ref: '#/definitions/Environment'
            type: array
summary: Get environment
tags:
    - variable-group
```

### POST

```yaml
parameters:
    - in: body
      name: environment
      required: true
      schema:
        $ref: '#/definitions/EnvironmentRequest'
responses:
    "201":
        description: Environment created
        schema:
            $ref: '#/definitions/Environment'
summary: Add environment
tags:
    - variable-group
```

<a id="endpoint-44"></a>

## `/api/project/{project_id}/environment/{environment_id}`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/environment_id'
```

### GET

```yaml
responses:
    "200":
        description: environment object
        schema:
            $ref: '#/definitions/Environment'
summary: Get environment
tags:
    - variable-group
```

### PUT

```yaml
parameters:
    - in: body
      name: environment
      required: true
      schema:
        $ref: '#/definitions/EnvironmentRequest'
responses:
    "204":
        description: Environment Updated
summary: Update environment
tags:
    - variable-group
```

### DELETE

```yaml
responses:
    "204":
        description: environment removed
summary: Removes environment
tags:
    - variable-group
```

<a id="endpoint-45"></a>

## `/api/project/{project_id}/events`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### GET

```yaml
responses:
    "200":
        description: Array of events in chronological order
        schema:
            items:
                $ref: '#/definitions/Event'
            type: array
summary: Get Events related to this project
tags:
    - project
```

<a id="endpoint-46"></a>

## `/api/project/{project_id}/granted-credentials`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### GET

```yaml
description: Requires project.credentials.granted.list. Only enabled credentials with active, unexpired reference grants are returned.
parameters:
    - default: 25
      in: query
      maximum: 100
      minimum: 1
      name: count
      type: integer
    - default: 0
      in: query
      minimum: 0
      name: offset
      type: integer
responses:
    "200":
        description: Value-free effective project metadata
        schema:
            items:
                $ref: '#/definitions/GrantedCredential'
            type: array
    "400":
        description: Invalid or ambiguous pagination
    "403":
        description: Missing project.credentials.granted.list
    "404":
        description: Project not found or not visible
summary: List effective granted credential metadata for one project
tags:
    - global-credential
    - project
```

<a id="endpoint-47"></a>

## `/api/project/{project_id}/integrations`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### GET

```yaml
responses:
    "200":
        description: integration
        schema:
            items:
                $ref: '#/definitions/Integration'
            type: array
summary: get all integrations
tags:
    - integration
```

### POST

```yaml
parameters:
    - in: body
      name: Integration
      required: true
      schema:
        $ref: '#/definitions/IntegrationRequest'
responses:
    "201":
        description: Integration Created
        schema:
            $ref: '#/definitions/Integration'
summary: create a new integration
tags:
    - integration
```

<a id="endpoint-48"></a>

## `/api/project/{project_id}/integrations/aliases`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### GET

```yaml
responses:
    "200":
        description: Integration Aliases
        schema:
            items:
                $ref: '#/definitions/IntegrationAlias'
            type: array
summary: Get all integration aliases for the project
tags:
    - integration
```

### POST

```yaml
responses:
    "200":
        description: Integration Alias Created
        schema:
            $ref: '#/definitions/IntegrationAlias'
summary: Create a new integration alias for the project
tags:
    - integration
```

<a id="endpoint-49"></a>

## `/api/project/{project_id}/integrations/aliases/{alias_id}`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/alias_id'
```

### DELETE

```yaml
responses:
    "204":
        description: integration alias removed
summary: Remove integration alias
tags:
    - integration
```

<a id="endpoint-50"></a>

## `/api/project/{project_id}/integrations/{integration_id}`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/integration_id'
```

### GET

```yaml
responses:
    "200":
        description: Integration Value
        schema:
            $ref: '#/definitions/Integration'
summary: Get Integration
tags:
    - integration
```

### PUT

```yaml
parameters:
    - in: body
      name: Integration
      required: true
      schema:
        $ref: '#/definitions/IntegrationRequest'
responses:
    "204":
        description: Integration updated
summary: Update Integration
tags:
    - integration
```

### DELETE

```yaml
responses:
    "204":
        description: integration removed
summary: Remove integration
tags:
    - integration
```

<a id="endpoint-51"></a>

## `/api/project/{project_id}/integrations/{integration_id}/aliases`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/integration_id'
```

### GET

```yaml
responses:
    "200":
        description: Integration Aliases
        schema:
            items:
                $ref: '#/definitions/IntegrationAlias'
            type: array
summary: Get all aliases for an integration
tags:
    - integration
```

### POST

```yaml
responses:
    "200":
        description: Integration Alias Created
        schema:
            $ref: '#/definitions/IntegrationAlias'
summary: Create a new alias for an integration
tags:
    - integration
```

<a id="endpoint-52"></a>

## `/api/project/{project_id}/integrations/{integration_id}/aliases/{alias_id}`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/integration_id'
- $ref: '#/parameters/alias_id'
```

### DELETE

```yaml
responses:
    "204":
        description: integration alias removed
summary: Remove integration alias
tags:
    - integration
```

<a id="endpoint-53"></a>

## `/api/project/{project_id}/integrations/{integration_id}/matchers`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/integration_id'
```

### GET

```yaml
responses:
    "200":
        description: Integration Matcher
        schema:
            items:
                $ref: '#/definitions/IntegrationMatcher'
            type: array
summary: Get Integration Matcher linked to integration extractor
tags:
    - integration
```

### POST

```yaml
parameters:
    - in: body
      name: Integration Matcher
      required: true
      schema:
        $ref: '#/definitions/IntegrationMatcher'
responses:
    "200":
        description: Integration Matcher Created
    "400":
        description: Bad Integration Matcher params
summary: Add Integration Matcher
tags:
    - integration
```

<a id="endpoint-54"></a>

## `/api/project/{project_id}/integrations/{integration_id}/matchers/{matcher_id}`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/integration_id'
- $ref: '#/parameters/matcher_id'
```

### PUT

```yaml
parameters:
    - in: body
      name: Integration Matcher
      required: true
      schema:
        $ref: '#/definitions/IntegrationMatcherRequest'
responses:
    "204":
        description: Integration Matcher updated
    "400":
        description: Bad integration matcher parameter
summary: Updates Integration Matcher
tags:
    - integration
```

### DELETE

```yaml
responses:
    "204":
        description: integration matcher removed
summary: Removes integration matcher
tags:
    - integration
```

<a id="endpoint-55"></a>

## `/api/project/{project_id}/integrations/{integration_id}/values`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/integration_id'
```

### GET

```yaml
responses:
    "200":
        description: Integration Extracted Value
        schema:
            items:
                $ref: '#/definitions/IntegrationExtractValue'
            type: array
summary: Get Integration Extracted Values linked to integration extractor
tags:
    - integration
```

### POST

```yaml
parameters:
    - in: body
      name: Integration Extracted Value
      required: true
      schema:
        $ref: '#/definitions/IntegrationExtractValue'
responses:
    "201":
        description: Integration Extract Value Created
    "400":
        description: Bad Integration Extract Value params
summary: Add Integration Extracted Value
tags:
    - integration
```

<a id="endpoint-56"></a>

## `/api/project/{project_id}/integrations/{integration_id}/values/{extractvalue_id}`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/integration_id'
- $ref: '#/parameters/extractvalue_id'
```

### PUT

```yaml
parameters:
    - in: body
      name: Integration ExtractValue
      required: true
      schema:
        $ref: '#/definitions/IntegrationExtractValueRequest'
responses:
    "204":
        description: Integration Extract Value updated
    "400":
        description: Bad integration extract value parameter
summary: Updates Integration ExtractValue
tags:
    - integration
```

### DELETE

```yaml
responses:
    "204":
        description: integration extract value removed
summary: Removes integration extract value
tags:
    - integration
```

<a id="endpoint-57"></a>

## `/api/project/{project_id}/inventory`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### GET

```yaml
parameters:
    - description: sorting name
      enum:
        - name
        - type
      in: query
      name: sort
      required: true
      type: string
    - description: ordering manner
      enum:
        - asc
        - desc
      in: query
      name: order
      required: true
      type: string
responses:
    "200":
        description: inventory
        schema:
            items:
                $ref: '#/definitions/Inventory'
            type: array
summary: Get inventory
tags:
    - inventory
```

### POST

```yaml
parameters:
    - in: body
      name: Inventory
      required: true
      schema:
        $ref: '#/definitions/InventoryRequest'
responses:
    "201":
        description: inventory created
        schema:
            $ref: '#/definitions/Inventory'
summary: create inventory
tags:
    - inventory
```

<a id="endpoint-58"></a>

## `/api/project/{project_id}/inventory/{inventory_id}`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/inventory_id'
```

### GET

```yaml
responses:
    "200":
        description: inventory object
        schema:
            $ref: '#/definitions/Inventory'
summary: Get inventory
tags:
    - inventory
```

### PUT

```yaml
parameters:
    - in: body
      name: Inventory
      required: true
      schema:
        $ref: '#/definitions/InventoryRequest'
responses:
    "204":
        description: Inventory updated
summary: Updates inventory
tags:
    - inventory
```

### DELETE

```yaml
responses:
    "204":
        description: inventory removed
summary: Removes inventory
tags:
    - inventory
```

<a id="endpoint-59"></a>

## `/api/project/{project_id}/inventory/{inventory_id}/terraform/aliases`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/inventory_id'
```

### GET

```yaml
responses:
    "200":
        description: Alias metadata without credential material
    "403":
        description: Project-resource management permission required
summary: List Terraform HTTP backend aliases for one workspace inventory
tags:
    - terraform-state
```

### POST

```yaml
parameters:
    - in: body
      name: alias
      required: true
      schema:
        properties:
            auth_key_id:
                type: integer
        required:
            - auth_key_id
        type: object
responses:
    "201":
        description: Generated alias metadata
    "400":
        description: Invalid or cross-project credential binding
    "403":
        description: Project-resource management permission required
summary: Create a generated Terraform HTTP backend alias
tags:
    - terraform-state
```

<a id="endpoint-60"></a>

## `/api/project/{project_id}/inventory/{inventory_id}/terraform/aliases/{alias_id}`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/inventory_id'
- in: path
  name: alias_id
  required: true
  type: string
  x-example: terraform-backend-example
```

### GET

```yaml
responses:
    "200":
        description: Alias metadata
    "404":
        description: Alias not found
summary: Read Terraform HTTP backend alias metadata
tags:
    - terraform-state
```

### PUT

```yaml
parameters:
    - in: body
      name: alias
      required: true
      schema:
        properties:
            auth_key_id:
                type: integer
        required:
            - auth_key_id
        type: object
responses:
    "200":
        description: Updated alias metadata
    "400":
        description: Invalid credential binding
summary: Change the project login-password credential used by an alias
tags:
    - terraform-state
```

### DELETE

```yaml
responses:
    "204":
        description: Alias deleted
    "404":
        description: Alias not found
summary: Delete a Terraform HTTP backend alias
tags:
    - terraform-state
```

<a id="endpoint-61"></a>

## `/api/project/{project_id}/keys`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### GET

```yaml
parameters:
    - description: Filter by key type
      enum:
        - none
        - ssh
        - login_password
      in: query
      name: Key type
      required: false
      type: string
      x-example: none
    - description: sorting name
      enum:
        - name
        - type
      in: query
      name: sort
      required: true
      type: string
      x-example: type
    - description: ordering manner
      enum:
        - asc
        - desc
      in: query
      name: order
      required: true
      type: string
      x-example: asc
responses:
    "200":
        description: Access Keys
        schema:
            items:
                $ref: '#/definitions/AccessKey'
            type: array
summary: Get access keys linked to project
tags:
    - key-store
```

### POST

```yaml
parameters:
    - in: body
      name: Access Key
      required: true
      schema:
        $ref: '#/definitions/AccessKeyRequest'
responses:
    "201":
        description: Access Key created
        schema:
            $ref: '#/definitions/AccessKey'
    "400":
        description: Bad type
summary: Add access key
tags:
    - key-store
```

<a id="endpoint-62"></a>

## `/api/project/{project_id}/keys/generate`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### POST

```yaml
description: Generates an encrypted local SSH credential. The private key is never returned; Access Key encryption must be configured.
parameters:
    - in: body
      name: Generated SSH Key
      required: true
      schema:
        $ref: '#/definitions/GeneratedSSHKeyCreateRequest'
responses:
    "201":
        description: SSH key generated
        schema:
            $ref: '#/definitions/GeneratedSSHKeyResponse'
    "400":
        description: Invalid request, algorithm, storage, or encryption configuration
    "403":
        description: Project-resource management permission required
summary: Generate and store a local SSH key pair
tags:
    - key-store
```

<a id="endpoint-63"></a>

## `/api/project/{project_id}/keys/{key_id}`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/key_id'
```

### PUT

```yaml
parameters:
    - in: body
      name: Access Key
      required: true
      schema:
        $ref: '#/definitions/AccessKeyRequest'
responses:
    "204":
        description: Key updated
    "400":
        description: Bad type
summary: Updates access key
tags:
    - key-store
```

### DELETE

```yaml
responses:
    "204":
        description: access key removed
summary: Removes access key
tags:
    - key-store
```

<a id="endpoint-64"></a>

## `/api/project/{project_id}/keys/{key_id}/rotate`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/key_id'
```

### POST

```yaml
description: Replaces an existing local, non-synchronized SSH credential after explicit confirmation and returns only its new public metadata.
parameters:
    - in: body
      name: SSH Key Rotation
      required: true
      schema:
        $ref: '#/definitions/GeneratedSSHKeyRotateRequest'
responses:
    "200":
        description: SSH key rotated
        schema:
            $ref: '#/definitions/GeneratedSSHKeyResponse'
    "400":
        description: Rotation not confirmed or key is not eligible
    "403":
        description: Project-resource management permission required
summary: Rotate a local SSH key with a newly generated pair
tags:
    - key-store
```

<a id="endpoint-65"></a>

## `/api/project/{project_id}/notifications/test`

### POST

```yaml
description: Sends a test notification to all enabled messengers for the project
parameters:
    - $ref: '#/parameters/project_id'
responses:
    "409":
        description: Alerts not enabled for the project
summary: Send test notification
tags:
    - project
```

<a id="endpoint-66"></a>

## `/api/project/{project_id}/policy-guardrails`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### GET

```yaml
description: Requires the policy_guardrails read capability and project.policy_guardrails.manage.
responses:
    "200":
        description: Current draft and optional active immutable revision
        schema:
            $ref: '#/definitions/PolicyGuardrailState'
    "403":
        description: Missing project policy-management permission
    "404":
        description: Capability unavailable or project hidden
summary: Read the project policy draft and active revision
tags:
    - policy-guardrail
    - project
```

<a id="endpoint-67"></a>

## `/api/project/{project_id}/policy-guardrails/diff`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- in: query
  minimum: 1
  name: from_revision
  required: true
  type: integer
  x-example: 1
- in: query
  minimum: 1
  name: to_revision
  required: true
  type: integer
  x-example: 2
```

### GET

```yaml
responses:
    "200":
        description: Added, removed, and structurally changed rule IDs
        schema:
            $ref: '#/definitions/PolicyGuardrailDiff'
    "400":
        description: Invalid, equal, duplicated, or unexpected query values
    "403":
        description: Missing project policy-management permission
    "404":
        description: A revision is not visible in this project scope
summary: Compare two immutable project policy revisions
tags:
    - policy-guardrail
    - project
```

<a id="endpoint-68"></a>

## `/api/project/{project_id}/policy-guardrails/draft`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### PUT

```yaml
parameters:
    - in: body
      name: draft
      required: true
      schema:
        $ref: '#/definitions/PolicyGuardrailDraftRequest'
responses:
    "200":
        description: Saved draft with its next revision
        schema:
            $ref: '#/definitions/PolicyGuardrailDraft'
    "400":
        description: Invalid or ambiguous input
    "403":
        description: Missing project policy-management permission
    "409":
        description: Draft revision conflict
    "413":
        description: Request or YAML source exceeds its bound
summary: Save a project policy draft using optimistic concurrency
tags:
    - policy-guardrail
    - project
```

<a id="endpoint-69"></a>

## `/api/project/{project_id}/policy-guardrails/evaluations`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### GET

```yaml
parameters:
    - $ref: '#/parameters/history_count'
    - $ref: '#/parameters/history_before'
responses:
    "200":
        description: Newest value-free evaluation records first
        schema:
            items:
                $ref: '#/definitions/PolicyGuardrailEvaluationRecord'
            maxItems: 100
            type: array
    "400":
        description: Invalid or unexpected pagination query
    "403":
        description: Missing project policy-management permission
summary: List immutable project policy evaluations
tags:
    - policy-guardrail
    - project
```

<a id="endpoint-70"></a>

## `/api/project/{project_id}/policy-guardrails/impact`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### POST

```yaml
parameters:
    - in: body
      name: impact
      required: true
      schema:
        $ref: '#/definitions/PolicyGuardrailImpactRequest'
responses:
    "200":
        description: Per-fixture evaluations and allow/deny totals
        schema:
            $ref: '#/definitions/PolicyGuardrailImpact'
    "400":
        description: Invalid fixture collection or project scope
    "403":
        description: Missing project policy-management permission
    "413":
        description: Request exceeds 2 MiB
summary: Evaluate the project draft against up to 100 value-free fixtures
tags:
    - policy-guardrail
    - project
```

<a id="endpoint-71"></a>

## `/api/project/{project_id}/policy-guardrails/publish`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### POST

```yaml
parameters:
    - in: body
      name: publish
      required: true
      schema:
        $ref: '#/definitions/PolicyGuardrailPublishRequest'
responses:
    "201":
        description: New immutable active revision
        schema:
            $ref: '#/definitions/PolicyGuardrailRevision'
    "400":
        description: Invalid request or draft policy
    "403":
        description: Missing project policy-management permission
    "409":
        description: Draft or publish revision conflict
summary: Compile and publish the current project draft
tags:
    - policy-guardrail
    - project
```

<a id="endpoint-72"></a>

## `/api/project/{project_id}/policy-guardrails/revisions`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### GET

```yaml
parameters:
    - $ref: '#/parameters/history_count'
    - $ref: '#/parameters/history_before'
responses:
    "200":
        description: Newest revisions first
        schema:
            items:
                $ref: '#/definitions/PolicyGuardrailRevision'
            maxItems: 100
            type: array
    "400":
        description: Invalid or unexpected pagination query
    "403":
        description: Missing project policy-management permission
summary: List immutable project policy revisions
tags:
    - policy-guardrail
    - project
```

<a id="endpoint-73"></a>

## `/api/project/{project_id}/policy-guardrails/rollback`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### POST

```yaml
description: Requires project.policy_guardrails.rollback independently of the manage permission.
parameters:
    - in: body
      name: rollback
      required: true
      schema:
        $ref: '#/definitions/PolicyGuardrailRollbackRequest'
responses:
    "201":
        description: New immutable rollback revision
        schema:
            $ref: '#/definitions/PolicyGuardrailRevision'
    "400":
        description: Invalid revision or rollback reason
    "403":
        description: Missing project rollback permission
    "404":
        description: Source revision not visible in this project scope
    "409":
        description: Draft revision conflict
summary: Publish a new project revision copied from an earlier revision
tags:
    - policy-guardrail
    - project
```

<a id="endpoint-74"></a>

## `/api/project/{project_id}/policy-guardrails/test`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### POST

```yaml
parameters:
    - in: body
      name: fixture
      required: true
      schema:
        $ref: '#/definitions/PolicyGuardrailFixtureRequest'
responses:
    "200":
        description: Deterministic evaluation
        schema:
            $ref: '#/definitions/PolicyGuardrailEvaluation'
    "400":
        description: Invalid policy, fixture, or project scope
    "403":
        description: Missing project policy-management permission
    "413":
        description: Request exceeds 2 MiB or YAML exceeds 64 KiB
summary: Evaluate policy YAML against one value-free project fixture
tags:
    - policy-guardrail
    - project
```

<a id="endpoint-75"></a>

## `/api/project/{project_id}/policy-guardrails/validate`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### POST

```yaml
parameters:
    - in: body
      name: source
      required: true
      schema:
        $ref: '#/definitions/PolicyGuardrailSourceRequest'
responses:
    "200":
        description: Bounded validation result
        schema:
            $ref: '#/definitions/PolicyGuardrailValidation'
    "400":
        description: Invalid request shape
    "403":
        description: Missing project policy-management permission
    "413":
        description: Request or YAML source exceeds its bound
summary: Validate and fingerprint project policy YAML without saving it
tags:
    - policy-guardrail
    - project
```

<a id="endpoint-76"></a>

## `/api/project/{project_id}/repositories`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### GET

```yaml
parameters:
    - description: sorting name
      enum:
        - name
        - git_url
        - ssh_key
      in: query
      name: sort
      required: true
      type: string
    - description: ordering manner
      enum:
        - asc
        - desc
      format: asc/desc
      in: query
      name: order
      required: true
      type: string
responses:
    "200":
        description: repositories
        schema:
            items:
                $ref: '#/definitions/Repository'
            type: array
summary: Get repositories
tags:
    - repository
```

### POST

```yaml
parameters:
    - in: body
      name: Repository
      required: true
      schema:
        $ref: '#/definitions/RepositoryRequest'
responses:
    "201":
        description: Repository created
        schema:
            $ref: '#/definitions/Repository'
summary: Add repository
tags:
    - repository
```

<a id="endpoint-77"></a>

## `/api/project/{project_id}/repositories/{repository_id}`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/repository_id'
```

### GET

```yaml
responses:
    "200":
        description: repository object
        schema:
            $ref: '#/definitions/Repository'
summary: Get repository
tags:
    - repository
```

### PUT

```yaml
parameters:
    - in: body
      name: Repository
      required: true
      schema:
        $ref: '#/definitions/RepositoryRequest'
responses:
    "204":
        description: Repository updated
    "400":
        description: Bad request
summary: Updates repository
tags:
    - repository
```

### DELETE

```yaml
responses:
    "204":
        description: repository removed
summary: Removes repository
tags:
    - repository
```

<a id="endpoint-78"></a>

## `/api/project/{project_id}/role`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### GET

```yaml
responses:
    "200":
        description: Permissions
        schema:
            properties:
                permissions:
                    example: 0
                    type: number
                role:
                    example: owner
                    type: string
            type: object
summary: Fetch permissions of the current user for project
tags:
    - project
```

<a id="endpoint-79"></a>

## `/api/project/{project_id}/runner_tags`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### GET

```yaml
responses:
    "200":
        description: Runner tags
        schema:
            items:
                $ref: '#/definitions/RunnerTag'
            type: array
summary: Get project runner tags
tags:
    - runner
```

<a id="endpoint-80"></a>

## `/api/project/{project_id}/runners`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### GET

```yaml
description: Returns runners owned by the project together with global runners that have tags.
responses:
    "200":
        description: Runners
        schema:
            items:
                $ref: '#/definitions/Runner'
            type: array
summary: Get project runners
tags:
    - runner
```

### POST

```yaml
parameters:
    - in: body
      name: Runner
      required: true
      schema:
        $ref: '#/definitions/RunnerRequest'
responses:
    "201":
        description: Runner created
        schema:
            $ref: '#/definitions/RunnerWithToken'
    "400":
        description: Invalid request body or mismatched project ID
    "403":
        description: Plan does not allow adding more runners
summary: Add project runner
tags:
    - runner
```

<a id="endpoint-81"></a>

## `/api/project/{project_id}/runners/{runner_id}`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/runner_id'
```

### GET

```yaml
responses:
    "200":
        description: Runner
        schema:
            $ref: '#/definitions/Runner'
    "404":
        description: Runner not found
summary: Get project runner
tags:
    - runner
```

### PUT

```yaml
parameters:
    - in: body
      name: Runner
      required: true
      schema:
        $ref: '#/definitions/RunnerRequest'
responses:
    "204":
        description: Runner updated
    "400":
        description: Invalid request body or mismatched project ID
summary: Update project runner
tags:
    - runner
```

### DELETE

```yaml
responses:
    "204":
        description: Runner deleted
summary: Delete project runner
tags:
    - runner
```

<a id="endpoint-82"></a>

## `/api/project/{project_id}/runners/{runner_id}/active`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/runner_id'
```

### POST

```yaml
parameters:
    - in: body
      name: Active
      required: true
      schema:
        $ref: '#/definitions/RunnerActive'
responses:
    "204":
        description: Runner active state updated
    "400":
        description: Invalid request body
summary: Set project runner active state
tags:
    - runner
```

<a id="endpoint-83"></a>

## `/api/project/{project_id}/runners/{runner_id}/cache`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/runner_id'
```

### DELETE

```yaml
responses:
    "204":
        description: Runner cache cleared
summary: Clear project runner cache
tags:
    - runner
```

<a id="endpoint-84"></a>

## `/api/project/{project_id}/runners/{runner_id}/registration-token`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/runner_id'
```

### POST

```yaml
responses:
    "200":
        description: New registration token
        schema:
            $ref: '#/definitions/RunnerRegistrationToken'
    "400":
        description: Runner is already registered
summary: Regenerate the one-time registration token of an unregistered project runner
tags:
    - runner
```

<a id="endpoint-85"></a>

## `/api/project/{project_id}/schedules`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### GET

```yaml
responses:
    "200":
        description: Project schedules with backend-authoritative timing
        schema:
            items:
                $ref: '#/definitions/Schedule'
            type: array
summary: Get project schedules
tags:
    - schedule
```

### POST

```yaml
parameters:
    - in: body
      name: schedule
      required: true
      schema:
        $ref: '#/definitions/ScheduleRequest'
responses:
    "201":
        description: schedule created
        schema:
            $ref: '#/definitions/Schedule'
    "400":
        description: Invalid schedule, timezone, or cron expression
summary: create schedule
tags:
    - schedule
```

<a id="endpoint-86"></a>

## `/api/project/{project_id}/schedules/validate`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### POST

```yaml
parameters:
    - in: body
      name: schedule
      required: true
      schema:
        $ref: '#/definitions/ScheduleRequest'
responses:
    "200":
        description: Valid schedule with effective timezone and next run
        schema:
            $ref: '#/definitions/Schedule'
    "400":
        description: Invalid schedule, timezone, or cron expression
summary: Validate a schedule and preview its next occurrence
tags:
    - schedule
```

<a id="endpoint-87"></a>

## `/api/project/{project_id}/schedules/{schedule_id}`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/schedule_id'
```

### GET

```yaml
responses:
    "200":
        description: Schedule
        schema:
            $ref: '#/definitions/Schedule'
summary: Get schedule
tags:
    - schedule
```

### PUT

```yaml
parameters:
    - in: body
      name: schedule
      required: true
      schema:
        $ref: '#/definitions/ScheduleRequest'
responses:
    "200":
        description: schedule updated
        schema:
            $ref: '#/definitions/Schedule'
    "400":
        description: Invalid schedule, timezone, or cron expression
summary: Updates schedule
tags:
    - schedule
```

### DELETE

```yaml
responses:
    "204":
        description: schedule deleted
summary: Deletes schedule
tags:
    - schedule
```

<a id="endpoint-88"></a>

## `/api/project/{project_id}/tasks`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### GET

```yaml
responses:
    "200":
        description: Array of tasks in chronological order
        schema:
            items:
                $ref: '#/definitions/Task'
            type: array
summary: Get Tasks related to current project
tags:
    - task
```

### POST

```yaml
parameters:
    - description: Fingerprint returned by the reviewed task preflight
      in: header
      name: X-Semaphore-Preflight-Fingerprint
      required: false
      type: string
    - description: Opaque short-lived token returned by the reviewed task preflight
      in: header
      name: X-Semaphore-Preflight-Token
      required: false
      type: string
    - description: |
        Either template_id or template_name must be given. When both are given, template_id is used.
      in: body
      name: task
      required: true
      schema:
        properties:
            arguments:
                type: string
            debug:
                type: boolean
            diff:
                type: boolean
            dry_run:
                type: boolean
            environment:
                type: string
            git_branch:
                type: string
            inventory_id:
                type: integer
            limit:
                type: string
            message:
                type: string
            playbook:
                type: string
            ssh_keys:
                description: |
                    Additional SSH key references and their exact hosts. On templates and tasks, null inherits the parent selection and an empty array explicitly replaces it. Project always_ssh_keys are added in either case. Task overrides are restricted to users who can manage project resources and rejected for cross-project execution. Key IDs must identify project-owned SSH credentials. The complete encoded selection is bounded to 64 KiB. New projects accept only null or empty lists; assign bindings after creating their SSH credentials. Host lists are optional below five distinct task-agent identities, counting Repository and Inventory keys; runtime host routing is required from five. Explicit host lists apply at every size. This configures client selection, not an enforcement boundary against task-controlled SSH clients.
                example: []
                items:
                    $ref: '#/definitions/TaskSSHKeyBinding'
                maxItems: 64
                type: array
                x-nullable: true
            template_id:
                type: integer
            template_name:
                example: Build website
                type: string
        type: object
responses:
    "201":
        description: Task queued
        schema:
            $ref: '#/definitions/Task'
    "409":
        description: Reviewed plan is stale, expired, invalid, or currently denied
        schema:
            $ref: '#/definitions/ExecutionPreflightStale'
summary: Starts a job
tags:
    - task
```

<a id="endpoint-89"></a>

## `/api/project/{project_id}/tasks/last`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### GET

```yaml
responses:
    "200":
        description: Array of tasks in chronological order
        schema:
            items:
                $ref: '#/definitions/Task'
            type: array
summary: Get last 200 Tasks related to current project
tags:
    - task
```

<a id="endpoint-90"></a>

## `/api/project/{project_id}/tasks/preflight`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### POST

```yaml
parameters:
    - in: body
      name: task
      required: true
      schema:
        properties:
            ssh_keys:
                $ref: '#/definitions/TaskSSHKeyBindings'
            template_id:
                type: integer
        required:
            - template_id
        type: object
responses:
    "200":
        description: Value-free, provisional task execution plan
        schema:
            $ref: '#/definitions/ExecutionPreflightPlan'
    "403":
        description: Task start permission denied
    "404":
        description: Template hidden or execution preflight capability unavailable
summary: Preview a task execution plan without starting it
tags:
    - task
```

<a id="endpoint-91"></a>

## `/api/project/{project_id}/tasks/{task_id}`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/task_id'
```

### GET

```yaml
responses:
    "200":
        description: Task
        schema:
            $ref: '#/definitions/Task'
summary: Get a single task
tags:
    - task
```

### DELETE

```yaml
responses:
    "204":
        description: task deleted
summary: Deletes task (including output)
tags:
    - task
```

<a id="endpoint-92"></a>

## `/api/project/{project_id}/tasks/{task_id}/ansible/summary`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/task_id'
```

### GET

```yaml
description: Returns the project-scoped normalized summary without reparsing task logs. Missing or interrupted terminal summaries are repaired from persisted events.
responses:
    "200":
        description: Persisted task summary
        schema:
            $ref: '#/definitions/TaskSummary'
    "404":
        description: Project or task not found
summary: Get the persisted Ansible task summary
tags:
    - task
```

<a id="endpoint-93"></a>

## `/api/project/{project_id}/tasks/{task_id}/ansible/summary/errors`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/task_id'
- default: 50
  in: query
  maximum: 200
  minimum: 1
  name: count
  type: integer
- description: Return rows with IDs lower than this cursor
  in: query
  minimum: 1
  name: before
  type: integer
```

### GET

```yaml
responses:
    "200":
        description: Error result page
        schema:
            $ref: '#/definitions/TaskSummaryErrorPage'
    "404":
        description: Project or task not found
summary: Get a bounded page of redacted Ansible failures
tags:
    - task
```

<a id="endpoint-94"></a>

## `/api/project/{project_id}/tasks/{task_id}/ansible/summary/hosts`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/task_id'
- default: 50
  in: query
  maximum: 200
  minimum: 1
  name: count
  type: integer
- description: Return rows with IDs lower than this cursor
  in: query
  minimum: 1
  name: before
  type: integer
```

### GET

```yaml
responses:
    "200":
        description: Host result page
        schema:
            $ref: '#/definitions/TaskSummaryHostPage'
    "404":
        description: Project or task not found
summary: Get a bounded page of persisted Ansible host results
tags:
    - task
```

<a id="endpoint-95"></a>

## `/api/project/{project_id}/tasks/{task_id}/ansible/summary/stages`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/task_id'
- default: 50
  in: query
  maximum: 200
  minimum: 1
  name: count
  type: integer
- description: Return stage groups with event IDs lower than this cursor
  in: query
  minimum: 1
  name: before
  type: integer
```

### GET

```yaml
responses:
    "200":
        description: Stage result page
        schema:
            $ref: '#/definitions/TaskSummaryStagePage'
    "404":
        description: Project or task not found
summary: Get a bounded page of persisted Ansible stage results
tags:
    - task
```

<a id="endpoint-96"></a>

## `/api/project/{project_id}/tasks/{task_id}/credential-usage`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/task_id'
```

### GET

```yaml
parameters:
    - default: 25
      in: query
      maximum: 100
      minimum: 1
      name: count
      type: integer
    - in: query
      minimum: 1
      name: before_id
      type: integer
    - enum:
        - allowed
        - denied
        - failure
      in: query
      name: outcome
      type: string
responses:
    "200":
        description: Bounded task-scoped credential provenance
        schema:
            items:
                $ref: '#/definitions/GlobalCredentialUsage'
            type: array
    "400":
        description: Invalid or ambiguous filters
    "403":
        description: Task is not visible to the current user
summary: Get value-free credential provenance for a visible task
tags:
    - task
    - global-credential
```

<a id="endpoint-97"></a>

## `/api/project/{project_id}/tasks/{task_id}/output`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/task_id'
```

### GET

```yaml
responses:
    "200":
        description: output
        schema:
            items:
                $ref: '#/definitions/TaskOutput'
            type: array
summary: Get task output
tags:
    - task
```

<a id="endpoint-98"></a>

## `/api/project/{project_id}/tasks/{task_id}/raw_output`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/task_id'
```

### GET

```yaml
responses:
    "200":
        description: output
        headers:
            content-type:
                type: string
                x-example: text/plain; charset=utf-8
summary: Get task raw output
tags:
    - task
```

<a id="endpoint-99"></a>

## `/api/project/{project_id}/tasks/{task_id}/runner-attempts`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/task_id'
```

### GET

```yaml
responses:
    "200":
        description: Assignment attempts ordered by generation
        schema:
            items:
                $ref: '#/definitions/RunnerAttempt'
            type: array
summary: Get runner assignment attempts for a task
tags:
    - task
```

<a id="endpoint-100"></a>

## `/api/project/{project_id}/tasks/{task_id}/stop`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/task_id'
```

### POST

```yaml
parameters:
    - in: body
      name: body
      required: false
      schema:
        properties:
            force:
                description: Force stop (kill) the task immediately
                type: boolean
        type: object
responses:
    "204":
        description: Task queued
summary: Stop a job
tags:
    - task
```

<a id="endpoint-101"></a>

## `/api/project/{project_id}/templates`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### GET

```yaml
parameters:
    - description: sorting name
      enum:
        - name
        - playbook
        - ssh_key
        - inventory
        - environment
        - repository
      in: query
      name: sort
      required: true
      type: string
    - description: ordering manner
      enum:
        - asc
        - desc
      in: query
      name: order
      required: true
      type: string
    - description: Case-insensitive literal match over the visible template name, description, playbook, and runner tags. SQL wildcard characters have no special meaning.
      in: query
      maxLength: 256
      name: search
      required: false
      type: string
    - description: Optional page size. Omit to retain the unpaged list contract.
      in: query
      maximum: 200
      minimum: 1
      name: count
      required: false
      type: integer
    - description: Zero-based visible-result offset; requires count.
      in: query
      minimum: 0
      name: offset
      required: false
      type: integer
responses:
    "200":
        description: template
        schema:
            items:
                $ref: '#/definitions/Template'
                properties:
                    last_task:
                        $ref: '#/definitions/Task'
                    survey_vars:
                        items:
                            $ref: '#/definitions/TemplateSurveyVar'
                        type: array
            type: array
    "400":
        description: Invalid search or pagination query
summary: Get template
tags:
    - template
```

### POST

```yaml
parameters:
    - in: body
      name: template
      required: true
      schema:
        $ref: '#/definitions/TemplateRequest'
responses:
    "201":
        description: template created
        schema:
            $ref: '#/definitions/Template'
summary: create template
tags:
    - template
```

<a id="endpoint-102"></a>

## `/api/project/{project_id}/templates/{template_id}`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/template_id'
```

### GET

```yaml
responses:
    "200":
        description: template object
        schema:
            $ref: '#/definitions/Template'
summary: Get template
tags:
    - template
```

### PUT

```yaml
parameters:
    - in: body
      name: template
      required: true
      schema:
        $ref: '#/definitions/TemplateRequest'
responses:
    "204":
        description: template updated
summary: Updates template
tags:
    - template
```

### DELETE

```yaml
responses:
    "204":
        description: template removed
summary: Removes template
tags:
    - template
```

<a id="endpoint-103"></a>

## `/api/project/{project_id}/templates/{template_id}/perms/catalog`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/template_id'
```

### GET

```yaml
description: Returns the backend-authoritative catalog. Requires template ACL management permission.
responses:
    "200":
        description: Template permission catalog
        schema:
            items:
                properties:
                    capability_prerequisites:
                        items:
                            type: string
                        type: array
                        x-nullable: true
                    description:
                        type: string
                    id:
                        type: string
                    permission:
                        type: integer
                    scope:
                        enum:
                            - template
                        type: string
                required:
                    - id
                    - description
                    - scope
                    - permission
                    - capability_prerequisites
                type: object
            type: array
    "403":
        description: Permission denied
    "404":
        description: Project or template not found
summary: List assignable template permissions
tags:
    - template
```

<a id="endpoint-104"></a>

## `/api/project/{project_id}/templates/{template_id}/stop_all_tasks`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/template_id'
```

### POST

```yaml
parameters:
    - in: body
      name: body
      required: false
      schema:
        properties:
            force:
                description: Force stop (kill) all tasks immediately
                type: boolean
        type: object
responses:
    "204":
        description: tasks stopped
summary: Stop all active tasks of template
tags:
    - template
```

<a id="endpoint-105"></a>

## `/api/project/{project_id}/users`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### GET

```yaml
parameters:
    - description: sorting name
      enum:
        - name
        - username
        - email
        - role
      in: query
      name: sort
      required: true
      type: string
      x-example: email
    - description: ordering manner
      enum:
        - asc
        - desc
      in: query
      name: order
      required: true
      type: string
      x-example: desc
responses:
    "200":
        description: Users
        schema:
            items:
                $ref: '#/definitions/ProjectUser'
            type: array
summary: Get users linked to project
tags:
    - project
```

### POST

```yaml
parameters:
    - in: body
      name: User
      required: true
      schema:
        properties:
            role:
                enum:
                    - owner
                    - manager
                    - task_runner
                    - guest
                example: owner
                type: string
            user_id:
                minimum: 2
                type: integer
        type: object
responses:
    "204":
        description: User added
summary: Link user to project
tags:
    - project
```

<a id="endpoint-106"></a>

## `/api/project/{project_id}/users/{user_id}`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/user_id'
```

### PUT

```yaml
parameters:
    - in: body
      name: Project User
      required: true
      schema:
        properties:
            revision:
                minimum: 1
                type: integer
            role:
                enum:
                    - owner
                    - manager
                    - task_runner
                    - guest
                example: owner
                type: string
        required:
            - role
            - revision
        type: object
responses:
    "204":
        description: User updated
summary: Update user role
tags:
    - project
```

### DELETE

```yaml
responses:
    "204":
        description: User removed
summary: Removes user from project
tags:
    - project
```

<a id="endpoint-107"></a>

## `/api/project/{project_id}/views`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### GET

```yaml
responses:
    "200":
        description: view
        schema:
            items:
                $ref: '#/definitions/View'
            type: array
summary: Get view
tags:
    - project
```

### POST

```yaml
parameters:
    - in: body
      name: view
      required: true
      schema:
        $ref: '#/definitions/ViewRequest'
responses:
    "201":
        description: view created
        schema:
            $ref: '#/definitions/View'
summary: create view
tags:
    - project
```

<a id="endpoint-108"></a>

## `/api/project/{project_id}/views/{view_id}`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/view_id'
```

### GET

```yaml
responses:
    "200":
        description: view object
        schema:
            $ref: '#/definitions/View'
summary: Get view
tags:
    - project
```

### PUT

```yaml
parameters:
    - in: body
      name: view
      required: true
      schema:
        $ref: '#/definitions/ViewRequest'
responses:
    "204":
        description: view updated
summary: Updates view
tags:
    - project
```

### DELETE

```yaml
responses:
    "204":
        description: view removed
summary: Removes view
tags:
    - project
```

<a id="endpoint-109"></a>

## `/api/project/{project_id}/views/{view_id}/templates`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/view_id'
```

### GET

```yaml
parameters:
    - description: Case-insensitive literal match over the visible template name, description, playbook, and runner tags. SQL wildcard characters have no special meaning.
      in: query
      maxLength: 256
      name: search
      required: false
      type: string
    - in: query
      maximum: 200
      minimum: 1
      name: count
      required: false
      type: integer
    - description: Requires count.
      in: query
      minimum: 0
      name: offset
      required: false
      type: integer
responses:
    "200":
        description: Visible matching templates in deterministic order
        schema:
            items:
                $ref: '#/definitions/Template'
            type: array
    "400":
        description: Invalid search or pagination query
summary: Get visible templates in a view
tags:
    - template
```

<a id="endpoint-110"></a>

## `/api/project/{project_id}/workflow-artifact-retention`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### GET

```yaml
description: Requires project resource-management permission.
responses:
    "200":
        description: Current global/project policies and effective narrowed limits
        schema:
            $ref: '#/definitions/WorkflowArtifactRetentionState'
    "403":
        description: Missing project resource-management permission
    "404":
        description: Project or Enhanced retention governance is unavailable
summary: Read effective project workflow file artifact retention
tags:
    - workflow
    - project
```

### PUT

```yaml
description: The project policy may only narrow the current global or built-in limits. Scope, project, revision, actor, and database timestamp are derived by the server.
parameters:
    - in: body
      name: retention
      required: true
      schema:
        $ref: '#/definitions/WorkflowArtifactRetentionUpdate'
responses:
    "200":
        description: Published project policy and effective narrowed limits
        schema:
            $ref: '#/definitions/WorkflowArtifactRetentionState'
    "400":
        description: Invalid or unexpected input
    "403":
        description: Missing project resource-management permission
    "404":
        description: Project or Enhanced retention governance is unavailable
    "409":
        description: Expected revision is stale or the project policy widens global limits
    "413":
        description: Request exceeds 16 KiB
summary: Publish a new project workflow file artifact retention revision
tags:
    - workflow
    - project
```

<a id="endpoint-111"></a>

## `/api/project/{project_id}/workflows`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
```

### GET

```yaml
responses:
    "200":
        description: workflow templates
        schema:
            items:
                $ref: '#/definitions/WorkflowTemplate'
            type: array
summary: Get workflows
tags:
    - workflow
```

### POST

```yaml
parameters:
    - in: body
      name: workflow
      required: true
      schema:
        $ref: '#/definitions/WorkflowTemplate'
responses:
    "201":
        description: Workflow template created
        schema:
            $ref: '#/definitions/WorkflowTemplate'
summary: Add workflow
tags:
    - workflow
```

<a id="endpoint-112"></a>

## `/api/project/{project_id}/workflows/{workflow_id}`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/workflow_id'
```

### GET

```yaml
responses:
    "200":
        description: workflow template
        schema:
            $ref: '#/definitions/WorkflowTemplate'
summary: Get workflow
tags:
    - workflow
```

### PUT

```yaml
parameters:
    - in: body
      name: workflow
      required: true
      schema:
        $ref: '#/definitions/WorkflowTemplate'
responses:
    "200":
        description: Updated workflow
        schema:
            $ref: '#/definitions/WorkflowTemplate'
summary: Update workflow
tags:
    - workflow
```

### DELETE

```yaml
responses:
    "204":
        description: workflow removed
summary: Remove workflow
tags:
    - workflow
```

<a id="endpoint-113"></a>

## `/api/project/{project_id}/workflows/{workflow_id}/preflight`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/workflow_id'
```

### POST

```yaml
responses:
    "200":
        description: Value-free, provisional workflow execution plan
        schema:
            $ref: '#/definitions/ExecutionPreflightPlan'
    "403":
        description: Workflow start permission denied
    "404":
        description: Workflow hidden or execution preflight capability unavailable
summary: Preview a workflow execution plan without starting it
tags:
    - workflow
```

<a id="endpoint-114"></a>

## `/api/project/{project_id}/workflows/{workflow_id}/run`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/workflow_id'
```

### POST

```yaml
parameters:
    - description: Reuses the same workflow attempt when repeated for this workflow
      in: header
      maxLength: 64
      name: Idempotency-Key
      required: false
      type: string
    - description: Fingerprint returned by the reviewed workflow preflight
      in: header
      name: X-Semaphore-Preflight-Fingerprint
      required: false
      type: string
    - description: Opaque short-lived token returned by the reviewed workflow preflight
      in: header
      name: X-Semaphore-Preflight-Token
      required: false
      type: string
responses:
    "201":
        description: workflow run created
        headers:
            Idempotency-Key:
                description: Correlation key used for this workflow attempt
                type: string
        schema:
            $ref: '#/definitions/WorkflowRun'
    "409":
        description: Reviewed plan is stale, expired, invalid, or currently denied
        schema:
            $ref: '#/definitions/ExecutionPreflightStale'
summary: Run workflow
tags:
    - workflow
```

<a id="endpoint-115"></a>

## `/api/project/{project_id}/workflows/{workflow_id}/runs`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/workflow_id'
```

### GET

```yaml
responses:
    "200":
        description: workflow runs
        schema:
            items:
                $ref: '#/definitions/WorkflowRun'
            type: array
summary: Get workflow runs
tags:
    - workflow
```

<a id="endpoint-116"></a>

## `/api/project/{project_id}/workflows/{workflow_id}/runs/{run_id}`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/workflow_id'
- $ref: '#/parameters/run_id'
```

### GET

```yaml
responses:
    "200":
        description: workflow run details
        schema:
            $ref: '#/definitions/WorkflowRunDetails'
summary: Get workflow run details
tags:
    - workflow
```

<a id="endpoint-117"></a>

## `/api/project/{project_id}/workflows/{workflow_id}/runs/{run_id}/approvals`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/workflow_id'
- $ref: '#/parameters/run_id'
```

### GET

```yaml
responses:
    "200":
        description: workflow approvals
        schema:
            items:
                $ref: '#/definitions/WorkflowApproval'
            type: array
summary: Get workflow run approvals
tags:
    - workflow
```

<a id="endpoint-118"></a>

## `/api/project/{project_id}/workflows/{workflow_id}/runs/{run_id}/approvals/{node_id}`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/workflow_id'
- $ref: '#/parameters/run_id'
- $ref: '#/parameters/node_id'
```

### POST

```yaml
parameters:
    - in: body
      name: approval
      required: true
      schema:
        $ref: '#/definitions/WorkflowApprovalResolveRequest'
responses:
    "200":
        description: approval resolved
        schema:
            $ref: '#/definitions/WorkflowApproval'
summary: Resolve workflow approval
tags:
    - workflow
```

<a id="endpoint-119"></a>

## `/api/project/{project_id}/workflows/{workflow_id}/runs/{run_id}/artifacts`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/workflow_id'
- $ref: '#/parameters/run_id'
```

### GET

```yaml
responses:
    "200":
        description: merged artifacts
        schema:
            additionalProperties: true
            type: object
summary: Get merged workflow run artifacts
tags:
    - workflow
```

<a id="endpoint-120"></a>

## `/api/project/{project_id}/workflows/{workflow_id}/runs/{run_id}/file-artifacts`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/workflow_id'
- $ref: '#/parameters/run_id'
```

### GET

```yaml
description: Returns only available or expired metadata after current workflow and artifact-role authorization. Staging and failed uploads are never visible.
responses:
    "200":
        description: Newest authorized file artifact metadata first
        schema:
            items:
                $ref: '#/definitions/WorkflowFileArtifact'
            maxItems: 100
            type: array
    "404":
        description: Workflow run is hidden or does not exist
summary: List authorized file artifact metadata for a workflow run
tags:
    - workflow
```

### POST

```yaml
description: Workflow, run, node, task attempt, producer, credentials, and retention provenance are revalidated and derived by the server. The request reserves the immutable run quota.
parameters:
    - in: body
      name: artifact
      required: true
      schema:
        $ref: '#/definitions/WorkflowFileArtifactUpload'
responses:
    "201":
        description: Staging metadata with revision 1
        schema:
            $ref: '#/definitions/WorkflowFileArtifact'
    "400":
        description: Invalid metadata or task-attempt binding
    "404":
        description: Workflow run or producer is hidden or unavailable
    "409":
        description: Artifact identity or task attempt conflicts with current state
    "413":
        description: Metadata body, per-artifact, per-run, or artifact-count limit exceeded
summary: Begin a bounded file artifact upload for the current task attempt
tags:
    - workflow
```

<a id="endpoint-121"></a>

## `/api/project/{project_id}/workflows/{workflow_id}/runs/{run_id}/file-artifacts/{artifact_id}`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/workflow_id'
- $ref: '#/parameters/run_id'
- $ref: '#/parameters/artifact_id'
```

### GET

```yaml
responses:
    "200":
        description: Authorized available metadata
        schema:
            $ref: '#/definitions/WorkflowFileArtifact'
    "404":
        description: Artifact is missing, hidden, partial, failed, expired, or deleted
summary: Read one available file artifact metadata record
tags:
    - workflow
```

<a id="endpoint-122"></a>

## `/api/project/{project_id}/workflows/{workflow_id}/runs/{run_id}/file-artifacts/{artifact_id}/content`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/workflow_id'
- $ref: '#/parameters/run_id'
- $ref: '#/parameters/artifact_id'
```

### GET

```yaml
parameters:
    - description: Byte ranges are not supported; any non-empty value returns 416.
      in: header
      name: Range
      required: false
      type: string
produces:
    - application/octet-stream
responses:
    "200":
        description: Exact immutable file bytes
        headers:
            Accept-Ranges:
                description: Always none
                type: string
            Cache-Control:
                description: Always private, no-store
                type: string
            Content-Disposition:
                description: Safe attachment filename generated by the server
                type: string
            Content-Length:
                description: Immutable artifact size
                format: int64
                type: integer
            X-Checksum-SHA256:
                description: Lowercase SHA-256 checksum of the streamed bytes
                type: string
            X-Content-Type-Options:
                description: Always nosniff
                type: string
        schema:
            format: binary
            type: string
    "404":
        description: Artifact is missing, hidden, partial, failed, expired, or deleted
    "416":
        description: Range requests are unsupported
summary: Stream an authorized available file artifact
tags:
    - workflow
```

### PUT

```yaml
consumes:
    - application/octet-stream
parameters:
    - in: query
      minimum: 1
      name: revision
      required: true
      type: integer
      x-example: 1
    - format: int64
      in: query
      minimum: 0
      name: offset
      required: true
      type: integer
      x-example: 0
    - in: body
      name: chunk
      required: true
      schema:
        format: binary
        maxLength: 1048576
        type: string
responses:
    "200":
        description: Updated staging metadata and next revision
        schema:
            $ref: '#/definitions/WorkflowFileArtifact'
    "400":
        description: Invalid revision, offset, empty body, or task-attempt binding
    "404":
        description: Artifact or producer is hidden or unavailable
    "409":
        description: Revision, offset, state, or task-attempt conflict
    "413":
        description: Chunk exceeds 1 MiB
summary: Append one exact-offset bounded chunk to a staging artifact
tags:
    - workflow
```

### HEAD

```yaml
responses:
    "200":
        description: The same safe content headers as GET, without a response body
    "404":
        description: Artifact is missing, hidden, partial, failed, expired, or deleted
    "416":
        description: Range requests are unsupported
summary: Authorize and inspect an available file artifact without streaming content
tags:
    - workflow
```

<a id="endpoint-123"></a>

## `/api/project/{project_id}/workflows/{workflow_id}/runs/{run_id}/file-artifacts/{artifact_id}/finalize`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/workflow_id'
- $ref: '#/parameters/run_id'
- $ref: '#/parameters/artifact_id'
```

### POST

```yaml
parameters:
    - in: query
      minimum: 1
      name: revision
      required: true
      type: integer
      x-example: 1
responses:
    "200":
        description: Available immutable metadata
        schema:
            $ref: '#/definitions/WorkflowFileArtifact'
    "400":
        description: Invalid revision or task-attempt binding
    "404":
        description: Artifact or producer is hidden or unavailable
    "409":
        description: Revision, state, or task-attempt conflict
    "422":
        description: Content is incomplete or its SHA-256 checksum does not match
summary: Atomically finalize and expose a complete staging artifact
tags:
    - workflow
```

<a id="endpoint-124"></a>

## `/api/project/{project_id}/workflows/{workflow_id}/runs/{run_id}/stop`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/workflow_id'
- $ref: '#/parameters/run_id'
```

### POST

```yaml
responses:
    "200":
        description: workflow run stopped
        schema:
            $ref: '#/definitions/WorkflowRun'
summary: Stop an active workflow run
tags:
    - workflow
```

<a id="endpoint-125"></a>

## `/api/project/{project_id}/workflows/{workflow_id}/triggers`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/workflow_id'
```

### GET

```yaml
responses:
    "200":
        description: Triggers including non-secret webhook key metadata
        schema:
            items:
                $ref: '#/definitions/WorkflowTrigger'
            maxItems: 64
            type: array
    "403":
        description: Workflow administration permission required
summary: List safe workflow trigger resources
tags:
    - workflow
    - signed-webhook
```

### POST

```yaml
parameters:
    - in: body
      name: trigger
      required: true
      schema:
        $ref: '#/definitions/WorkflowTriggerMutation'
responses:
    "201":
        description: Trigger plus one-time credential material when its type requires it
        schema:
            $ref: '#/definitions/WorkflowTriggerCredentialResult'
    "400":
        description: Invalid or unexpected input
    "403":
        description: Workflow administration permission required
    "409":
        description: Trigger limit or state conflict
summary: Create a trigger and reveal its API credential or webhook signing secret once
tags:
    - workflow
    - signed-webhook
```

<a id="endpoint-126"></a>

## `/api/project/{project_id}/workflows/{workflow_id}/triggers/{trigger_id}/history`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/workflow_id'
- $ref: '#/parameters/trigger_id'
```

### GET

```yaml
parameters:
    - $ref: '#/parameters/history_count'
    - $ref: '#/parameters/history_before'
responses:
    "200":
        description: Newest safe invocation records first
        schema:
            items:
                $ref: '#/definitions/WorkflowTriggerHistoryEntry'
            maxItems: 100
            type: array
    "403":
        description: Workflow administration permission required
summary: List safe trigger invocation and webhook replay history
tags:
    - workflow
    - signed-webhook
```

<a id="endpoint-127"></a>

## `/api/project/{project_id}/workflows/{workflow_id}/triggers/{trigger_id}/webhook-signing/bootstrap`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/workflow_id'
- $ref: '#/parameters/trigger_id'
```

### POST

```yaml
parameters:
    - in: body
      name: revision
      required: true
      schema:
        $ref: '#/definitions/WorkflowTriggerRevisionRequest'
responses:
    "200":
        description: Updated trigger and one-time signing secret
        schema:
            $ref: '#/definitions/WorkflowTriggerCredentialResult'
    "403":
        description: Workflow administration permission required
    "409":
        description: Stale revision, invalid signing state, or encryption unavailable
summary: Create and reveal a current signing secret once for a migrated webhook trigger
tags:
    - workflow
    - signed-webhook
```

<a id="endpoint-128"></a>

## `/api/project/{project_id}/workflows/{workflow_id}/triggers/{trigger_id}/webhook-signing/promote`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/workflow_id'
- $ref: '#/parameters/trigger_id'
```

### POST

```yaml
parameters:
    - in: body
      name: revision
      required: true
      schema:
        $ref: '#/definitions/WorkflowTriggerRevisionRequest'
responses:
    "200":
        description: Updated trigger with safe key IDs and generations
        schema:
            $ref: '#/definitions/WorkflowTrigger'
    "403":
        description: Workflow administration permission required
    "409":
        description: Stale revision or next key is not staged
summary: Promote a staged workflow webhook key and retain the old key for overlap
tags:
    - workflow
    - signed-webhook
```

<a id="endpoint-129"></a>

## `/api/project/{project_id}/workflows/{workflow_id}/triggers/{trigger_id}/webhook-signing/revoke`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/workflow_id'
- $ref: '#/parameters/trigger_id'
```

### POST

```yaml
parameters:
    - in: body
      name: revision
      required: true
      schema:
        $ref: '#/definitions/WorkflowTriggerRevisionRequest'
responses:
    "200":
        description: Updated trigger with safe key metadata
        schema:
            $ref: '#/definitions/WorkflowTrigger'
    "403":
        description: Workflow administration permission required
    "409":
        description: Stale revision or invalid signing state
summary: Revoke a staged or retired workflow webhook next key
tags:
    - workflow
    - signed-webhook
```

<a id="endpoint-130"></a>

## `/api/project/{project_id}/workflows/{workflow_id}/triggers/{trigger_id}/webhook-signing/stage`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/workflow_id'
- $ref: '#/parameters/trigger_id'
```

### POST

```yaml
parameters:
    - in: body
      name: revision
      required: true
      schema:
        $ref: '#/definitions/WorkflowTriggerRevisionRequest'
responses:
    "200":
        description: Updated trigger and one-time next signing secret
        schema:
            $ref: '#/definitions/WorkflowTriggerCredentialResult'
    "403":
        description: Workflow administration permission required
    "409":
        description: Stale revision, occupied next-key slot, or encryption unavailable
summary: Stage and reveal the next workflow webhook signing secret once
tags:
    - workflow
    - signed-webhook
```

<a id="endpoint-131"></a>

## `/api/projects`

### GET

```yaml
responses:
    "200":
        description: List of projects
        schema:
            items:
                $ref: '#/definitions/Project'
            type: array
summary: Get projects
tags:
    - project
```

### POST

```yaml
consumes:
    - application/json
parameters:
    - in: body
      name: Project
      required: true
      schema:
        $ref: '#/definitions/ProjectRequest'
responses:
    "201":
        description: Created project
        schema:
            $ref: '#/definitions/Project'
summary: Create a new project
tags:
    - project
```

<a id="endpoint-132"></a>

## `/api/projects/restore`

### POST

```yaml
consumes:
    - application/json
parameters:
    - in: body
      name: Backup
      required: true
      schema:
        $ref: '#/definitions/ProjectBackup'
responses:
    "200":
        description: Created project
        schema:
            $ref: '#/definitions/Project'
summary: Restore Project
tags:
    - project
```

<a id="endpoint-133"></a>

## `/api/roles/project-permissions`

### GET

```yaml
description: Returns the authoritative project permission catalog without selecting an arbitrary project. Requires global role management and the project_roles capability.
responses:
    "200":
        description: Project permission catalog for global roles
        schema:
            items:
                properties:
                    capability_prerequisites:
                        items:
                            type: string
                        type: array
                        x-nullable: true
                    description:
                        type: string
                    id:
                        type: string
                    permission:
                        type: integer
                    scope:
                        enum:
                            - project
                        type: string
                required:
                    - id
                    - description
                    - scope
                    - permission
                    - capability_prerequisites
                type: object
            type: array
    "403":
        description: Permission denied or capability unavailable
summary: List project permissions available to global roles
tags:
    - user
```

<a id="endpoint-134"></a>

## `/api/runner_tags`

### GET

```yaml
responses:
    "200":
        description: Runner tags
        schema:
            items:
                $ref: '#/definitions/RunnerTag'
            type: array
summary: Get global runner tags
tags:
    - runner
```

<a id="endpoint-135"></a>

## `/api/runners`

### GET

```yaml
responses:
    "200":
        description: Runners
        schema:
            items:
                $ref: '#/definitions/Runner'
            type: array
summary: Get all global runners
tags:
    - runner
```

### POST

```yaml
parameters:
    - in: body
      name: Runner
      required: true
      schema:
        $ref: '#/definitions/RunnerRequest'
responses:
    "201":
        description: Runner created
        schema:
            $ref: '#/definitions/RunnerWithToken'
    "400":
        description: Runner not created
summary: Add global runner
tags:
    - runner
```

<a id="endpoint-136"></a>

## `/api/runners/{runner_id}`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/global_runner_id'
```

### GET

```yaml
responses:
    "200":
        description: Runner
        schema:
            $ref: '#/definitions/Runner'
    "404":
        description: Runner not found
summary: Get global runner
tags:
    - runner
```

### PUT

```yaml
parameters:
    - in: body
      name: Runner
      required: true
      schema:
        $ref: '#/definitions/RunnerRequest'
responses:
    "204":
        description: Runner updated
    "400":
        description: Runner not updated
summary: Update global runner
tags:
    - runner
```

### DELETE

```yaml
responses:
    "204":
        description: Runner deleted
summary: Delete global runner
tags:
    - runner
```

<a id="endpoint-137"></a>

## `/api/runners/{runner_id}/active`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/global_runner_id'
```

### POST

```yaml
parameters:
    - in: body
      name: Active
      required: true
      schema:
        $ref: '#/definitions/RunnerActive'
responses:
    "204":
        description: Runner active state updated
    "400":
        description: Invalid request body
summary: Set global runner active state
tags:
    - runner
```

<a id="endpoint-138"></a>

## `/api/runners/{runner_id}/cache`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/global_runner_id'
```

### DELETE

```yaml
responses:
    "204":
        description: Runner cache cleared
summary: Clear global runner cache
tags:
    - runner
```

<a id="endpoint-139"></a>

## `/api/runners/{runner_id}/registration-token`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/global_runner_id'
```

### POST

```yaml
responses:
    "200":
        description: New registration token
        schema:
            $ref: '#/definitions/RunnerRegistrationToken'
    "400":
        description: Runner is already registered
summary: Regenerate the one-time registration token of an unregistered global runner
tags:
    - runner
```

<a id="endpoint-140"></a>

## `/api/terraform/{alias}`

Parameters shared by all methods at this path:

```yaml
- in: path
  maxLength: 100
  name: alias
  required: true
  type: string
  x-example: terraform-backend-example
```

### GET

```yaml
responses:
    "200":
        description: Current state JSON
    "401":
        description: Invalid alias credentials
    "404":
        description: Alias or state not found
summary: Read the current encrypted Terraform HTTP backend state
tags:
    - terraform-state
```

### POST

```yaml
parameters:
    - in: body
      name: state
      required: true
      schema:
        additionalProperties: true
        example:
            lineage: terraform-backend-example
            serial: 1
            version: 4
        type: object
responses:
    "200":
        description: State stored
    "401":
        description: Invalid alias credentials
    "409":
        description: State locked by another client
summary: Append a new encrypted Terraform HTTP backend state version
tags:
    - terraform-state
```

### DELETE

```yaml
responses:
    "200":
        description: State deleted
    "401":
        description: Invalid alias credentials
    "409":
        description: State locked by another client
summary: Append a deletion tombstone for the current Terraform state
tags:
    - terraform-state
```

### X-LOCK

OpenAPI extension for the actual HTTP `LOCK` method:

```yaml
summary: Acquire Terraform state lock
responses:
  "200":
    description: Lock acquired
  "409":
    description: State already locked; lock info is returned
```

### X-UNLOCK

OpenAPI extension for the actual HTTP `UNLOCK` method:

```yaml
summary: Release Terraform state lock with the matching lock ID
responses:
  "200":
    description: Lock released
  "409":
    description: Lock ID does not own the state lock
```

<a id="endpoint-141"></a>

## `/api/user/`

### GET

```yaml
responses:
    "200":
        description: User
        schema:
            $ref: '#/definitions/User'
summary: Fetch logged in user
tags:
    - user
```

<a id="endpoint-142"></a>

## `/api/user/options`

### GET

```yaml
description: |
    Returns the per-user options of the authenticated user as a key/value map. Keys are returned without the internal `user<id>.` namespace prefix. Returns an empty object when the user has no stored options.
responses:
    "200":
        description: User options
        schema:
            additionalProperties:
                type: string
            example:
                nav.unpinnedItems: '["dashboard","history"]'
            type: object
summary: Fetches the current user's stored options
tags:
    - user
```

### POST

```yaml
consumes:
    - application/json
description: |
    Stores one option for the authenticated user. The `key` is an allowlisted suffix (e.g. `nav.unpinnedItems`); the server prepends the user namespace, so a request can never read or write another user's options or a global option. Unknown keys are rejected with 400.
parameters:
    - in: body
      name: body
      required: true
      schema:
        $ref: '#/definitions/Option'
responses:
    "200":
        description: Stored option
        schema:
            $ref: '#/definitions/Option'
    "400":
        description: Unknown user option key
summary: Stores a single option for the current user
tags:
    - user
```

<a id="endpoint-143"></a>

## `/api/user/tokens`

### GET

```yaml
responses:
    "200":
        description: API Tokens
        schema:
            items:
                $ref: '#/definitions/APIToken'
            type: array
summary: Fetch API tokens for user
tags:
    - authentication
    - user
```

### POST

```yaml
parameters:
    - in: body
      name: body
      required: false
      schema:
        properties:
            name:
                example: my CI token
                type: string
        type: object
responses:
    "201":
        description: API Token
        schema:
            $ref: '#/definitions/APIToken'
summary: Create an API token
tags:
    - authentication
    - user
```

<a id="endpoint-144"></a>

## `/api/user/tokens/{api_token_id}`

Parameters shared by all methods at this path:

```yaml
- description: Stable token_ref returned by GET or POST. Legacy credential prefixes remain accepted for backward compatibility.
  in: path
  name: api_token_id
  required: true
  type: string
  x-example: semaphore-token-sha256-0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
```

### DELETE

```yaml
responses:
    "204":
        description: Expired API Token
summary: Expires API token
tags:
    - authentication
    - user
```

<a id="endpoint-145"></a>

## `/api/users`

### GET

```yaml
responses:
    "200":
        description: Users
        schema:
            items:
                $ref: '#/definitions/User'
            type: array
summary: Fetches all users
tags:
    - user
```

### POST

```yaml
consumes:
    - application/json
parameters:
    - in: body
      name: User
      required: true
      schema:
        $ref: '#/definitions/UserRequest'
responses:
    "201":
        description: User created
        schema:
            $ref: '#/definitions/User'
    "400":
        description: User creation failed
summary: Creates a user
tags:
    - user
```

<a id="endpoint-146"></a>

## `/api/users/{user_id}/`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/user_id'
```

### GET

```yaml
responses:
    "200":
        description: User profile
        schema:
            $ref: '#/definitions/User'
summary: Fetches a user profile
tags:
    - user
```

### PUT

```yaml
consumes:
    - application/json
parameters:
    - in: body
      name: User
      required: true
      schema:
        $ref: '#/definitions/UserPutRequest'
responses:
    "204":
        description: User Updated
summary: Updates user details
tags:
    - user
```

### DELETE

```yaml
responses:
    "204":
        description: User deleted
summary: Deletes user
tags:
    - user
```

<a id="endpoint-147"></a>

## `/api/users/{user_id}/password`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/user_id'
```

### POST

```yaml
consumes:
    - application/json
parameters:
    - in: body
      name: Password
      required: true
      schema:
        properties:
            password:
                format: password
                type: string
        type: object
responses:
    "204":
        description: Password updated
summary: Updates user password
tags:
    - user
```

<a id="endpoint-148"></a>

## `/api/workflow-artifact-retention`

### GET

```yaml
description: Requires global system-management permission. A missing global policy is represented by effective built-in revision 0.
responses:
    "200":
        description: Published global policy, if any, and effective limits
        schema:
            $ref: '#/definitions/WorkflowArtifactRetentionState'
    "403":
        description: Missing global system-management permission
    "404":
        description: Enhanced retention governance is unavailable
summary: Read global workflow file artifact retention
tags:
    - workflow
```

### PUT

```yaml
description: Scope, revision, actor, and database timestamp are derived by the server. A tighter global policy cannot invalidate a current project policy.
parameters:
    - in: body
      name: retention
      required: true
      schema:
        $ref: '#/definitions/WorkflowArtifactRetentionUpdate'
responses:
    "200":
        description: Published global policy and effective limits
        schema:
            $ref: '#/definitions/WorkflowArtifactRetentionState'
    "400":
        description: Invalid or unexpected input
    "403":
        description: Missing global system-management permission
    "404":
        description: Enhanced retention governance is unavailable
    "409":
        description: Expected revision is stale or a current project policy would be widened
    "413":
        description: Request exceeds 16 KiB
summary: Publish a new global workflow file artifact retention revision
tags:
    - workflow
```

<a id="endpoint-149"></a>

## `/api/workflow-triggers/{project_id}/{workflow_id}/{trigger_id}/webhook`

Parameters shared by all methods at this path:

```yaml
- $ref: '#/parameters/project_id'
- $ref: '#/parameters/workflow_id'
- $ref: '#/parameters/trigger_id'
```

### POST

```yaml
description: The HMAC binds POST, the exact raw path and query, event ID, Unix timestamp, key ID, and exact body bytes using the semaphore.webhook.v1 binary framing. Every protocol header is required exactly once. Bearer fallback is rejected.
parameters:
    - enum:
        - semaphore.webhook.v1
      in: header
      name: X-Semaphore-Webhook-Version
      required: true
      type: string
    - in: header
      maxLength: 128
      minLength: 16
      name: X-Semaphore-Event-ID
      required: true
      type: string
    - description: Canonical Unix seconds within five minutes of server UTC time.
      in: header
      name: X-Semaphore-Timestamp
      required: true
      type: string
    - in: header
      name: X-Semaphore-Key-ID
      pattern: ^swhkid_[-_A-Za-z0-9]+$
      required: true
      type: string
    - in: header
      name: X-Semaphore-Signature
      pattern: ^v1=[0-9a-f]{64}$
      required: true
      type: string
    - in: body
      name: payload
      required: true
      schema:
        $ref: '#/definitions/WorkflowTriggerInvocationInput'
responses:
    "201":
        description: Event claimed durably and workflow start recorded
        schema:
            $ref: '#/definitions/WorkflowTriggerFireResult'
    "401":
        description: Authentication, signature, key, timestamp, trigger state, or authorization rejected without detail
    "409":
        description: Event ID was already claimed; no second workflow is started
    "413":
        description: Body exceeds 256 KiB
security: []
summary: Start a workflow from an authenticated, fresh, replay-protected webhook
tags:
    - signed-webhook
```

<a id="endpoint-150"></a>

## `/api/ws`

### GET

```yaml
responses:
    "200":
        description: OK
    "401":
        description: not authenticated
schemes:
    - ws
    - wss
summary: Websocket handler
```

<a id="endpoint-runtime-secrets"></a>

## `/api/capabilities/runtime-secrets`

### GET

```yaml
tags:
  - global-credential
summary: Read configured runtime-secrets lifecycle state
description: Returns configured lifecycle metadata only; secret values and effective expiry state are excluded.
responses:
  "200":
    description: Configured runtime-secrets lifecycle state
    schema:
      $ref: '#/definitions/RuntimeSecretsCapabilityConfiguration'
  "403":
    description: Administrator permission required
  "500":
    description: Runtime-secrets configuration could not be read
```
