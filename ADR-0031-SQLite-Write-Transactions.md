## Status

Accepted

## Context

The SQLite API integration run exposed a task-status crash. `UpdateTask` starts a transaction, reads the current task and then writes its new status together with any terminal notification. With SQLite WAL and a deferred transaction, another connection can commit between that read and write. The existing snapshot cannot then be promoted to a writer: SQLite returns `SQLITE_BUSY` or `SQLITE_BUSY_SNAPSHOT`, even with the configured busy timeout.

The task executor treats the failed status persistence as fatal; simply increasing a timeout does not repair snapshot promotion.

## Decision

Use the driver's `_txlock=immediate` option for SQLite connections created by the store, including replacement connections. Override a conflicting deferred transaction option while preserving the other URI options. This reserves the single writer at transaction entry, before read-modify-write logic observes a snapshot.

Keep task status and terminal-notification persistence in their existing transaction. Preserve error propagation and existing timeouts. MySQL and PostgreSQL connection behavior is unchanged.

## Alternatives and tradeoffs

- Increasing `busy_timeout` cannot make a stale WAL snapshot writable.
- Ignoring the persistence error or removing the transaction would undermine durable status and notification consistency.
- Retrying individual writes inside the old transaction would retain the stale snapshot; replaying whole business transactions would require additional side-effect analysis.

The gorp transaction path delegates `Begin` to the SQLite driver without a per-call lock-mode override. Applying immediate mode at connection construction provides consistent semantics for existing read-modify-write transactions. Short read-only transactions may consequently serialize behind writers; ordinary standalone reads retain WAL behavior.

## Verification

A regression holds a write transaction on a separate connection while invoking the real `UpdateTask`. The original connection behavior fails with `SQLITE_BUSY`; immediate mode waits before reading and persists the new status after the writer commits. Additional checks cover transaction reservation, a conflicting deferred option and encoded URI paths. Full SQLite API integration and the retained product gates cover the integrated application.
