<a id="api-data-models"></a>

[Endpoint reference](API-Endpoints) · [API guide](API-Guide)

Required fields, types, enums, defaults and examples are preserved below as YAML schemas inside Markdown.
A `#/definitions/Name` reference identifies the model named `Name` in this file.

## Contents

- [RuntimeSecretsCapabilityConfiguration](#runtime-secrets-configuration)
- [APIToken](#model-1)
- [AcceptInviteRequest](#model-2)
- [AccessKey](#model-3)
- [AccessKeyRequest](#model-4)
- [AnsibleTaskParams](#model-5)
- [App](#model-6)
- [AuditWebhookConfiguration](#model-7)
- [AuditWebhookConfigurationInput](#model-8)
- [AuditWebhookDelivery](#model-9)
- [AuditWebhookDeliveryAttempt](#model-10)
- [AuditWebhookSigningSecret](#model-11)
- [ClusterTaskRecord](#model-12)
- [Environment](#model-13)
- [EnvironmentRequest](#model-14)
- [EnvironmentSecret](#model-15)
- [EnvironmentSecretRequest](#model-16)
- [Event](#model-17)
- [ExecutionPreflightPlan](#model-18)
- [ExecutionPreflightStale](#model-19)
- [GeneratedSSHKeyCreateRequest](#model-20)
- [GeneratedSSHKeyMetadata](#model-21)
- [GeneratedSSHKeyResponse](#model-22)
- [GeneratedSSHKeyRotateRequest](#model-23)
- [GlobalCredentialCreateRequest](#model-24)
- [GlobalCredentialDetail](#model-25)
- [GlobalCredentialEnabledRequest](#model-26)
- [GlobalCredentialExternalReference](#model-27)
- [GlobalCredentialGrant](#model-28)
- [GlobalCredentialGrantInput](#model-29)
- [GlobalCredentialGrantProject](#model-30)
- [GlobalCredentialGrantUpdateRequest](#model-31)
- [GlobalCredentialImpact](#model-32)
- [GlobalCredentialMaterialInput](#model-33)
- [GlobalCredentialMetadataUpdateRequest](#model-34)
- [GlobalCredentialResolutionSnapshot](#model-35)
- [GlobalCredentialRevisionRequest](#model-36)
- [GlobalCredentialRotateRequest](#model-37)
- [GlobalCredentialSummary](#model-38)
- [GlobalCredentialUsage](#model-39)
- [GrantedCredential](#model-40)
- [InfoType](#model-41)
- [Integration](#model-42)
- [IntegrationAlias](#model-43)
- [IntegrationExtractValue](#model-44)
- [IntegrationExtractValueRequest](#model-45)
- [IntegrationMatcher](#model-46)
- [IntegrationMatcherRequest](#model-47)
- [IntegrationRequest](#model-48)
- [Inventory](#model-49)
- [InventoryRequest](#model-50)
- [Login](#model-51)
- [LoginMetadata](#model-52)
- [Option](#model-53)
- [PolicyGuardrailDiff](#model-54)
- [PolicyGuardrailDraft](#model-55)
- [PolicyGuardrailDraftRequest](#model-56)
- [PolicyGuardrailEvaluation](#model-57)
- [PolicyGuardrailEvaluationInput](#model-58)
- [PolicyGuardrailEvaluationRecord](#model-59)
- [PolicyGuardrailFixtureRequest](#model-60)
- [PolicyGuardrailImpact](#model-61)
- [PolicyGuardrailImpactRequest](#model-62)
- [PolicyGuardrailPublishRequest](#model-63)
- [PolicyGuardrailRevision](#model-64)
- [PolicyGuardrailRollbackRequest](#model-65)
- [PolicyGuardrailSourceRequest](#model-66)
- [PolicyGuardrailState](#model-67)
- [PolicyGuardrailValidation](#model-68)
- [Pong](#model-69)
- [Project](#model-70)
- [ProjectBackup](#model-71)
- [ProjectInvite](#model-72)
- [ProjectInviteRequest](#model-73)
- [ProjectRequest](#model-74)
- [ProjectUser](#model-75)
- [Repository](#model-76)
- [RepositoryRequest](#model-77)
- [Runner](#model-78)
- [RunnerActive](#model-79)
- [RunnerAttempt](#model-80)
- [RunnerRegistrationToken](#model-81)
- [RunnerRequest](#model-82)
- [RunnerTag](#model-83)
- [RunnerWithToken](#model-84)
- [Schedule](#model-85)
- [ScheduleRequest](#model-86)
- [Task](#model-87)
- [TaskOutput](#model-88)
- [TaskPrams](#model-89)
- [TaskSSHKeyBinding](#model-90)
- [TaskSSHKeyBindings](#model-91)
- [TaskSummary](#model-92)
- [TaskSummaryError](#model-93)
- [TaskSummaryErrorPage](#model-94)
- [TaskSummaryHost](#model-95)
- [TaskSummaryHostPage](#model-96)
- [TaskSummaryStage](#model-97)
- [TaskSummaryStagePage](#model-98)
- [Template](#model-99)
- [TemplateRequest](#model-100)
- [TemplateSurveyVar](#model-101)
- [TemplateSurveyVarValue](#model-102)
- [TemplateVault](#model-103)
- [TerraformTaskParams](#model-104)
- [User](#model-105)
- [UserPutRequest](#model-106)
- [UserRequest](#model-107)
- [View](#model-108)
- [ViewRequest](#model-109)
- [WebhookSigningStatus](#model-110)
- [WorkflowApproval](#model-111)
- [WorkflowApprovalResolveRequest](#model-112)
- [WorkflowArtifactRetentionPolicy](#model-113)
- [WorkflowArtifactRetentionSnapshot](#model-114)
- [WorkflowArtifactRetentionState](#model-115)
- [WorkflowArtifactRetentionUpdate](#model-116)
- [WorkflowEdge](#model-117)
- [WorkflowFileArtifact](#model-118)
- [WorkflowFileArtifactAccessPolicy](#model-119)
- [WorkflowFileArtifactCredentialProvenance](#model-120)
- [WorkflowFileArtifactUpload](#model-121)
- [WorkflowNode](#model-122)
- [WorkflowNodeRunStatus](#model-123)
- [WorkflowRun](#model-124)
- [WorkflowRunDefinition](#model-125)
- [WorkflowRunDefinitionEdge](#model-126)
- [WorkflowRunDefinitionNode](#model-127)
- [WorkflowRunDetails](#model-128)
- [WorkflowRunNode](#model-129)
- [WorkflowRunTask](#model-130)
- [WorkflowRunTemplate](#model-131)
- [WorkflowTemplate](#model-132)
- [WorkflowTrigger](#model-133)
- [WorkflowTriggerCredentialResult](#model-134)
- [WorkflowTriggerFireResult](#model-135)
- [WorkflowTriggerHistoryEntry](#model-136)
- [WorkflowTriggerInputMapping](#model-137)
- [WorkflowTriggerInvocationInput](#model-138)
- [WorkflowTriggerMutation](#model-139)
- [WorkflowTriggerRevisionRequest](#model-140)

<a id="model-1"></a>

## APIToken

```yaml
properties:
    created:
        type: string
    expired:
        type: boolean
    id:
        description: Credential returned in full only by POST. GET retains the legacy eight-character display prefix.
        type: string
    name:
        type: string
    token_ref:
        description: Stable non-secret token reference. Use this value to revoke the token with DELETE.
        type: string
    user_id:
        minimum: 1
        type: integer
type: object
```

<a id="model-2"></a>

## AcceptInviteRequest

```yaml
properties:
    token:
        description: The invitation token
        type: string
        x-example: a1b2c3d4e5f6...
required:
    - token
type: object
```

<a id="model-3"></a>

## AccessKey

```yaml
properties:
    generated_ssh_key:
        $ref: '#/definitions/GeneratedSSHKeyMetadata'
    id:
        type: integer
    name:
        example: Test
        type: string
    project_id:
        type: integer
    type:
        enum:
            - none
            - ssh
            - login_password
        type: string
type: object
```

<a id="model-4"></a>

## AccessKeyRequest

```yaml
properties:
    id:
        type: integer
    login_password:
        properties:
            login:
                example: username
                type: string
                x-example: username
            password:
                example: password
                type: string
                x-example: password
        type: object
    name:
        example: None
        type: string
        x-example: None
    override_secret:
        type: boolean
    project_id:
        minimum: 1
        type: integer
        x-example: 2
    ssh:
        properties:
            login:
                example: user
                type: string
                x-example: user
            passphrase:
                example: passphrase
                type: string
                x-example: passphrase
            private_key:
                example: private key
                type: string
                x-example: private key
        type: object
    type:
        enum:
            - none
            - ssh
            - login_password
        type: string
        x-example: none
type: object
```

<a id="model-5"></a>

## AnsibleTaskParams

```yaml
properties:
    debug:
        type: boolean
    diff:
        type: boolean
    dry_run:
        type: boolean
    limit:
        items:
            type: string
        type: array
    skip_galaxy_install:
        type: boolean
    skip_tags:
        items:
            type: string
        type: array
    tags:
        items:
            type: string
        type: array
type: object
```

<a id="model-6"></a>

## App

```yaml
type: object
```

<a id="model-7"></a>

## AuditWebhookConfiguration

```yaml
properties:
    credential_configured:
        type: boolean
    current_generation:
        type: integer
    current_key_id:
        type: string
    endpoint:
        format: uri
        type: string
    next_generation:
        type: integer
    next_key_id:
        type: string
    paused:
        type: boolean
    signing_revision:
        type: integer
    updated_at:
        format: date-time
        type: string
required:
    - endpoint
    - credential_configured
    - paused
    - signing_revision
type: object
```

<a id="model-8"></a>

## AuditWebhookConfigurationInput

```yaml
additionalProperties: false
properties:
    credential:
        description: Optional write-only legacy Bearer credential. Omit to preserve it or send an empty string to remove it.
        format: password
        maxLength: 4096
        type: string
    endpoint:
        description: Absolute HTTPS endpoint without embedded credentials or a fragment.
        format: uri
        type: string
required:
    - endpoint
type: object
```

<a id="model-9"></a>

## AuditWebhookDelivery

```yaml
properties:
    attempts:
        minimum: 0
        type: integer
    created_at:
        format: date-time
        type: string
    delivered_at:
        format: date-time
        type: string
    event_id:
        maxLength: 128
        minLength: 16
        type: string
    http_status:
        type: integer
    id:
        type: integer
    last_error:
        description: Bounded reason code; never a raw transport error or response body.
        type: string
    next_attempt:
        format: date-time
        type: string
    status:
        enum:
            - pending
            - delivering
            - retrying
            - succeeded
            - failed
        type: string
    updated_at:
        format: date-time
        type: string
required:
    - id
    - event_id
    - status
    - attempts
    - created_at
    - updated_at
type: object
```

<a id="model-10"></a>

## AuditWebhookDeliveryAttempt

```yaml
description: Redacted attempt metadata; payloads, credentials, signatures, headers, bodies, and raw errors are omitted.
properties:
    attempt:
        minimum: 1
        type: integer
    completed_at:
        format: date-time
        type: string
    created_at:
        format: date-time
        type: string
    delivery_id:
        type: integer
    event_id:
        maxLength: 128
        minLength: 16
        type: string
    http_status:
        type: integer
    id:
        type: integer
    key_id:
        pattern: ^swhkid_[-_A-Za-z0-9]+$
        type: string
    outcome:
        enum:
            - started
            - succeeded
            - retrying
            - failed
        type: string
    reason:
        enum:
            - network_error
            - timeout
            - http_4xx
            - http_5xx
            - invalid_response
            - no_key
            - signing_failure
            - configuration_error
            - delivery_failed
        type: string
    signed_at:
        format: date-time
        type: string
required:
    - id
    - delivery_id
    - event_id
    - attempt
    - key_id
    - signed_at
    - outcome
    - created_at
type: object
```

<a id="model-11"></a>

## AuditWebhookSigningSecret

```yaml
description: One-time response. The secret is never returned by status or history reads.
properties:
    current_generation:
        type: integer
    current_key_id:
        type: string
    next_generation:
        type: integer
    next_key_id:
        type: string
    secret:
        format: password
        pattern: ^swhsec_[-_A-Za-z0-9]+$
        type: string
    signing_revision:
        type: integer
required:
    - secret
    - signing_revision
type: object
```

<a id="model-12"></a>

## ClusterTaskRecord

```yaml
properties:
    alias:
        type: string
    node_id:
        description: owning node, empty if unknown
        type: string
    project_id:
        type: integer
    runner_id:
        type: integer
    status:
        type: string
    task_id:
        type: integer
    template_id:
        type: integer
    username:
        type: string
type: object
```

<a id="model-13"></a>

## Environment

```yaml
properties:
    env:
        example: '{}'
        type: string
    id:
        minimum: 1
        type: integer
    json:
        example: '{}'
        type: string
    name:
        example: Test
        type: string
    password:
        type: string
    project_id:
        minimum: 1
        type: integer
    secrets:
        items:
            $ref: '#/definitions/EnvironmentSecret'
        type: array
type: object
```

<a id="model-14"></a>

## EnvironmentRequest

```yaml
properties:
    env:
        example: '{}'
        type: string
    id:
        example: 1
        type: integer
    json:
        example: '{}'
        type: string
    name:
        example: Test
        type: string
    password:
        type: string
    project_id:
        minimum: 1
        type: integer
    secrets:
        items:
            $ref: '#/definitions/EnvironmentSecretRequest'
        type: array
type: object
```

<a id="model-15"></a>

## EnvironmentSecret

```yaml
properties:
    id:
        type: integer
    name:
        type: string
    type:
        enum:
            - env
            - var
        type: string
type: object
```

<a id="model-16"></a>

## EnvironmentSecretRequest

```yaml
properties:
    id:
        type: integer
    name:
        example: Test
        type: string
    operation:
        enum:
            - create
            - update
            - delete
        type: string
    secret:
        type: string
    type:
        enum:
            - env
            - var
        type: string
type: object
```

<a id="model-17"></a>

## Event

```yaml
properties:
    description:
        type: string
    object_id:
        type: integer
        x-nullable: true
    object_type:
        type: string
    project_id:
        type: integer
        x-nullable: true
    user_id:
        type: integer
        x-nullable: true
type: object
```

<a id="model-18"></a>

## ExecutionPreflightPlan

```yaml
properties:
    actor_id:
        type: integer
    commands:
        description: Value-free command shapes; argument and input values are omitted.
        items:
            type: object
        maxItems: 128
        type: array
    contract_version:
        enum:
            - 1
        type: integer
    definition:
        properties:
            fingerprint:
                type: string
            id:
                type: integer
            kind:
                type: string
            name:
                type: string
            revision:
                type: string
        type: object
    expires_at:
        format: date-time
        type: string
    findings:
        items:
            properties:
                code:
                    type: string
                message:
                    type: string
                severity:
                    enum:
                        - info
                        - warning
                        - denial
                    type: string
            type: object
        maxItems: 128
        type: array
    fingerprint:
        type: string
    inputs:
        items:
            properties:
                name:
                    type: string
                present:
                    type: boolean
                sensitive:
                    type: boolean
                source:
                    type: string
                type:
                    type: string
            type: object
        maxItems: 128
        type: array
    intent:
        enum:
            - task
            - workflow
        type: string
    placements:
        description: Provisional runner selections with at most 100 redacted candidates each.
        items:
            type: object
        maxItems: 128
        type: array
    project_id:
        type: integer
    references:
        items:
            properties:
                binding_target:
                    type: string
                id:
                    type: integer
                kind:
                    type: string
                name:
                    type: string
                reason:
                    type: string
                visible:
                    type: boolean
            type: object
        maxItems: 256
        type: array
    review_token:
        description: Opaque short-lived review binding; it is not execution authority.
        type: string
    template_id:
        type: integer
    workflow_id:
        type: integer
required:
    - contract_version
    - intent
    - project_id
    - actor_id
    - definition
    - fingerprint
    - expires_at
type: object
```

<a id="model-19"></a>

## ExecutionPreflightStale

```yaml
properties:
    changes:
        items:
            type: string
        maxItems: 16
        type: array
    code:
        enum:
            - stale_execution_preflight
            - execution_preflight_denied
        type: string
    preflight:
        $ref: '#/definitions/ExecutionPreflightPlan'
type: object
```

<a id="model-20"></a>

## GeneratedSSHKeyCreateRequest

```yaml
additionalProperties: false
properties:
    algorithm:
        default: ed25519
        enum:
            - ed25519
            - rsa-3072
        type: string
    login:
        type: string
    name:
        type: string
required:
    - name
type: object
```

<a id="model-21"></a>

## GeneratedSSHKeyMetadata

```yaml
properties:
    algorithm:
        enum:
            - ed25519
            - rsa-3072
        type: string
    fingerprint:
        description: OpenSSH SHA-256 public-key fingerprint.
        type: string
    public_key:
        description: Public key in authorized_keys-compatible OpenSSH format.
        type: string
required:
    - public_key
    - fingerprint
    - algorithm
type: object
```

<a id="model-22"></a>

## GeneratedSSHKeyResponse

```yaml
properties:
    algorithm:
        enum:
            - ed25519
            - rsa-3072
        type: string
    fingerprint:
        description: OpenSSH SHA-256 public-key fingerprint.
        type: string
    key:
        $ref: '#/definitions/AccessKey'
    public_key:
        description: Public key in authorized_keys-compatible OpenSSH format.
        type: string
required:
    - key
    - public_key
    - fingerprint
    - algorithm
type: object
```

<a id="model-23"></a>

## GeneratedSSHKeyRotateRequest

```yaml
additionalProperties: false
properties:
    algorithm:
        default: ed25519
        enum:
            - ed25519
            - rsa-3072
        type: string
    confirm_rotation:
        enum:
            - true
        type: boolean
required:
    - confirm_rotation
type: object
```

<a id="model-24"></a>

## GlobalCredentialCreateRequest

```yaml
additionalProperties: false
properties:
    display_name:
        maxLength: 128
        minLength: 1
        type: string
    material:
        $ref: '#/definitions/GlobalCredentialMaterialInput'
    type:
        enum:
            - string
        type: string
required:
    - type
    - display_name
    - material
type: object
```

<a id="model-25"></a>

## GlobalCredentialDetail

```yaml
allOf:
    - $ref: '#/definitions/GlobalCredentialSummary'
    - properties:
        created:
            format: date-time
            type: string
        external_reference:
            $ref: '#/definitions/GlobalCredentialExternalReference'
        owner_user_id:
            type: integer
        updated:
            format: date-time
            type: string
      required:
        - owner_user_id
        - created
        - updated
      type: object
```

<a id="model-26"></a>

## GlobalCredentialEnabledRequest

```yaml
additionalProperties: false
properties:
    enabled:
        type: boolean
    revision:
        minimum: 1
        type: integer
required:
    - revision
    - enabled
type: object
```

<a id="model-27"></a>

## GlobalCredentialExternalReference

```yaml
additionalProperties: false
description: Value-free Vault or OpenBao reference. The server stores but does not resolve it in this API layer.
properties:
    field:
        maxLength: 128
        type: string
    mount:
        maxLength: 128
        type: string
    path:
        maxLength: 512
        type: string
    provider:
        enum:
            - vault
            - openbao
        type: string
    provider_id:
        maxLength: 64
        type: string
    version:
        minimum: 1
        type: integer
required:
    - provider
    - provider_id
    - mount
    - path
    - version
    - field
type: object
```

<a id="model-28"></a>

## GlobalCredentialGrant

```yaml
properties:
    created:
        format: date-time
        type: string
    credential_id:
        type: integer
    expires_at:
        format: date-time
        type: string
    id:
        type: integer
    operations:
        enum:
            - 1
            - 2
            - 3
        type: integer
    project_id:
        type: integer
    revision:
        type: integer
    status:
        enum:
            - active
            - revoked
        type: string
    updated:
        format: date-time
        type: string
required:
    - id
    - credential_id
    - project_id
    - operations
    - status
    - revision
    - created
    - updated
type: object
```

<a id="model-29"></a>

## GlobalCredentialGrantInput

```yaml
additionalProperties: false
properties:
    expires_at:
        format: date-time
        type: string
    operations:
        description: Bit mask containing reference (1), consume (2), or both (3).
        enum:
            - 1
            - 2
            - 3
        type: integer
    project_id:
        minimum: 1
        type: integer
required:
    - project_id
    - operations
type: object
```

<a id="model-30"></a>

## GlobalCredentialGrantProject

```yaml
description: Bounded global grant target selector.
properties:
    id:
        type: integer
    name:
        type: string
required:
    - id
    - name
type: object
```

<a id="model-31"></a>

## GlobalCredentialGrantUpdateRequest

```yaml
allOf:
    - $ref: '#/definitions/GlobalCredentialGrantInput'
    - properties:
        revision:
            minimum: 1
            type: integer
      required:
        - revision
      type: object
```

<a id="model-32"></a>

## GlobalCredentialImpact

```yaml
description: Value-free transition preview for rotation, grant, disable, and deletion decisions.
properties:
    active_grant_count:
        type: integer
    credential_id:
        type: integer
    last_used_at:
        format: date-time
        type: string
    project_count:
        type: integer
    usage_count:
        type: integer
required:
    - credential_id
    - usage_count
    - project_count
    - active_grant_count
type: object
```

<a id="model-33"></a>

## GlobalCredentialMaterialInput

```yaml
additionalProperties: false
description: Write-only material. Supply exactly one of string_value or external_reference. No response returns this object.
properties:
    external_reference:
        $ref: '#/definitions/GlobalCredentialExternalReference'
    string_value:
        format: password
        maxLength: 4096
        minLength: 1
        type: string
type: object
```

<a id="model-34"></a>

## GlobalCredentialMetadataUpdateRequest

```yaml
additionalProperties: false
properties:
    display_name:
        maxLength: 128
        minLength: 1
        type: string
    revision:
        minimum: 1
        type: integer
required:
    - revision
    - display_name
type: object
```

<a id="model-35"></a>

## GlobalCredentialResolutionSnapshot

```yaml
description: Value-free provenance for one execution-time credential resolution attempt.
properties:
    actor_id:
        description: Zero identifies an actorless task that was denied before dispatch.
        type: integer
    credential_id:
        type: integer
    credential_version:
        type: integer
    dispatch_generation:
        minimum: 0
        type: integer
    grant_id:
        type: integer
    occurred_at:
        format: date-time
        type: string
    outcome:
        enum:
            - allowed
            - denied
            - failure
        type: string
    project_id:
        type: integer
    provider_version:
        type: integer
    reason:
        enum:
            - allowed
            - actor_required
            - task_permission_denied
            - consume_permission_denied
            - capability_unavailable
            - credential_unavailable
            - grant_unavailable
            - provider_unavailable
            - audit_unavailable
            - injection_failed
        type: string
    runner_id:
        type: integer
    target:
        maxLength: 64
        type: string
    task_id:
        type: integer
    version_fingerprint:
        pattern: ^[a-f0-9]{64}$
        type: string
required:
    - task_id
    - project_id
    - actor_id
    - dispatch_generation
    - target
    - credential_id
    - outcome
    - reason
    - occurred_at
type: object
```

<a id="model-36"></a>

## GlobalCredentialRevisionRequest

```yaml
additionalProperties: false
properties:
    revision:
        minimum: 1
        type: integer
required:
    - revision
type: object
```

<a id="model-37"></a>

## GlobalCredentialRotateRequest

```yaml
additionalProperties: false
properties:
    material:
        $ref: '#/definitions/GlobalCredentialMaterialInput'
    revision:
        minimum: 1
        type: integer
required:
    - revision
    - material
type: object
```

<a id="model-38"></a>

## GlobalCredentialSummary

```yaml
description: Least-privilege global view. Material, owner, provider coordinates, and timestamps are omitted.
properties:
    current_version:
        minimum: 1
        type: integer
    display_name:
        type: string
    enabled:
        type: boolean
    fingerprint:
        description: Random opaque per-version identifier, never a content hash.
        pattern: ^[a-f0-9]{64}$
        type: string
    id:
        type: integer
    material_kind:
        enum:
            - local_encrypted
            - external_reference
        type: string
    revision:
        minimum: 1
        type: integer
    type:
        enum:
            - string
        type: string
required:
    - id
    - type
    - display_name
    - enabled
    - revision
    - current_version
    - fingerprint
    - material_kind
type: object
```

<a id="model-39"></a>

## GlobalCredentialUsage

```yaml
properties:
    id:
        type: integer
    snapshot:
        $ref: '#/definitions/GlobalCredentialResolutionSnapshot'
required:
    - id
    - snapshot
type: object
```

<a id="model-40"></a>

## GrantedCredential

```yaml
description: Project-scoped value-free metadata. Owner, fingerprint, storage coordinates, and material are omitted.
properties:
    credential_id:
        type: integer
    display_name:
        type: string
    expires_at:
        format: date-time
        type: string
    grant_id:
        type: integer
    grant_revision:
        type: integer
    operations:
        enum:
            - 1
            - 3
        type: integer
    type:
        enum:
            - string
        type: string
    version:
        type: integer
required:
    - credential_id
    - type
    - display_name
    - version
    - operations
    - grant_id
    - grant_revision
type: object
```

<a id="model-41"></a>

## InfoType

```yaml
properties:
    ansible:
        type: string
    auth_methods:
        type: object
    features:
        type: object
    git_client:
        type: string
    schedule_timezone:
        type: string
    use_remote_runner:
        type: boolean
    version:
        type: string
    web_host:
        type: string
type: object
```

<a id="model-42"></a>

## Integration

`auth_method` accepts `hmac` for SHA-256 and `hmac-sha512` for SHA-512 in addition to the other [integration authentication modes](Integrations#hmac-authentication).
SHA-512 requires `auth_secret_id` and a nonempty `auth_header`; the referenced login/password credential must resolve to a nonempty password before a delivery can start a task.

```yaml
properties:
    auth_header:
        type: string
    auth_method:
        example: none
        type: string
    auth_secret_id:
        type: integer
        x-nullable: true
    id:
        type: integer
    name:
        example: deploy
        type: string
    project_id:
        minimum: 1
        type: integer
    searchable:
        type: boolean
    task_params:
        $ref: '#/definitions/TaskPrams'
    template_id:
        minimum: 1
        type: integer
type: object
```

<a id="model-43"></a>

## IntegrationAlias

```yaml
properties:
    id:
        type: integer
    url:
        type: string
type: object
```

<a id="model-44"></a>

## IntegrationExtractValue

```yaml
properties:
    body_data_type:
        enum:
            - json
            - xml
            - string
        type: string
    id:
        type: integer
    integration_id:
        type: integer
    key:
        example: key
        type: string
    name:
        example: extract this value
        type: string
    value_source:
        enum:
            - body
            - header
        type: string
    variable:
        example: variable
        type: string
    variable_type:
        enum:
            - environment
            - task
        type: string
type: object
```

<a id="model-45"></a>

## IntegrationExtractValueRequest

```yaml
properties:
    body_data_type:
        enum:
            - json
            - xml
            - string
        type: string
    key:
        example: key
        type: string
    name:
        example: deploy
        type: string
    value_source:
        enum:
            - body
            - header
        type: string
    variable:
        example: variable
        type: string
    variable_type:
        enum:
            - environment
            - task
        type: string
type: object
```

<a id="model-46"></a>

## IntegrationMatcher

```yaml
properties:
    body_data_type:
        enum:
            - json
            - xml
            - string
        type: string
    id:
        type: integer
    integration_id:
        type: integer
    key:
        example: key
        type: string
    match_type:
        enum:
            - body
            - header
        type: string
    method:
        enum:
            - equals
            - unequals
            - contains
        type: string
    name:
        example: deploy
        type: string
    value:
        example: value
        type: string
type: object
```

<a id="model-47"></a>

## IntegrationMatcherRequest

```yaml
properties:
    body_data_type:
        enum:
            - json
            - xml
            - string
        type: string
    key:
        example: key
        type: string
    match_type:
        enum:
            - body
            - header
        type: string
    method:
        enum:
            - equals
            - unequals
            - contains
        type: string
    name:
        example: deploy
        type: string
    value:
        example: value
        type: string
type: object
```

<a id="model-48"></a>

## IntegrationRequest

```yaml
properties:
    auth_header:
        type: string
    auth_method:
        example: none
        type: string
    auth_secret_id:
        type: integer
        x-nullable: true
    id:
        type: integer
    name:
        example: deploy
        type: string
    project_id:
        type: integer
    searchable:
        type: boolean
    task_params:
        $ref: '#/definitions/TaskPrams'
    template_id:
        type: integer
type: object
```

<a id="model-49"></a>

## Inventory

```yaml
properties:
    become_key_id:
        type: integer
    id:
        type: integer
    inventory:
        type: string
    name:
        example: Test
        type: string
    project_id:
        type: integer
    repository_id:
        description: Repository holding the inventory file; null for other inventory types.
        type: integer
        x-nullable: true
    template_id:
        type: integer
        x-nullable: true
    ssh_key_id:
        type: integer
    type:
        enum:
            - static
            - static-yaml
            - file
            - terraform-workspace
            - tofu-workspace
            - terragrunt-workspace
        type: string
type: object
```

<a id="model-50"></a>

## InventoryRequest

```yaml
properties:
    become_key_id:
        minimum: 1
        type: integer
    id:
        type: integer
    inventory:
        type: string
    name:
        example: Test
        type: string
    project_id:
        minimum: 1
        type: integer
    repository_id:
        description: Repository holding a file inventory; discarded for other inventory types.
        minimum: 1
        type: integer
    ssh_key_id:
        minimum: 1
        type: integer
    type:
        enum:
            - static
            - static-yaml
            - file
            - terraform-workspace
            - tofu-workspace
            - terragrunt-workspace
        type: string
type: object
```

<a id="model-51"></a>

## Login

```yaml
properties:
    auth:
        description: Username/Email address
        type: string
        x-example: user@example.org
    password:
        description: Password
        format: password
        type: string
type: object
```

<a id="model-52"></a>

## LoginMetadata

```yaml
properties:
    oidc_providers:
        description: List of OIDC providers
        items:
            properties:
                id:
                    description: ID of the provider, used in the login URL
                    type: string
                    x-example: mysso
                name:
                    description: Text to show on the login button
                    type: string
                    x-example: Sign in with MySSO
            type: object
        type: array
type: object
```

<a id="model-53"></a>

## Option

```yaml
properties:
    key:
        example: nav.unpinnedItems
        type: string
    value:
        example: '["dashboard","history"]'
        type: string
type: object
```

<a id="model-54"></a>

## PolicyGuardrailDiff

```yaml
properties:
    added:
        items:
            type: string
        type: array
    changed:
        items:
            type: string
        type: array
    from_revision:
        minimum: 1
        type: integer
    removed:
        items:
            type: string
        type: array
    to_revision:
        minimum: 1
        type: integer
required:
    - from_revision
    - to_revision
    - added
    - removed
    - changed
type: object
```

<a id="model-55"></a>

## PolicyGuardrailDraft

```yaml
properties:
    active_revision:
        minimum: 1
        type: integer
    created:
        format: date-time
        type: string
    project_id:
        minimum: 1
        type: integer
    revision:
        minimum: 1
        type: integer
    scope:
        enum:
            - global
            - project
        type: string
    source_yaml:
        maxLength: 65536
        type: string
    updated:
        format: date-time
        type: string
    updated_by:
        minimum: 1
        type: integer
required:
    - scope
    - source_yaml
    - revision
    - updated_by
    - created
    - updated
type: object
```

<a id="model-56"></a>

## PolicyGuardrailDraftRequest

```yaml
additionalProperties: false
properties:
    expected_revision:
        minimum: 1
        type: integer
    source_yaml:
        maxLength: 65536
        type: string
required:
    - source_yaml
    - expected_revision
type: object
```

<a id="model-57"></a>

## PolicyGuardrailEvaluation

```yaml
properties:
    allowed:
        type: boolean
    evaluated_at:
        format: date-time
        type: string
    findings:
        items:
            properties:
                effect:
                    enum:
                        - allow
                        - warn
                        - deny
                    type: string
                message:
                    type: string
                node_id:
                    minimum: 1
                    type: integer
                remediation_url:
                    format: uri
                    type: string
                revision:
                    minimum: 1
                    type: integer
                rule_id:
                    type: string
                scope:
                    enum:
                        - global
                        - project
                    type: string
                severity:
                    enum:
                        - info
                        - low
                        - medium
                        - high
                        - critical
                    type: string
            type: object
        maxItems: 64
        type: array
    input_fingerprint:
        type: string
    revisions:
        items:
            properties:
                fingerprint:
                    type: string
                project_id:
                    minimum: 1
                    type: integer
                revision:
                    minimum: 1
                    type: integer
                scope:
                    enum:
                        - global
                        - project
                    type: string
            type: object
        maxItems: 2
        type: array
required:
    - revisions
    - findings
    - allowed
    - input_fingerprint
    - evaluated_at
type: object
```

<a id="model-58"></a>

## PolicyGuardrailEvaluationInput

```yaml
additionalProperties: false
properties:
    credentials:
        items:
            properties:
                binding_target:
                    type: string
                id:
                    minimum: 1
                    type: integer
                scope:
                    type: string
            required:
                - id
                - scope
                - binding_target
            type: object
        maxItems: 256
        type: array
    environment_ids:
        items:
            minimum: 1
            type: integer
        maxItems: 256
        type: array
    evaluated_at:
        format: date-time
        type: string
    executor:
        description: Executor and image-reference metadata without credentials or mutable values.
        type: object
    intent:
        enum:
            - task
            - workflow
        type: string
    inventory:
        description: Value-free inventory identity and shape metadata.
        type: object
    project_id:
        minimum: 1
        type: integer
    runner:
        description: Value-free requested and provisional runner placement metadata.
        type: object
    template:
        description: Value-free task template identity and shape metadata.
        type: object
    workflow:
        description: Value-free workflow, revision, node, and trigger metadata.
        type: object
required:
    - project_id
    - intent
    - evaluated_at
    - environment_ids
    - runner
    - executor
    - credentials
type: object
```

<a id="model-59"></a>

## PolicyGuardrailEvaluationRecord

```yaml
properties:
    created:
        format: date-time
        type: string
    decision:
        enum:
            - allow
            - deny
        type: string
    evaluated_at:
        format: date-time
        type: string
    id:
        minimum: 1
        type: integer
    input_fingerprint:
        type: string
    intent:
        enum:
            - task
            - workflow
        type: string
    project_id:
        minimum: 1
        type: integer
    source:
        type: string
    task_id:
        minimum: 1
        type: integer
    template_id:
        minimum: 1
        type: integer
    workflow_run_id:
        minimum: 1
        type: integer
    workflow_run_node_id:
        minimum: 1
        type: integer
    workflow_template_id:
        minimum: 1
        type: integer
required:
    - id
    - project_id
    - intent
    - source
    - input_fingerprint
    - decision
    - evaluated_at
    - created
type: object
```

<a id="model-60"></a>

## PolicyGuardrailFixtureRequest

```yaml
additionalProperties: false
properties:
    input:
        $ref: '#/definitions/PolicyGuardrailEvaluationInput'
    source_yaml:
        maxLength: 65536
        type: string
required:
    - input
type: object
```

<a id="model-61"></a>

## PolicyGuardrailImpact

```yaml
properties:
    allowed:
        minimum: 0
        type: integer
    denied:
        minimum: 0
        type: integer
    evaluations:
        items:
            $ref: '#/definitions/PolicyGuardrailEvaluation'
        maxItems: 100
        type: array
required:
    - evaluations
    - allowed
    - denied
type: object
```

<a id="model-62"></a>

## PolicyGuardrailImpactRequest

```yaml
additionalProperties: false
properties:
    inputs:
        items:
            $ref: '#/definitions/PolicyGuardrailEvaluationInput'
        maxItems: 100
        minItems: 1
        type: array
required:
    - inputs
type: object
```

<a id="model-63"></a>

## PolicyGuardrailPublishRequest

```yaml
additionalProperties: false
properties:
    expected_draft_revision:
        minimum: 1
        type: integer
required:
    - expected_draft_revision
type: object
```

<a id="model-64"></a>

## PolicyGuardrailRevision

```yaml
properties:
    compiler_version:
        minimum: 1
        type: integer
    created:
        format: date-time
        type: string
    fingerprint:
        pattern: ^sha256:[a-f0-9]{64}$
        type: string
    id:
        minimum: 1
        type: integer
    parent_revision:
        minimum: 1
        type: integer
    project_id:
        minimum: 1
        type: integer
    published_by:
        minimum: 1
        type: integer
    revision:
        minimum: 1
        type: integer
    rollback_of_revision:
        minimum: 1
        type: integer
    rollback_reason:
        maxLength: 512
        type: string
    scope:
        enum:
            - global
            - project
        type: string
    source_yaml:
        maxLength: 65536
        type: string
required:
    - id
    - scope
    - revision
    - source_yaml
    - fingerprint
    - compiler_version
    - published_by
    - created
type: object
```

<a id="model-65"></a>

## PolicyGuardrailRollbackRequest

```yaml
additionalProperties: false
properties:
    expected_draft_revision:
        minimum: 1
        type: integer
    reason:
        maxLength: 512
        minLength: 1
        type: string
    revision:
        minimum: 1
        type: integer
required:
    - revision
    - expected_draft_revision
    - reason
type: object
```

<a id="model-66"></a>

## PolicyGuardrailSourceRequest

```yaml
additionalProperties: false
properties:
    source_yaml:
        maxLength: 65536
        type: string
required:
    - source_yaml
type: object
```

<a id="model-67"></a>

## PolicyGuardrailState

```yaml
properties:
    active:
        $ref: '#/definitions/PolicyGuardrailRevision'
    draft:
        $ref: '#/definitions/PolicyGuardrailDraft'
required:
    - draft
type: object
```

<a id="model-68"></a>

## PolicyGuardrailValidation

```yaml
properties:
    fingerprint:
        pattern: ^sha256:[a-f0-9]{64}$
        type: string
    issues:
        items:
            properties:
                code:
                    type: string
                message:
                    type: string
                path:
                    type: string
            type: object
        type: array
    rule_count:
        maximum: 32
        minimum: 0
        type: integer
    valid:
        type: boolean
required:
    - valid
    - rule_count
    - issues
type: object
```

<a id="model-69"></a>

## Pong

```yaml
type: string
x-example: pong
```

<a id="model-70"></a>

## Project

```yaml
properties:
    alert:
        type: boolean
    alert_chat:
        example: Test
        type: string
        x-nullable: true
    always_ssh_keys:
        description: |
            Additional SSH key references and their exact hosts. On templates and tasks, null inherits the parent selection and an empty array explicitly replaces it. Project always_ssh_keys are added in either case. Task overrides are restricted to users who can manage project resources and rejected for cross-project execution. Key IDs must identify project-owned SSH credentials. The complete encoded selection is bounded to 64 KiB. New projects accept only null or empty lists; assign bindings after creating their SSH credentials. Host lists are optional below five distinct task-agent identities, counting Repository and Inventory keys; runtime host routing is required from five. Explicit host lists apply at every size. This configures client selection, not an enforcement boundary against task-controlled SSH clients.
        example: []
        items:
            $ref: '#/definitions/TaskSSHKeyBinding'
        maxItems: 64
        type: array
        x-nullable: true
    created:
        type: string
    default_ssh_keys:
        description: |
            Additional SSH key references and their exact hosts. On templates and tasks, null inherits the parent selection and an empty array explicitly replaces it. Project always_ssh_keys are added in either case. Task overrides are restricted to users who can manage project resources and rejected for cross-project execution. Key IDs must identify project-owned SSH credentials. The complete encoded selection is bounded to 64 KiB. New projects accept only null or empty lists; assign bindings after creating their SSH credentials. Host lists are optional below five distinct task-agent identities, counting Repository and Inventory keys; runtime host routing is required from five. Explicit host lists apply at every size. This configures client selection, not an enforcement boundary against task-controlled SSH clients.
        example: []
        items:
            $ref: '#/definitions/TaskSSHKeyBinding'
        maxItems: 64
        type: array
        x-nullable: true
    id:
        minimum: 1
        type: integer
    max_parallel_tasks:
        minimum: 0
        type: integer
    name:
        example: Test
        type: string
    type:
        type: string
type: object
```

<a id="model-71"></a>

## ProjectBackup

```yaml
example:
    environments:
        - env: null
          json: '{}'
          name: Empty
          password: null
    inventories:
        - become_key: None
          inventory: ""
          name: Build
          ssh_key: None
          type: static
        - become_key: None
          inventory: ""
          name: Dev
          ssh_key: None
          type: file
        - become_key: None
          inventory: ""
          name: Prod
          ssh_key: None
          type: file
    keys:
        - name: None
          type: none
        - name: Vault Password
          type: login_password
    meta:
        alert: true
        alert_chat: Test
        max_parallel_tasks: 0
        name: homelab
        type: null
    repositories:
        - git_branch: main
          git_url: https://git.example.com/team/automation.git
          name: Demo
          ssh_key: None
    templates:
        - allow_override_args_in_task: false
          app: ansible
          arguments: '[]'
          autorun: false
          build_template: null
          cron: '* * * * *'
          description: Build Job
          environment: Empty
          inventory: Build
          name: Build
          playbook: build.yml
          repository: Demo
          start_version: 1.0.0
          suppress_error_alerts: false
          suppress_success_alerts: false
          survey_vars: []
          type: build
          vault_key: null
          view: Build
          working_directory: .
    views:
        - position: 0
          title: Build
properties:
    environments:
        items:
            properties:
                env:
                    type: string
                json:
                    type: string
                name:
                    type: string
                password:
                    type: string
            type: object
        type: array
    inventories:
        items:
            properties:
                become_key:
                    type: string
                inventory:
                    type: string
                name:
                    type: string
                ssh_key:
                    type: string
                type:
                    enum:
                        - static
                        - static-yaml
                        - file
                    type: string
            type: object
        type: array
    keys:
        items:
            properties:
                name:
                    type: string
                type:
                    enum:
                        - ssh
                        - login_password
                        - none
                    type: string
            type: object
        type: array
    meta:
        properties:
            alert:
                type: boolean
            alert_chat:
                type: string
            max_parallel_tasks:
                minimum: 0
                type: integer
            name:
                type: string
            type:
                type: string
        type: object
    repositories:
        items:
            properties:
                git_branch:
                    type: string
                git_url:
                    type: string
                name:
                    type: string
                ssh_key:
                    type: string
            type: object
        type: array
    templates:
        items:
            properties:
                allow_override_args_in_task:
                    type: boolean
                allow_override_branch_in_task:
                    type: boolean
                app:
                    example: ansible
                    type: string
                arguments:
                    type: string
                autorun:
                    type: boolean
                build_template:
                    type: string
                cron:
                    type: string
                description:
                    type: string
                environment:
                    type: string
                inventory:
                    type: string
                name:
                    type: string
                playbook:
                    type: string
                repository:
                    type: string
                start_version:
                    type: string
                suppress_error_alerts:
                    type: boolean
                suppress_success_alerts:
                    type: boolean
                survey_vars:
                    type: string
                type:
                    type: string
                vault_key:
                    type: string
                view:
                    type: string
                working_directory:
                    description: Repository-relative working directory for Ansible commands. It is valid only for Ansible templates and must stay inside the repository.
                    type: string
                    x-nullable: true
            type: object
        type: array
    views:
        items:
            properties:
                name:
                    type: string
                position:
                    minimum: 0
                    type: integer
            type: object
        type: array
type: object
```

<a id="model-72"></a>

## ProjectInvite

```yaml
properties:
    accepted_at:
        description: When the invite was accepted (optional)
        format: date-time
        type: string
    created:
        description: When the invite was created
        format: date-time
        type: string
    email:
        description: Email address for email-based invites (optional)
        format: email
        type: string
    expires_at:
        description: When the invite expires (optional)
        format: date-time
        type: string
    id:
        minimum: 1
        type: integer
    inviter_user:
        $ref: '#/definitions/User'
        description: Details of the user who created the invite
    inviter_user_id:
        description: ID of the user who created the invite
        minimum: 1
        type: integer
    project_id:
        minimum: 1
        type: integer
    role:
        enum:
            - owner
            - manager
            - task_runner
            - guest
        example: manager
        type: string
    status:
        enum:
            - pending
            - accepted
            - declined
            - expired
        example: pending
        type: string
    user:
        $ref: '#/definitions/User'
        description: Details of the invited user (for user-based invites)
    user_id:
        description: User ID for user-based invites (optional)
        minimum: 1
        type: integer
type: object
```

<a id="model-73"></a>

## ProjectInviteRequest

```yaml
properties:
    email:
        description: Email address to invite (use either user_id or email, not both)
        format: email
        type: string
        x-example: user@example.com
    expires_at:
        description: When the invite should expire (optional, defaults to 7 days)
        format: date-time
        type: string
    role:
        enum:
            - owner
            - manager
            - task_runner
            - guest
        example: manager
        type: string
required:
    - role
type: object
```

<a id="model-74"></a>

## ProjectRequest

```yaml
properties:
    alert:
        type: boolean
    alert_chat:
        example: Test
        type: string
        x-nullable: true
    always_ssh_keys:
        description: |
            Additional SSH key references and their exact hosts. On templates and tasks, null inherits the parent selection and an empty array explicitly replaces it. Project always_ssh_keys are added in either case. Task overrides are restricted to users who can manage project resources and rejected for cross-project execution. Key IDs must identify project-owned SSH credentials. The complete encoded selection is bounded to 64 KiB. New projects accept only null or empty lists; assign bindings after creating their SSH credentials. Host lists are optional below five distinct task-agent identities, counting Repository and Inventory keys; runtime host routing is required from five. Explicit host lists apply at every size. This configures client selection, not an enforcement boundary against task-controlled SSH clients.
        example: []
        items:
            $ref: '#/definitions/TaskSSHKeyBinding'
        maxItems: 64
        type: array
        x-nullable: true
    default_ssh_keys:
        description: |
            Additional SSH key references and their exact hosts. On templates and tasks, null inherits the parent selection and an empty array explicitly replaces it. Project always_ssh_keys are added in either case. Task overrides are restricted to users who can manage project resources and rejected for cross-project execution. Key IDs must identify project-owned SSH credentials. The complete encoded selection is bounded to 64 KiB. New projects accept only null or empty lists; assign bindings after creating their SSH credentials. Host lists are optional below five distinct task-agent identities, counting Repository and Inventory keys; runtime host routing is required from five. Explicit host lists apply at every size. This configures client selection, not an enforcement boundary against task-controlled SSH clients.
        example: []
        items:
            $ref: '#/definitions/TaskSSHKeyBinding'
        maxItems: 64
        type: array
        x-nullable: true
    demo:
        description: Create Demo project resources?
        type: boolean
    max_parallel_tasks:
        minimum: 0
        type: integer
    name:
        example: Test
        type: string
    type:
        type: string
type: object
```

<a id="model-75"></a>

## ProjectUser

```yaml
properties:
    id:
        minimum: 1
        type: integer
    name:
        type: string
    role:
        enum:
            - owner
            - manager
            - task_runner
            - guest
        type: string
    username:
        type: string
type: object
```

<a id="model-76"></a>

## Repository

```yaml
properties:
    git_branch:
        example: master
        type: string
    git_url:
        example: git@example.com
        type: string
    id:
        type: integer
    monorepo:
        description: Share one Git checkout between templates; local filesystem paths normalize this option to false. Templates cannot override the shared repository branch or commit.
        type: boolean
    name:
        example: Test
        type: string
    project_id:
        type: integer
    ssh_key_id:
        type: integer
type: object
```

<a id="model-77"></a>

## RepositoryRequest

```yaml
properties:
    git_branch:
        example: master
        type: string
    git_url:
        example: git@example.com
        type: string
    id:
        type: integer
    monorepo:
        description: Share one Git checkout between templates; local filesystem paths normalize this option to false. Templates cannot override the shared repository branch or commit.
        type: boolean
    name:
        example: Test
        type: string
    project_id:
        type: integer
    ssh_key_id:
        type: integer
type: object
```

<a id="model-78"></a>

## Runner

```yaml
properties:
    active:
        type: boolean
    cleaning_requested:
        format: date-time
        type: string
        x-nullable: true
    executor_type:
        description: Runner-reported execution strategy used for image compatibility.
        enum:
            - local
            - docker
            - k8s
        type: string
    id:
        readOnly: true
        type: integer
    is_default:
        type: boolean
    max_parallel_tasks:
        type: integer
    name:
        type: string
    project_id:
        description: Owning project. Null for global runners.
        type: integer
        x-nullable: true
    registered:
        description: Whether the runner has been registered (has an auth token).
        type: boolean
    registration_kind:
        enum:
            - shared
            - one_time
        readOnly: true
        type: string
    registration_policy:
        description: Server-owned registration policy enforced for this runner.
        enum:
            - standard
            - secure
        type: string
    security_checked_at:
        format: date-time
        readOnly: true
        type: string
        x-nullable: true
    security_compliant:
        readOnly: true
        type: boolean
    security_protocol_version:
        readOnly: true
        type: integer
    security_reason:
        readOnly: true
        type: string
    security_remediation:
        readOnly: true
        type: string
    tags:
        items:
            type: string
        type: array
        x-nullable: true
    touched:
        description: Last time the runner contacted the server.
        format: date-time
        type: string
        x-nullable: true
    transport_trust:
        enum:
            - plaintext
            - insecure_skip_verify
            - system_ca
            - custom_ca
        readOnly: true
        type: string
    webhook:
        description: URL called by the runner to report task events.
        type: string
type: object
```

<a id="model-79"></a>

## RunnerActive

```yaml
properties:
    active:
        type: boolean
type: object
```

<a id="model-80"></a>

## RunnerAttempt

```yaml
properties:
    assigned_at:
        format: date-time
        type: string
    ended_at:
        format: date-time
        type: string
        x-nullable: true
    generation:
        type: integer
    id:
        type: integer
    match_mode:
        enum:
            - all
            - any
        type: string
    outcome:
        enum:
            - active
            - requeued
            - succeeded
            - failed
            - stopped
        type: string
    placement_reason:
        type: string
    project_id:
        type: integer
    reason:
        type: string
    requested_executor_image:
        type: string
    requested_tags:
        items:
            type: string
        type: array
    resolved_executor_image:
        type: string
    runner_id:
        type: integer
    runner_name:
        type: string
    task_id:
        type: integer
type: object
```

<a id="model-81"></a>

## RunnerRegistrationToken

```yaml
properties:
    project_id:
        description: Owning project. Null for global runners.
        type: integer
        x-nullable: true
    registration_token:
        description: One-time, short-lived token used to register the runner.
        type: string
    runner_id:
        readOnly: true
        type: integer
type: object
```

<a id="model-82"></a>

## RunnerRequest

```yaml
properties:
    active:
        type: boolean
    max_parallel_tasks:
        minimum: 0
        type: integer
        x-example: 1
    name:
        minLength: 1
        type: string
        x-example: Dredd runner
    project_id:
        description: Required for project runners and must match the URL project. Ignored for global runners.
        type: integer
    registered:
        description: |
            Defaults to true. When false, the runner is created with no credentials at all (no auth token and no registration token) and stays inactive. A one-time registration token must then be generated for it (see the registration-token endpoint) and used to register the runner. Useful for tools like Terraform that create the runner up front.
        type: boolean
    registration_policy:
        description: Named registration policy. Secure runners require one-time registration and verified TLS.
        enum:
            - standard
            - secure
        type: string
    tags:
        items:
            type: string
        type: array
    webhook:
        type: string
required:
    - name
type: object
```

<a id="model-83"></a>

## RunnerTag

```yaml
properties:
    number_of_runners:
        type: integer
    tag:
        type: string
type: object
```

<a id="model-84"></a>

## RunnerWithToken

```yaml
allOf:
    - $ref: '#/definitions/Runner'
    - properties:
        private_key:
            description: Generated private key, returned only when the server creates the key pair.
            type: string
        token:
            description: Token the runner uses to authenticate.
            type: string
      type: object
```

<a id="model-85"></a>

## Schedule

```yaml
properties:
    active:
        type: boolean
    cron_format:
        type: string
    effective_timezone:
        description: Effective IANA timezone after CRON_TZ, schedule, and global precedence.
        type: string
    id:
        type: integer
    name:
        type: string
    next_run:
        description: Backend-computed next occurrence in UTC.
        format: date-time
        type: string
        x-nullable: true
    project_id:
        type: integer
    run_at:
        format: date-time
        type: string
    task_params:
        $ref: '#/definitions/TaskPrams'
    template_id:
        type: integer
    timezone:
        description: Persisted IANA timezone, or null when the global fallback applies.
        maxLength: 128
        type: string
        x-nullable: true
    type:
        enum:
            - ""
            - run_at
        type: string
type: object
```

<a id="model-86"></a>

## ScheduleRequest

```yaml
properties:
    active:
        type: boolean
    cron_format:
        description: May start with CRON_TZ to override the schedule timezone.
        example: '* * * 1 *'
        type: string
        x-example: '* * * 1 *'
    id:
        type: integer
    name:
        type: string
    project_id:
        type: integer
    run_at:
        format: date-time
        type: string
    task_params:
        $ref: '#/definitions/TaskPrams'
    template_id:
        type: integer
    timezone:
        description: Optional IANA timezone; null uses the configured global timezone.
        maxLength: 128
        type: string
        x-nullable: true
    type:
        enum:
            - ""
            - run_at
        type: string
type: object
```

<a id="model-87"></a>

## Task

```yaml
properties:
    arguments:
        type: string
    assignment_generation:
        description: Monotonic remote-runner assignment generation
        type: integer
    environment:
        type: string
    git_branch:
        type: string
    id:
        example: 23
        type: integer
    inventory_id:
        type: integer
    limit:
        type: string
    message:
        type: string
    params:
        allOf:
            - $ref: '#/definitions/AnsibleTaskParams'
            - $ref: '#/definitions/TerraformTaskParams'
    playbook:
        type: string
    recovery_reason:
        description: Last deterministic runner-recovery decision
        type: string
    requested_executor_image:
        description: Normalized image requested from the template when the task was created
        type: string
    resolved_executor_image:
        description: Immutable credential-free image delivered to the selected runner
        type: string
    runner_assigned_at:
        format: date-time
        type: string
    secret:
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
    status:
        enum:
            - waiting
            - starting
            - waiting_confirmation
            - confirmed
            - rejected
            - running
            - stopping
            - stopped
            - blocked
            - success
            - error
        type: string
    template_id:
        type: integer
    workflow_node_id:
        description: Immutable workflow definition node represented by this task
        type: integer
    workflow_run_id:
        description: Workflow run that created this task
        type: integer
type: object
```

<a id="model-88"></a>

## TaskOutput

```yaml
properties:
    output:
        type: string
    task_id:
        example: 23
        type: integer
    time:
        format: date-time
        type: string
type: object
```

<a id="model-89"></a>

## TaskPrams

```yaml
properties:
    arguments:
        type: string
    environment:
        type: string
    git_branch:
        type: string
    message:
        type: string
    params:
        allOf:
            - $ref: '#/definitions/AnsibleTaskParams'
            - $ref: '#/definitions/TerraformTaskParams'
type: object
```

<a id="model-90"></a>

## TaskSSHKeyBinding

```yaml
properties:
    access_key_id:
        minimum: 1
        type: integer
    hosts:
        description: |
            Canonical lowercase DNS hostnames or IP literals, without URLs, ports, usernames, paths or wildcard patterns. Different keys cannot claim the same host in an effective selection.
        example:
            - github.com
            - gitlab.com
        items:
            type: string
        maxItems: 64
        minItems: 0
        type: array
        x-nullable: true
required:
    - access_key_id
type: object
```

<a id="model-91"></a>

## TaskSSHKeyBindings

```yaml
description: |
    Additional SSH key references and their exact hosts. On templates and tasks, null inherits the parent selection and an empty array explicitly replaces it. Project always_ssh_keys are added in either case. Task overrides are restricted to users who can manage project resources and rejected for cross-project execution. Key IDs must identify project-owned SSH credentials. The complete encoded selection is bounded to 64 KiB. New projects accept only null or empty lists; assign bindings after creating their SSH credentials. Host lists are optional below five distinct task-agent identities, counting Repository and Inventory keys; runtime host routing is required from five. Explicit host lists apply at every size. This configures client selection, not an enforcement boundary against task-controlled SSH clients.
example: []
items:
    $ref: '#/definitions/TaskSSHKeyBinding'
maxItems: 64
type: array
x-nullable: true
```

<a id="model-92"></a>

## TaskSummary

```yaml
description: Persisted, normalized Ansible result summary. Available in the enhanced edition.
properties:
    diagnostic:
        type: string
    ended_at:
        format: date-time
        type: string
        x-nullable: true
    event_count:
        type: integer
    expected_hosts:
        type: integer
    failed_hosts:
        type: integer
    ok_hosts:
        type: integer
    project_id:
        type: integer
    runner_result_version:
        description: Version of the runner event contract
        type: integer
    started_at:
        format: date-time
        type: string
        x-nullable: true
    state:
        enum:
            - collecting
            - complete
            - partial
            - empty
            - unsupported
        type: string
    task_id:
        type: integer
    task_status:
        type: string
    total_hosts:
        type: integer
    updated:
        format: date-time
        type: string
    version:
        description: Server-side summary schema version
        type: integer
required:
    - version
    - task_id
    - project_id
    - runner_result_version
    - state
    - task_status
    - expected_hosts
    - total_hosts
    - ok_hosts
    - failed_hosts
    - event_count
    - updated
type: object
```

<a id="model-93"></a>

## TaskSummaryError

```yaml
properties:
    error:
        description: Bounded error text with common secret-bearing values redacted
        type: string
    event_id:
        type: string
    host:
        type: string
    id:
        type: integer
    output_time:
        format: date-time
        type: string
        x-nullable: true
    stage:
        type: string
    status:
        enum:
            - failed
            - unreachable
        type: string
type: object
```

<a id="model-94"></a>

## TaskSummaryErrorPage

```yaml
properties:
    items:
        items:
            $ref: '#/definitions/TaskSummaryError'
        type: array
    next_cursor:
        type: integer
        x-nullable: true
required:
    - items
type: object
```

<a id="model-95"></a>

## TaskSummaryHost

```yaml
properties:
    changed:
        type: integer
    duration_ms:
        format: int64
        type: integer
    ended_at:
        format: date-time
        type: string
        x-nullable: true
    failed:
        type: integer
    host:
        type: string
    id:
        type: integer
    ignored:
        type: integer
    ok:
        type: integer
    rescued:
        type: integer
    skipped:
        type: integer
    started_at:
        format: date-time
        type: string
        x-nullable: true
    status:
        enum:
            - success
            - failed
        type: string
    unreachable:
        type: integer
type: object
```

<a id="model-96"></a>

## TaskSummaryHostPage

```yaml
properties:
    items:
        items:
            $ref: '#/definitions/TaskSummaryHost'
        type: array
    next_cursor:
        type: integer
        x-nullable: true
required:
    - items
type: object
```

<a id="model-97"></a>

## TaskSummaryStage

```yaml
properties:
    changed:
        type: integer
    duration_ms:
        format: int64
        type: integer
    ended_at:
        format: date-time
        type: string
        x-nullable: true
    failed:
        type: integer
    id:
        type: integer
    ignored:
        type: integer
    ok:
        type: integer
    rescued:
        type: integer
    skipped:
        type: integer
    stage:
        type: string
    stage_id:
        type: string
    started_at:
        format: date-time
        type: string
        x-nullable: true
    unreachable:
        type: integer
type: object
```

<a id="model-98"></a>

## TaskSummaryStagePage

```yaml
properties:
    items:
        items:
            $ref: '#/definitions/TaskSummaryStage'
        type: array
    next_cursor:
        type: integer
        x-nullable: true
required:
    - items
type: object
```

<a id="model-99"></a>

## Template

```yaml
properties:
    allow_override_args_in_task:
        example: false
        type: boolean
    app:
        type: string
    arguments:
        example: '[]'
        type: string
    autorun:
        type: boolean
    build_template_id:
        type: integer
    description:
        example: Hello, World!
        type: string
    environment_id:
        minimum: 1
        type: integer
    environment_ids:
        items:
            type: integer
        type: array
    executor_image:
        description: Container image used to run the task by the Docker and Kubernetes runner executors. Empty means the image configured on the runner is used.
        example: registry.example.com/automation/job:approved
        type: string
    git_branch:
        example: main
        type: string
    id:
        minimum: 1
        type: integer
    inventory_id:
        minimum: 1
        type: integer
    name:
        example: Test
        type: string
    playbook:
        example: test.yml
        type: string
    project_id:
        minimum: 1
        type: integer
    repository_id:
        type: integer
    runner_tag_match_mode:
        enum:
            - all
            - any
        type: string
    runner_tags:
        items:
            type: string
        type: array
    ssh_keys:
        description: |
            Additional SSH key references and their exact hosts. On templates and tasks, null inherits the parent selection and an empty array explicitly replaces it. Project always_ssh_keys are added in either case. Task overrides are restricted to users who can manage project resources and rejected for cross-project execution. Key IDs must identify project-owned SSH credentials. The complete encoded selection is bounded to 64 KiB. New projects accept only null or empty lists; assign bindings after creating their SSH credentials. Host lists are optional below five distinct task-agent identities, counting Repository and Inventory keys; runtime host routing is required from five. Explicit host lists apply at every size. This configures client selection, not an enforcement boundary against task-controlled SSH clients.
        example: []
        items:
            $ref: '#/definitions/TaskSSHKeyBinding'
        maxItems: 64
        type: array
        x-nullable: true
    start_version:
        type: string
    suppress_error_alerts:
        type: boolean
    suppress_success_alerts:
        type: boolean
    survey_vars:
        items:
            $ref: '#/definitions/TemplateSurveyVar'
        type: array
    task_params:
        $ref: '#/definitions/TaskPrams'
    type:
        enum:
            - ""
            - build
            - deploy
        type: string
    vaults:
        items:
            $ref: '#/definitions/TemplateVault'
        type: array
    view_id:
        minimum: 1
        type: integer
    working_directory:
        description: Repository-relative working directory for Ansible commands. It is valid only for Ansible templates and must stay inside the repository.
        type: string
        x-nullable: true
type: object
```

<a id="model-100"></a>

## TemplateRequest

```yaml
properties:
    allow_override_args_in_task:
        example: false
        type: boolean
    app:
        example: ansible
        type: string
    arguments:
        example: '[]'
        type: string
    autorun:
        type: boolean
    build_template_id:
        type: integer
    description:
        example: Hello, World!
        type: string
    environment_id:
        minimum: 1
        type: integer
    environment_ids:
        items:
            type: integer
        type: array
    executor_image:
        description: Credential-free OCI image reference for Docker or Kubernetes runners
        type: string
    git_branch:
        example: main
        type: string
    id:
        example: 1
        type: integer
    inventory_id:
        minimum: 1
        type: integer
    limit:
        example: ""
        type: string
    name:
        example: Test
        type: string
    playbook:
        example: test.yml
        type: string
    project_id:
        minimum: 1
        type: integer
    repository_id:
        minimum: 1
        type: integer
    ssh_keys:
        description: |
            Additional SSH key references and their exact hosts. On templates and tasks, null inherits the parent selection and an empty array explicitly replaces it. Project always_ssh_keys are added in either case. Task overrides are restricted to users who can manage project resources and rejected for cross-project execution. Key IDs must identify project-owned SSH credentials. The complete encoded selection is bounded to 64 KiB. New projects accept only null or empty lists; assign bindings after creating their SSH credentials. Host lists are optional below five distinct task-agent identities, counting Repository and Inventory keys; runtime host routing is required from five. Explicit host lists apply at every size. This configures client selection, not an enforcement boundary against task-controlled SSH clients.
        example: []
        items:
            $ref: '#/definitions/TaskSSHKeyBinding'
        maxItems: 64
        type: array
        x-nullable: true
    start_version:
        type: string
    suppress_error_alerts:
        type: boolean
    suppress_success_alerts:
        type: boolean
    survey_vars:
        items:
            $ref: '#/definitions/TemplateSurveyVar'
        type: array
    task_params:
        $ref: '#/definitions/TaskPrams'
    type:
        enum:
            - ""
            - build
            - deploy
        type: string
    vaults:
        items:
            $ref: '#/definitions/TemplateVault'
        type: array
    view_id:
        minimum: 1
        type: integer
    working_directory:
        description: Repository-relative working directory for Ansible commands. It is valid only for Ansible templates and must stay inside the repository.
        example: .
        type: string
        x-nullable: true
type: object
```

<a id="model-101"></a>

## TemplateSurveyVar

```yaml
properties:
    description:
        type: string
    name:
        type: string
    required:
        type: boolean
    target:
        enum:
            - ""
            - env
        example: env
        type: string
    title:
        type: string
    type:
        enum:
            - ""
            - int
            - enum
            - secret
            - text
        example: int
        type: string
    values:
        items:
            $ref: '#/definitions/TemplateSurveyVarValue'
        type: array
type: object
```

<a id="model-102"></a>

## TemplateSurveyVarValue

```yaml
properties:
    name:
        type: string
    value:
        type: string
type: object
```

<a id="model-103"></a>

## TemplateVault

```yaml
properties:
    id:
        type: integer
    name:
        example: default
        type: string
    script:
        example: path/to/script-client.py
        type: string
    type:
        enum:
            - password
            - script
        example: script
        type: string
    vault_key_id:
        type: integer
type: object
```

<a id="model-104"></a>

## TerraformTaskParams

```yaml
properties:
    auto_approve:
        type: boolean
    destroy:
        type: boolean
    plan:
        type: boolean
    upgrade:
        type: boolean
type: object
```

<a id="model-105"></a>

## User

```yaml
properties:
    admin:
        type: boolean
    alert:
        type: boolean
    created:
        type: string
    email:
        type: string
    external:
        type: boolean
    id:
        minimum: 1
        type: integer
    name:
        type: string
    username:
        type: string
type: object
```

<a id="model-106"></a>

## UserPutRequest

```yaml
properties:
    admin:
        type: boolean
    alert:
        type: boolean
    email:
        example: test2@ansiblesemaphore.test
        type: string
        x-example: test2@ansiblesemaphore.test
    name:
        example: Integration Test User2
        type: string
        x-example: Integration Test User2
    username:
        example: test-user2
        type: string
        x-example: test-user2
type: object
```

<a id="model-107"></a>

## UserRequest

```yaml
properties:
    admin:
        type: boolean
    alert:
        type: boolean
    email:
        example: test@ansiblesemaphore.test
        type: string
        x-example: test@ansiblesemaphore.test
    external:
        type: boolean
    name:
        example: Integration Test User
        type: string
        x-example: Integration Test User
    password:
        format: password
        type: string
    username:
        example: test-user
        type: string
        x-example: test-user
type: object
```

<a id="model-108"></a>

## View

```yaml
properties:
    hidden:
        type: boolean
    id:
        type: integer
    position:
        type: integer
    project_id:
        type: integer
    sort_column:
        enum:
            - name
        type: string
    sort_reverse:
        type: boolean
    title:
        type: string
    type:
        enum:
            - ""
            - all
        type: string
type: object
```

<a id="model-109"></a>

## ViewRequest

```yaml
properties:
    id:
        minimum: 1
        type: integer
    position:
        minimum: 1
        type: integer
    project_id:
        minimum: 1
        type: integer
    title:
        example: Test
        type: string
type: object
```

<a id="model-110"></a>

## WebhookSigningStatus

```yaml
description: Non-secret current/next signing metadata. A next generation greater than current is staged; a lower next generation is the retired predecessor.
properties:
    current_generation:
        minimum: 0
        type: integer
    current_key_id:
        maxLength: 64
        pattern: ^swhkid_[-_A-Za-z0-9]+$
        type: string
    next_generation:
        minimum: 0
        type: integer
    next_key_id:
        maxLength: 64
        pattern: ^swhkid_[-_A-Za-z0-9]+$
        type: string
    signing_revision:
        minimum: 0
        type: integer
required:
    - signing_revision
type: object
```

<a id="model-111"></a>

## WorkflowApproval

```yaml
properties:
    created:
        format: date-time
        type: string
    id:
        type: integer
    project_id:
        type: integer
    resolved:
        format: date-time
        type: string
    resolved_by_user_id:
        type: integer
    status:
        enum:
            - pending
            - approved
            - rejected
        type: string
    workflow_node_id:
        type: integer
    workflow_run_id:
        type: integer
type: object
```

<a id="model-112"></a>

## WorkflowApprovalResolveRequest

```yaml
properties:
    status:
        enum:
            - approved
            - rejected
        type: string
required:
    - status
type: object
```

<a id="model-113"></a>

## WorkflowArtifactRetentionPolicy

```yaml
description: One immutable published governance revision.
properties:
    created_at:
        format: date-time
        type: string
    created_by_user_id:
        minimum: 1
        type: integer
    id:
        minimum: 1
        type: integer
    max_artifact_bytes:
        format: int64
        maximum: 67108864
        minimum: 1
        type: integer
    max_run_bytes:
        format: int64
        maximum: 268435456
        minimum: 1
        type: integer
    project_id:
        minimum: 1
        type: integer
    retention_seconds:
        format: int64
        maximum: 315360000
        minimum: 3600
        type: integer
    revision:
        minimum: 1
        type: integer
    scope:
        enum:
            - global
            - project
        type: string
required:
    - id
    - scope
    - revision
    - retention_seconds
    - max_artifact_bytes
    - max_run_bytes
    - created_by_user_id
    - created_at
type: object
```

<a id="model-114"></a>

## WorkflowArtifactRetentionSnapshot

```yaml
description: Immutable policy provenance and limits captured when the artifact is created.
properties:
    global_revision:
        minimum: 0
        type: integer
    max_artifact_bytes:
        format: int64
        maximum: 67108864
        minimum: 1
        type: integer
    max_run_bytes:
        format: int64
        maximum: 268435456
        minimum: 1
        type: integer
    project_revision:
        minimum: 0
        type: integer
    retention_seconds:
        format: int64
        maximum: 315360000
        minimum: 3600
        type: integer
required:
    - global_revision
    - retention_seconds
    - max_artifact_bytes
    - max_run_bytes
type: object
```

<a id="model-115"></a>

## WorkflowArtifactRetentionState

```yaml
properties:
    effective:
        $ref: '#/definitions/WorkflowArtifactRetentionSnapshot'
    global_policy:
        $ref: '#/definitions/WorkflowArtifactRetentionPolicy'
    project_policy:
        $ref: '#/definitions/WorkflowArtifactRetentionPolicy'
required:
    - effective
type: object
```

<a id="model-116"></a>

## WorkflowArtifactRetentionUpdate

```yaml
additionalProperties: false
properties:
    expected_revision:
        minimum: 0
        type: integer
    max_artifact_bytes:
        format: int64
        maximum: 67108864
        minimum: 1
        type: integer
    max_run_bytes:
        format: int64
        maximum: 268435456
        minimum: 1
        type: integer
    retention_seconds:
        format: int64
        maximum: 315360000
        minimum: 3600
        type: integer
required:
    - expected_revision
    - retention_seconds
    - max_artifact_bytes
    - max_run_bytes
type: object
```

<a id="model-117"></a>

## WorkflowEdge

```yaml
properties:
    condition:
        enum:
            - on_success
            - on_failure
            - always
        type: string
    destination_node_id:
        type: integer
    id:
        type: integer
    source_node_id:
        type: integer
    workflow_template_id:
        type: integer
type: object
```

<a id="model-118"></a>

## WorkflowFileArtifact

```yaml
description: Immutable file metadata and value-free provenance. Binary content is never embedded.
properties:
    access_policy:
        $ref: '#/definitions/WorkflowFileArtifactAccessPolicy'
    attempt:
        minimum: 0
        type: integer
    created_at:
        format: date-time
        type: string
    credential_provenance:
        items:
            $ref: '#/definitions/WorkflowFileArtifactCredentialProvenance'
        maxItems: 64
        type: array
    deleted_at:
        format: date-time
        type: string
    expires_at:
        format: date-time
        type: string
    filename:
        maxLength: 255
        minLength: 1
        type: string
    finalized_at:
        format: date-time
        type: string
    id:
        minimum: 1
        type: integer
    logical_name:
        pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{0,127}$
        type: string
    media_type:
        maxLength: 128
        minLength: 3
        type: string
    producer_runner_id:
        minimum: 1
        type: integer
    producer_template_id:
        minimum: 1
        type: integer
    producer_user_id:
        minimum: 1
        type: integer
    producer_version:
        maxLength: 128
        minLength: 1
        type: string
    project_id:
        minimum: 1
        type: integer
    retention:
        $ref: '#/definitions/WorkflowArtifactRetentionSnapshot'
    revision:
        minimum: 1
        type: integer
    sha256:
        pattern: ^[a-f0-9]{64}$
        type: string
    size_bytes:
        format: int64
        maximum: 67108864
        minimum: 1
        type: integer
    state:
        enum:
            - staging
            - available
            - failed
            - expired
            - deleted
        type: string
    task_id:
        minimum: 1
        type: integer
    uploaded_bytes:
        format: int64
        maximum: 67108864
        minimum: 0
        type: integer
    workflow_definition_revision:
        minimum: 1
        type: integer
    workflow_node_id:
        minimum: 1
        type: integer
    workflow_run_id:
        minimum: 1
        type: integer
    workflow_template_id:
        minimum: 1
        type: integer
required:
    - id
    - project_id
    - workflow_template_id
    - workflow_run_id
    - workflow_node_id
    - workflow_definition_revision
    - task_id
    - attempt
    - logical_name
    - filename
    - media_type
    - size_bytes
    - uploaded_bytes
    - sha256
    - state
    - revision
    - producer_user_id
    - producer_template_id
    - producer_version
    - access_policy
    - retention
    - created_at
type: object
```

<a id="model-119"></a>

## WorkflowFileArtifactAccessPolicy

```yaml
additionalProperties: false
properties:
    revision:
        minimum: 1
        type: integer
    role_ids:
        description: Optional current-role allow-list that can only narrow workflow-run visibility.
        items:
            maxLength: 64
            type: string
        maxItems: 32
        type: array
required:
    - revision
type: object
```

<a id="model-120"></a>

## WorkflowFileArtifactCredentialProvenance

```yaml
description: Value-free credential reference captured from the producing task attempt.
properties:
    credential_id:
        minimum: 1
        type: integer
    credential_version:
        minimum: 1
        type: integer
    grant_id:
        minimum: 1
        type: integer
    provider_version:
        minimum: 0
        type: integer
    target:
        maxLength: 128
        type: string
    version_fingerprint:
        pattern: ^[a-f0-9]{64}$
        type: string
required:
    - credential_id
    - grant_id
    - credential_version
    - version_fingerprint
    - target
type: object
```

<a id="model-121"></a>

## WorkflowFileArtifactUpload

```yaml
additionalProperties: false
properties:
    access_policy:
        $ref: '#/definitions/WorkflowFileArtifactAccessPolicy'
    attempt:
        minimum: 0
        type: integer
    filename:
        maxLength: 255
        minLength: 1
        type: string
    logical_name:
        pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{0,127}$
        type: string
    media_type:
        maxLength: 128
        minLength: 3
        type: string
    sha256:
        pattern: ^[a-f0-9]{64}$
        type: string
    size_bytes:
        format: int64
        maximum: 67108864
        minimum: 1
        type: integer
    task_id:
        minimum: 1
        type: integer
    workflow_node_id:
        minimum: 1
        type: integer
required:
    - workflow_node_id
    - task_id
    - attempt
    - logical_name
    - filename
    - media_type
    - size_bytes
    - sha256
    - access_policy
type: object
```

<a id="model-122"></a>

## WorkflowNode

```yaml
properties:
    approval_message:
        type: string
    approval_timeout:
        type: integer
    convergence_mode:
        enum:
            - all
            - any
        type: string
    delay_seconds:
        description: Number of seconds to wait before continuing (delay kind only).
        maximum: 2147483647
        minimum: 1
        type: integer
    display_name:
        type: string
    id:
        type: integer
    kind:
        enum:
            - task
            - approval
            - note
            - delay
        type: string
    note:
        type: string
    position_x:
        type: integer
    position_y:
        type: integer
    task_params:
        $ref: '#/definitions/TaskPrams'
    template_id:
        type: integer
    workflow_template_id:
        type: integer
type: object
```

<a id="model-123"></a>

## WorkflowNodeRunStatus

```yaml
properties:
    approval:
        $ref: '#/definitions/WorkflowApproval'
    node:
        $ref: '#/definitions/WorkflowRunDefinitionNode'
    reason:
        type: string
    status:
        enum:
            - pending
            - queued
            - running
            - succeeded
            - failed
            - stopped
            - blocked
        type: string
    task:
        $ref: '#/definitions/WorkflowRunTask'
type: object
```

<a id="model-124"></a>

## WorkflowRun

```yaml
properties:
    actor_user_id:
        type: integer
    correlation_id:
        maxLength: 64
        type: string
    created:
        format: date-time
        type: string
    definition_revision:
        type: integer
    definition_version:
        type: integer
    end:
        format: date-time
        type: string
    id:
        type: integer
    project_id:
        type: integer
    reason:
        type: string
    root_task_id:
        type: integer
    start:
        format: date-time
        type: string
    status:
        enum:
            - pending
            - queued
            - running
            - approval
            - stopping
            - succeeded
            - success
            - stopped
            - canceled
            - failed
            - blocked
        type: string
    version:
        type: string
    workflow_template_id:
        type: integer
type: object
```

<a id="model-125"></a>

## WorkflowRunDefinition

```yaml
description: Immutable graph presentation data for a workflow run; execution and resource configuration is not exposed.
properties:
    definition_version:
        type: integer
    edges:
        items:
            $ref: '#/definitions/WorkflowRunDefinitionEdge'
        type: array
    id:
        type: integer
    name:
        type: string
    nodes:
        items:
            $ref: '#/definitions/WorkflowRunDefinitionNode'
        type: array
    revision:
        type: integer
type: object
```

<a id="model-126"></a>

## WorkflowRunDefinitionEdge

```yaml
properties:
    condition:
        enum:
            - on_success
            - on_failure
            - always
        type: string
    destination_node_id:
        type: integer
    id:
        type: integer
    label:
        type: string
    source_node_id:
        type: integer
type: object
```

<a id="model-127"></a>

## WorkflowRunDefinitionNode

```yaml
properties:
    approval_message:
        type: string
    approval_timeout:
        type: integer
    convergence_mode:
        enum:
            - all
            - any
        type: string
    display_name:
        type: string
    id:
        type: integer
    kind:
        enum:
            - task
            - approval
            - note
        type: string
    note:
        type: string
    position_x:
        type: integer
    position_y:
        type: integer
    template_id:
        type: integer
type: object
```

<a id="model-128"></a>

## WorkflowRunDetails

```yaml
properties:
    nodes:
        items:
            $ref: '#/definitions/WorkflowNodeRunStatus'
        type: array
    run:
        $ref: '#/definitions/WorkflowRun'
    templates:
        items:
            $ref: '#/definitions/WorkflowRunTemplate'
        type: array
    workflow:
        $ref: '#/definitions/WorkflowRunDefinition'
type: object
```

<a id="model-129"></a>

## WorkflowRunNode

```yaml
properties:
    created:
        format: date-time
        type: string
    end:
        format: date-time
        type: string
    id:
        type: integer
    project_id:
        type: integer
    queued:
        format: date-time
        type: string
    reason:
        type: string
    start:
        format: date-time
        type: string
    status:
        enum:
            - pending
            - queued
            - running
            - succeeded
            - failed
            - stopped
            - blocked
        type: string
    task_id:
        type: integer
    template:
        $ref: '#/definitions/Template'
    template_id:
        type: integer
    workflow_node_id:
        type: integer
    workflow_run_id:
        type: integer
type: object
```

<a id="model-130"></a>

## WorkflowRunTask

```yaml
description: Task identity and status needed by the workflow run view.
properties:
    id:
        type: integer
    status:
        type: string
    used_runner_id:
        type: integer
    used_runner_name:
        type: string
type: object
```

<a id="model-131"></a>

## WorkflowRunTemplate

```yaml
description: Template identity needed to label the immutable run graph.
properties:
    id:
        type: integer
    name:
        type: string
type: object
```

<a id="model-132"></a>

## WorkflowTemplate

```yaml
properties:
    definition_version:
        type: integer
    description:
        type: string
    edges:
        items:
            $ref: '#/definitions/WorkflowEdge'
        type: array
    id:
        type: integer
    name:
        type: string
    nodes:
        items:
            $ref: '#/definitions/WorkflowNode'
        type: array
    project_id:
        type: integer
    revision:
        type: integer
    start_version:
        type: string
type: object
```

<a id="model-133"></a>

## WorkflowTrigger

```yaml
properties:
    created:
        format: date-time
        type: string
    credential_generation:
        description: API-trigger credential generation only.
        type: integer
    cron_format:
        type: string
    current_signing_generation:
        type: integer
    current_signing_key_id:
        type: string
    enabled:
        type: boolean
    id:
        type: integer
    input_mappings:
        items:
            $ref: '#/definitions/WorkflowTriggerInputMapping'
        maxItems: 64
        type: array
    last_fired:
        format: date-time
        type: string
    last_result:
        type: string
    name:
        maxLength: 128
        type: string
    next_signing_generation:
        type: integer
    next_signing_key_id:
        type: string
    owner_user_id:
        type: integer
    project_id:
        type: integer
    revision:
        type: integer
    type:
        enum:
            - manual
            - schedule
            - api
            - webhook
        type: string
    updated:
        format: date-time
        type: string
    workflow_template_id:
        type: integer
required:
    - id
    - project_id
    - workflow_template_id
    - revision
    - name
    - type
    - owner_user_id
    - enabled
type: object
```

<a id="model-134"></a>

## WorkflowTriggerCredentialResult

```yaml
properties:
    credential:
        description: One-time `swt_` API-trigger credential.
        format: password
        type: string
    trigger:
        $ref: '#/definitions/WorkflowTrigger'
    webhook_signing_secret:
        description: One-time `swhsec_` webhook signing secret.
        format: password
        type: string
required:
    - trigger
type: object
```

<a id="model-135"></a>

## WorkflowTriggerFireResult

```yaml
properties:
    duplicate:
        type: boolean
    invocation:
        properties:
            id:
                type: integer
            reason:
                type: string
            result:
                type: string
            run_id:
                type: integer
            status:
                type: string
            workflow_trigger_id:
                type: integer
        type: object
    run:
        $ref: '#/definitions/WorkflowRun'
type: object
```

<a id="model-136"></a>

## WorkflowTriggerHistoryEntry

```yaml
description: Safe invocation history without payloads, event hashes, signatures, secrets, headers, input snapshots, or internal failure details.
properties:
    created:
        format: date-time
        type: string
    id:
        type: integer
    result:
        type: string
    run_id:
        type: integer
    status:
        enum:
            - claimed
            - running
            - succeeded
            - failed
            - rejected
            - blocked
        type: string
    updated:
        format: date-time
        type: string
    webhook_event_id:
        type: string
    webhook_key_id:
        type: string
    webhook_last_replayed_at:
        format: date-time
        type: string
    webhook_replay_count:
        minimum: 0
        type: integer
    webhook_signed_at:
        format: date-time
        type: string
    workflow_trigger_id:
        type: integer
required:
    - id
    - workflow_trigger_id
    - status
    - created
    - updated
type: object
```

<a id="model-137"></a>

## WorkflowTriggerInputMapping

```yaml
properties:
    key:
        type: string
    parameter:
        type: string
    source:
        enum:
            - fixed
            - request
        type: string
    value:
        description: Typed fixed value matching the workflow parameter declaration.
required:
    - parameter
    - source
type: object
```

<a id="model-138"></a>

## WorkflowTriggerInvocationInput

```yaml
additionalProperties: false
properties:
    inputs:
        description: Only request keys explicitly mapped by the trigger are accepted.
        type: object
type: object
```

<a id="model-139"></a>

## WorkflowTriggerMutation

```yaml
additionalProperties: false
properties:
    cron_format:
        type: string
    enabled:
        type: boolean
    input_mappings:
        items:
            $ref: '#/definitions/WorkflowTriggerInputMapping'
        maxItems: 64
        type: array
    name:
        maxLength: 128
        type: string
    revision:
        type: integer
    type:
        enum:
            - manual
            - schedule
            - api
            - webhook
        type: string
required:
    - name
    - type
    - enabled
type: object
```

<a id="model-140"></a>

## WorkflowTriggerRevisionRequest

```yaml
additionalProperties: false
properties:
    revision:
        minimum: 1
        type: integer
required:
    - revision
type: object
```

<a id="runtime-secrets-configuration"></a>

## RuntimeSecretsCapabilityConfiguration

```yaml
type: object
required:
  - id
  - state
  - expires_at
properties:
  id:
    type: string
    enum:
      - runtime_secrets
  state:
    type: string
    enum:
      - active
      - disabled
      - read_only
  expires_at:
    type: string
    format: date-time
    x-nullable: true
```
