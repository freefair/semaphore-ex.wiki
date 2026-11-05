## Context

Upstream removed the profile match requirement from explicit LDAP identity linking. Semaphore EX documents a stricter policy: the directory username or email must match the local account before linking. A successful directory bind proves control of the directory credentials; the active authenticated session and configured account correspondence are separate requirements.

## Decision

Merge the upstream change while retaining the EX profile match in its managed LDAP service and legacy fallback. Keep the fallback helper in the EX integration file because upstream removed its shared definition. Preserve existing identity collision checks, authenticated session and TOTP policy.
Legacy identity linking also rejects non-empty upstream legacy group-search settings with `LDAP_GROUP_MAPPING_UNSUPPORTED` (HTTP 503); configure group mappings through a managed LDAP provider.

## Verification

The fallback profile matching regression covers matching and mismatched profiles. The managed service regression verifies that an unrelated directory profile is rejected and no identity is created. The complete upstream sync verification remains the release gate.
