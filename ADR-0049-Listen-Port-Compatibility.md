## Status

Accepted

## Context

Upstream accepts HTTP listen ports as either strings or integers in YAML/JSON.
Semaphore EX uses the same configuration loader and must retain string environment overrides, defaults, loopback interface selection and public URL behavior.
The new custom decoder originally included invalid input in its error, which startup surfaces as a panic.
An invalid object could therefore expose misplaced sensitive values in logs.

## Decision

Adopt upstream `ListenPort` and `Addr()` rather than maintaining a second conversion path in EX.
Use that normalization for server binding and `GetPublicHost`; an explicit `web_host` still controls public URLs.
Retain string serialization and the existing environment/default loading order.
Reject unsupported input types with a fixed diagnostic that omits the input value.
Keep configuration validation and listener errors authoritative; this change does not change bind interfaces or HA policy.

Keep the removed documentation submodule absent and document behavior in the Wiki.
The incoming documentation change also describes a `template_home` mode, but active EX configuration accepts `template_dir`, and that mode preserves HOME while isolating ANSIBLE_HOME.
Retain the existing source-backed EX home-directory documentation.

## Alternatives and consequences

A separate downstream integer parser would duplicate upstream logic and increase future merge work.
Keeping the raw invalid value would improve diagnostic detail at the cost of logging arbitrary configuration contents; the fixed field-specific error is sufficient.
The public Go field type changes from `string` to `ListenPort`; typed string callers must convert explicitly, while JSON output remains a string.
No database migration, feature selection, authorization, release or deployment change is required.

## Verification contract

Exercise integer and string YAML/JSON inputs, defaults and environment overrides, public-host construction, invalid-type redaction and actual loopback server startup.
Run the full maintenance gates and required exact-commit CI before publication is considered complete.
