# Optimistic and Pessimistic Locking

## Overview

Both strategies protect decisions based on shared state. Without coordination, two transactions can read a balance of `100`, calculate `110` and `120`, then overwrite each other. The final balance is `120` instead of `130`. Wrapping each sequence in a Read Committed transaction still allows this **lost update**. [Isolation levels](2_Isolation_Levels.md)

| Strategy | How it handles conflicts | Good fit | Cost |
| --- | --- | --- | --- |
| Optimistic | Validate the version atomically when writing | Long-lived user edits, low-conflict updates | Late conflict detection, rework, and retries |
| Pessimistic | Reserve the row before reading and deciding | Short workflows on contested rows | Lock waits, deadlocks, and reduced concurrency |
| Atomic conditional SQL | Put the check and update in one statement | Simple increments or stock decrements | Fits rules expressible directly in SQL |

## Optimistic Locking

Assume `documents` has a primary key `id`, a `body` column, and a `bigint NOT NULL` version. Read the version, release the transaction, and send the version back with the edit.

```sql
SELECT body, version FROM documents WHERE id = 1;

-- Later, save an edit based on version 7.
UPDATE documents
SET body = 'Revised text', version = version + 1
WHERE id = 1 AND version = 7
RETURNING version;
```

- One returned row means the statement applied the update. Any enclosing transaction must still commit. Zero rows means the predicate failed, for example because the row changed or disappeared.
- Two edits based on version `7` cannot both apply. At PostgreSQL Read Committed, a competing write can wait and recheck the version. Repeatable Read or Serializable can report `40001` instead.
- Every write path, including bulk updates, must advance the version. Use a dedicated version column for a durable application token. PostgreSQL's `xmin` is transaction metadata and can wrap.
- For interactive edits, surface the conflict and offer reload or merge. For safe automated updates, reread and recompute in a fresh transaction. The final write still uses database locks. [UPDATE](https://www.postgresql.org/docs/18/sql-update.html) · [System columns](https://www.postgresql.org/docs/18/ddl-system-columns.html)

## Pessimistic Locking

Lock the existing row before making a decision and keep the lock through the write. In the example, `product_id` is the inventory primary key and `available` is a nonnegative integer.

```sql
BEGIN;
SET LOCAL lock_timeout = '2s';

SELECT available
FROM inventory
WHERE product_id = 42
FOR UPDATE;

-- Check the returned row and make the dependent decision here.
UPDATE inventory
SET available = available - 1
WHERE product_id = 42 AND available > 0
RETURNING available;

COMMIT;
```

For a simple decrement, the conditional `UPDATE` alone is enough at Read Committed. Use the separate lock when the decision needs multiple steps. Check the affected rows in either case.

- Conflicting writers and row lockers wait or fail according to the acquisition policy. Ordinary PostgreSQL `SELECT` reads a visible MVCC version. An incompatible table lock can still block it.
- Locks normally last until commit or rollback. Rolling back to a savepoint releases locks acquired since that savepoint. A standalone autocommit locking read ends before the next write.
- `NOWAIT` fails on a conflicting row lock. `SKIP LOCKED` skips locked rows and suits job queues. Both options apply to row locks. `lock_timeout` bounds each lock acquisition wait, while `statement_timeout` limits the statement more broadly. [Explicit locking](https://www.postgresql.org/docs/18/explicit-locking.html) · [SELECT](https://www.postgresql.org/docs/18/sql-select.html#SQL-FOR-UPDATE-SHARE)

| PostgreSQL row-lock mode | Conflicts with |
| --- | --- |
| `FOR UPDATE` | All four row-lock modes |
| `FOR NO KEY UPDATE` | `FOR SHARE`, `FOR NO KEY UPDATE`, `FOR UPDATE` |
| `FOR SHARE` | `FOR NO KEY UPDATE`, `FOR UPDATE` |
| `FOR KEY SHARE` | `FOR UPDATE`, including locks from deletes and key-changing updates |

### Queue claim

```sql
WITH candidate AS (
    SELECT id
    FROM jobs
    WHERE status = 'READY'
    ORDER BY id
    LIMIT 1
    FOR UPDATE SKIP LOCKED
)
UPDATE jobs AS j
SET status = 'PROCESSING'
FROM candidate AS c
WHERE j.id = c.id
RETURNING j.id;
```

Claim and update in one transaction, then process after commit. Skipped jobs can be processed out of order. Add lease or recovery logic for workers that crash after claiming, and make retried processing idempotent.

## Best Practices

- Use a constraint when it expresses the invariant. For a changing set of rows, consider a unique or exclusion constraint, a shared guard protocol, or Serializable with retries.
- Keep transactions short, lock rows in a consistent order, and use the weakest sufficient lock mode. Use persisted reservations for workflows spanning requests.
- Handle optimistic misses, lock errors, and commit failures separately. Retry the complete transaction where safe. Use idempotency or an outbox for external effects.
- Diagnose waits with `pg_locks` and `pg_blocking_pids()`. A row-lock wait often appears as a wait on the holder's transaction ID. [pg_locks](https://www.postgresql.org/docs/18/view-pg-locks.html)

## Common Pitfalls

- Checking a version in one statement and writing without it in another leaves a race.
- Locking existing matches leaves future or missing rows outside the lock. A guard row works only when all participants follow the protocol and account for snapshot timing.
- Holding row locks while waiting for a human or remote call extends contention. Automatically replaying a stale edit can overwrite the newer author's intent.

## Interview Questions

**Q: When should I choose optimistic locking?**

**A:** When conflicts are rare or the read and write span multiple requests. Validate the version in the write and handle a stale version explicitly.

**Q: When should I choose pessimistic locking?**

**A:** When a short decision depends on an existing contested row and waiting is preferable to recomputing. Hold the lock through the write.

**Q: Can an optimistic update block?**

**A:** Yes. The final write still competes for database locks. Optimistic locking avoids reserving the row while the application prepares the change.

**Q: Does `SELECT FOR UPDATE` block plain PostgreSQL reads?**

**A:** Its row lock blocks conflicting writers and lockers. Plain readers normally use visible MVCC versions.

**Q: Can one row lock or version check protect a cross-row rule?**

**A:** Only if the protocol routes all relevant writes through that shared row and handles snapshots correctly. A constraint or Serializable may express the guarantee more directly.
