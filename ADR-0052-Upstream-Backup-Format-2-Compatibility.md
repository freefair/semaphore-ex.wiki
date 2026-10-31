## Status

Accepted

## Context

Upstream Semaphore UI changed its project backup format to version 2.
Roles and template permissions now refer to each other by role slug; a restore reports the permissions it could not assign instead of failing, deletes the project again when an entry fails, and refuses an older file that carries roles.
It also refuses a second permission entry for the same role and template, accepts String keys as integration secrets, and validates key types.

Semaphore EX keeps immutable role IDs, generated internal slugs for project roles and virtual `builtin:<slug>` IDs for built-in roles ([ADR-0042](ADR-0042-Multiple-Role-Compatibility)).
EX exports address roles by ID and carry no format version.
Adopting the slug format would make every existing EX backup unreadable, and matching slugs against roles of the restoring instance would hand imported permissions to roles the file never described.

## Decision

- EX exports stay unchanged: roles and template permissions by immutable ID, no `version` field. EX continues to read its own exports and legacy name-based files.
- Semaphore UI format 2 files are importable. Role slugs from the file are read only to resolve the file's template permissions; the restored roles still receive fresh IDs and generated slugs. A slug permission resolves to a role from the same file or to a built-in role. Another role of the instance, including a global custom role with the same slug, is never matched.
- Permissions that cannot be resolved are not granted. The restore result lists them by slug and template (`unassigned_roles`, reason `not_in_file`), the CLI prints them, and the restore dialog lets an authorized user assign them through the existing template permission API.
- Format 2 role slugs must be unique, 1 to 100 characters long, and must not name a built-in role or `all`. Format 2 allows several roles with the same display name; EX names are unique per project, so a repeated name receives the file slug as a suffix. Files with a version above 2 are refused. The upstream refusal of older files with roles is not adopted, because EX exports are versionless.
- Restore and project creation are all-or-nothing: a failed step deletes the new project again. Errors of integration matchers and extracted values now fail the restore as well. If the deletion fails, the response names the project to delete by hand without store details. The audit reasons `restore_failed` and `setup_failed` remain valid for stored events but are no longer emitted.
- Schedules are restored last, after workflows, integrations and aliases, and are created inactive. Schedules that were active in the backup are activated only after every entry succeeded, because an active schedule can start a task on any HA node as soon as it exists.
- Integration aliases are instance-wide bearer URLs. An alias already taken, for example by the source project on the same instance, is skipped and not moved to the restored project.
- A template accepts one permission entry per role. The check uses the normalized role slug, because built-in and global entries may be stored without a role ID.
- String keys can authenticate token, HMAC, GitHub and Bitbucket integrations, including HMAC-SHA512; an integration must still reference a secret and, for HMAC-SHA512, name its header. A key that cannot supply a nonempty secret refuses the delivery.
- The upstream subscription checks on restore and the subscription proxy configuration are not adopted ([ADR-0010](ADR-0010-Single-Product)).

## Alternatives and consequences

Writing format 2 from EX would let Semaphore UI read EX exports, but EX role IDs, global role references and template allow and deny masks have no slug-only representation, and older EX releases could no longer read new exports.
Rejecting format 2 files would cut the migration path from Semaphore UI.
Resolving format 2 slugs against all roles of the instance, as earlier EX legacy imports did for global roles, would grant imported permissions to an unrelated role; the result list makes that choice explicit instead.

The duplicate check gives a readable error; the existing unique index on template and role slug still decides between concurrent requests on different HA nodes.

The project and its entries become visible to other nodes while a restore runs. A restore that fails late can therefore leave a short window in which another node sees resources that are deleted again. Inactive creation keeps scheduled execution out of that window; a webhook can still reach a restored integration during it if its alias is already known. Both require the permission to restore projects, which already allows creating the same resources with a successful restore.

Regression tests cover format 2 resolution, refusal and repeated names, versionless EX exports, cleanup after a failed restore or matcher, deferred schedule activation, duplicate grants in both reference forms, String key webhook authentication, and the API client's revision and restore report.
