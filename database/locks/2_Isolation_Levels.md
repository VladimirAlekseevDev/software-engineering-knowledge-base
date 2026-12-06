# Transaction Isolation Levels

## Overview

Isolation controls what concurrent transactions can observe and which outcomes can commit. Atomicity groups a transaction's changes into one commit or rollback. Serializable isolation allows concurrent execution whose committed outcome matches some serial order.

## Anomalies and SQL Guarantees

| Anomaly | What happens |
| --- | --- |
| Dirty read | Read another transaction's uncommitted write. |
| Nonrepeatable read | Reread a row and see a concurrent transaction's committed change. |
| Phantom read | Repeat a predicate query and see a different set of matching rows after a concurrent commit. |
| Serialization anomaly | No serial order explains the committed observations and effects. |

| SQL level | Dirty reads | Nonrepeatable reads | Phantoms | Serialization anomalies |
| --- | --- | --- | --- | --- |
| Read Uncommitted | Possible | Possible | Possible | Possible |
| Read Committed | Prevented | Possible | Possible | Possible |
| Repeatable Read | Prevented | Prevented | Possible | Possible |
| Serializable | Prevented | Prevented | Prevented | Prevented |

These are minimum guarantees. PostgreSQL maps Read Uncommitted to Read Committed, so dirty reads are prevented at every level. PostgreSQL Repeatable Read also prevents phantoms from concurrent commits. [PostgreSQL 18 Transaction Isolation, `13.2](https://www.postgresql.org/docs/18/transaction-iso.html)

**Lost update** occurs when a stale replacement overwrites a committed change. **Read skew** combines observations from different snapshots, such as reading one account before a transfer and another after it. **Write skew** occurs when transactions read overlapping state and update different rows, breaking a shared rule. The SQL table alone does not describe all three patterns.

## PostgreSQL 18 Snapshot Rules

PostgreSQL uses MVCC. Updates create row versions, and a snapshot determines which versions a query sees. Ordinary readers can use older visible versions while writes proceed. Every level sees its own earlier writes. [MVCC introduction](https://www.postgresql.org/docs/18/mvcc-intro.html)

| Requested level | Snapshot for ordinary queries | Main consequence |
| --- | --- | --- |
| Read Uncommitted | Per statement | Same behavior as Read Committed |
| Read Committed (default) | Per statement | Successive queries can see different commits |
| Repeatable Read | From the first non-transaction-control statement | Stable view of concurrent data, with possible serialization anomalies |
| Serializable | Same snapshot timing as Repeatable Read | SSI checks dependencies before permitting conflicting outcomes to commit |

Set the level using `BEGIN ISOLATION LEVEL ...` or `SET TRANSACTION ISOLATION LEVEL ...` before the first query or data modification. `BEGIN` alone does not establish a stable snapshot. Separate autocommit statements run in separate transactions. [SET TRANSACTION](https://www.postgresql.org/docs/18/sql-set-transaction.html)

**Sequence exception.** Sequence changes, including the counters behind `serial` columns, are visible immediately to other transactions and survive rollback. Allocated numbers can leave gaps. [Sequence functions](https://www.postgresql.org/docs/18/functions-sequence.html)

## Read Committed

- **Plain SELECT.** Sees commits made before the query began and its own transaction's preceding writes. Commits during that query become eligible for the next statement.
- **UPDATE, DELETE, and locking SELECT.** Find targets using the statement snapshot. If a target is concurrently locked or modified, wait for the other transaction to finish. On rollback, use the original row. On commit, skip deleted rows and recheck `WHERE` on the updated version. A locking read locks and returns that updated version if it still qualifies.
- **Row recheck scope.** PostgreSQL can use a newer version of a target row without refreshing the rest of the statement snapshot. This works for updates to predetermined rows, such as incrementing an account balance. Complex predicates can produce surprising results.
- **INSERT ... ON CONFLICT DO UPDATE.** An unconditional upsert inserts or updates each proposed row absent other errors. A conflicting row can be updated even if it was invisible to the statement snapshot. A `DO UPDATE ... WHERE` clause can suppress the update.
- **INSERT ... ON CONFLICT DO NOTHING.** A concurrent conflict can suppress insertion even when the conflicting row is invisible to the statement snapshot.

### MERGE under concurrent changes

`MERGE` with insert and update actions offers no guarantee that one of those outcomes will occur.

| Concurrent target change | What PostgreSQL does |
| --- | --- |
| Target updated and still joins to the source tuple | Uses the new target version and rechecks action conditions from the first applicable action, even if a later action originally matched. |
| Target updated and no longer joins | Checks `NOT MATCHED BY SOURCE` and `NOT MATCHED [BY TARGET]` actions and runs the first applicable one. |
| Target deleted | Checks `NOT MATCHED [BY TARGET]` actions and runs the first applicable one. |
| Concurrent insert conflicts with a unique key that MERGE tries to insert | Raises a unique violation. The insert conflict does not restart evaluation of `MATCHED` actions. |

### Row-recheck example

Two rows start with `hits = 9` and `hits = 10`. Session A increments both and holds the transaction open. Session B starts its delete before A commits.

```sql
-- Session A
BEGIN;
UPDATE website SET hits = hits + 1;

-- Session B, while A is open
DELETE FROM website WHERE hits = 10;

-- Session A, after B starts waiting
COMMIT;
```

B's original snapshot skips `9` and finds `10`. After waiting, it rechecks that target at `11` and deletes nothing. The other row now has `10`, but its old version did not match. [PostgreSQL 18 Read Committed, `13.2.1](https://www.postgresql.org/docs/18/transaction-iso.html#XACT-READ-COMMITTED)

## Repeatable Read

- PostgreSQL implements **Snapshot Isolation**. Ordinary queries use one snapshot plus their own writes, so later commits cause neither nonrepeatable reads nor phantoms. Some databases implement Repeatable Read differently and expose Snapshot Isolation as a separate level.
- `UPDATE`, `DELETE`, `MERGE` and locking reads search that snapshot. They wait for in-progress conflicting writers. A rollback permits work on the original row. A committed change or deletion after the snapshot raises `40001` if the transaction attempts to modify or lock that row. A concurrent transaction that merely locked the row does not trigger this changed-row failure.
- Read-only transactions at this level avoid serialization conflicts. Their snapshot can still be inconsistent with every serial order, for example when a report sees a batch completion flag but misses a detail written by an overlapping transaction.
- PostgreSQL versions before 9.1 used this behavior for `SERIALIZABLE`. Today `REPEATABLE READ` selects it. [PostgreSQL 18 Repeatable Read, `13.2.2](https://www.postgresql.org/docs/18/transaction-iso.html#XACT-REPEATABLE-READ)

## Serializable

PostgreSQL adds **Serializable Snapshot Isolation (SSI)** to Repeatable Read. It tracks dependencies where a concurrent write would have changed an earlier read. A dangerous dependency pattern can abort an attempt with `40001` during a statement or at commit. Ordinary lock waits still apply. SSI tracking itself adds no blocking beyond Repeatable Read. Safe-snapshot acquisition for a deferrable read-only transaction is the exception.

### Write skew example

At least one doctor must remain on call. Both sessions read a count of two before either updates. Session A marks doctor 1 off call and session B marks doctor 2 off call. At Repeatable Read both can commit because their writes target different rows. At Serializable, the two decisions cannot both commit. Either serial order would make the second doctor see only one remaining. Repeat the complete decision on retry.

### Predicate tracking and read-only transactions

- `SIReadLock` entries in `pg_locks` track data accessed by the query. They neither block matching writes nor cause deadlocks. At lower levels, enforcing the same rule may require blocking row or table locks.
- The plan determines what is tracked. Tuple or page locks can be combined into coarser locks to save memory. Tracking can persist past commit until overlapping read-write transactions finish.
- Ordinary `READ ONLY` transactions can drop tracking early or skip it if their snapshot is known to be safe. They can still get SSI failures when PostgreSQL cannot establish safety.
- `BEGIN ISOLATION LEVEL SERIALIZABLE READ ONLY DEFERRABLE` may wait for a safe snapshot before reading. Results from permanent user tables can be used as they are read in this mode. With ordinary Serializable transactions, including read-only ones, wait for successful commit before relying on those results.

### Uniqueness and performance

- Successful Serializable transactions fit a serial order, but overlapping attempts can raise `23505` even after a transaction checked that the key was absent. Use a consistent protocol in which every Serializable inserter of potentially conflicting keys checks first, including paths that choose a candidate from existing keys. Direct inserts that bypass the check can surface a unique violation where serial execution would avoid it.
- Mark read-only transactions explicitly and bound active connections with a pool when needed. Keep transactions short and avoid idle transactions. `idle_in_transaction_session_timeout` can clean up lingering sessions.
- Remove explicit locks that SSI makes redundant. Compare dependency tracking and retry costs with the waiting and I/O costs of explicit locks.
- A sequential scan requires a relation-level predicate lock when SSI tracking is needed. Coarser tracking can raise the failure rate. For memory-driven lock coarsening, review `max_pred_locks_per_transaction`, `max_pred_locks_per_relation` and `max_pred_locks_per_page`.
- Evaluate index plans before tuning `random_page_cost` downward or `cpu_tuple_cost` upward to favor them. Compare query runtime and retry rate together. [PostgreSQL 18 Serializable, `13.2.3](https://www.postgresql.org/docs/18/transaction-iso.html#XACT-SERIALIZABLE)

## Best Practices

| Need | Starting point |
| --- | --- |
| Atomic updates of known rows and declarative constraints | Read Committed |
| Stable multi-query report | Repeatable Read |
| Cross-row decisions that must preserve an invariant | Serializable for all relevant writers and consistency-sensitive readers, or a shared locking protocol |
| Long read-only serializable report with flexible startup | Serializable Read Only Deferrable |

For `40001`, roll back and rerun the whole transaction in a fresh snapshot, including the logic that chose the SQL and its parameters. Bound retries with backoff. Consider retrying `40P01` deadlocks. Treat `55P03` according to the lock-wait policy and retry `23505` only when the application can identify a transient conflict. Keep external effects outside the retry body or make them idempotent. [Serialization failure handling](https://www.postgresql.org/docs/18/mvcc-serialization-failure-handling.html)

## Common Pitfalls

- `SELECT FOR UPDATE` does not refresh an established Repeatable Read snapshot or reserve missing rows. At Read Committed, take a shared guard lock before reading the protected predicate. At Repeatable Read, the protocol must also account for snapshot age. [Locking strategies](1_Optimistic_and_Pessimistic_Locking.md)
- Long snapshots retain old versions and can delay vacuum cleanup. PostgreSQL also has MVCC exceptions for `TRUNCATE` and table-rewriting DDL. Hot standby supports Repeatable Read as its strongest level. [Vacuum](https://www.postgresql.org/docs/18/routine-vacuuming.html) · [MVCC caveats](https://www.postgresql.org/docs/18/mvcc-caveats.html)

## Interview Questions

**Q: When does PostgreSQL take the snapshot?**

**A:** Plain Read Committed queries take one per statement. Repeatable Read and Serializable establish one at the first non-transaction-control statement and reuse it.

**Q: How can Repeatable Read prevent phantoms yet allow write skew?**

**A:** Each transaction sees a stable snapshot. Conflicting decisions can still succeed if they write different rows.

**Q: Can a Read Committed UPDATE use a row version newer than its snapshot?**

**A:** Yes. If a concurrent update commits, PostgreSQL can recheck the target predicate against the newer row while the rest of the statement still uses the original snapshot.

**Q: Do SSI predicate locks block inserts?**

**A:** No. They record dependencies. An ordinary database lock can still make an insert wait.

**Q: Can a read-only transaction get a serialization failure?**

**A:** An ordinary Serializable read-only transaction can. Repeatable Read read-only transactions avoid these conflicts, and Serializable Read Only Deferrable waits for a safe snapshot.

**Q: What should be retried after `40001`?**

**A:** Start a fresh transaction and repeat every read, decision, and write. A retry of just the failed statement or commit cannot recover the original decision.
