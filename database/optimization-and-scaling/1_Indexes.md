# PostgreSQL B-tree Indexes

## Overview

A B-tree is PostgreSQL's default index. It stores keys in order, so it can find exact matches, scan ranges, and return rows in index order. A unique B-tree can also enforce uniqueness. Each index costs storage and must be maintained as the table changes.

Other access methods include [Hash](https://www.postgresql.org/docs/18/indexes-types.html#INDEXES-TYPES-HASH) for equality, [GIN](https://www.postgresql.org/docs/18/indexes-types.html#INDEXES-TYPES-GIN) for supported array, JSONB, and full-text predicates, [GiST](https://www.postgresql.org/docs/18/indexes-types.html#INDEXES-TYPES-GIST) for specialized searches, and [BRIN](https://www.postgresql.org/docs/18/indexes-types.html#INDEXES-TYPES-BRIN) for block summaries.

## How the Tree Is Stored

A PostgreSQL B-tree is a **balanced, multiway tree of disk pages**, with data entries at the leaves, as in a B+ tree. The index has its own storage, separate from the table's **heap**. Pages are usually 8 KiB and are cached as needed. Even a primary-key B-tree stores its keys separately from the heap. The heap's physical row order does not follow the index automatically.

| Page or entry | What it stores |
| --- | --- |
| Metapage | Metadata including the root block number and tree level. |
| Root and other internal pages | Pivot tuples with downlinks to child pages. Separator keys guide traversal. One page holds many entries and can route to many children. A small tree can have a root that is also a leaf. |
| Leaf data entry | Indexed key values, optional `INCLUDE` payload, and a heap tuple identifier (TID). Eligible duplicates can share one key and a sorted posting list of TIDs. |
| Page navigation | Sibling links at each level. A non-rightmost page has a high key describing its upper boundary. It is routing metadata, even on a leaf. |
| Heap page | Actual row versions, including unindexed fields and MVCC metadata. |

A **heap TID** is `(heap block number, item offset)`. The offset is a slot in the heap page's item directory, which locates the tuple bytes. It is neither a byte offset nor the SQL primary key. `ctid` exposes a row version's location and can change after an update or rewrite. A HOT update can keep the original index TID as the entry point to a same-page version chain. [B-tree implementation](https://www.postgresql.org/docs/18/btree.html#BTREE-IMPLEMENTATION) · [Page layout](https://www.postgresql.org/docs/18/storage-page-layout.html) · [HOT updates](https://www.postgresql.org/docs/18/storage-hot.html)

### What a leaf page contains

- The **page header** tracks free space and page metadata. A directory of **item pointers** identifies the location and size of each index tuple on the page. Key order is the order of the item slots. The tuple bytes can sit at different offsets in the page.
- Each ordinary **index tuple** contains a six-byte heap TID, tuple header information, and the stored key values. Null information, alignment, and variable-width keys affect its size. A posting-list tuple uses a different layout to hold multiple TIDs for one key.
- The page's **special area** holds B-tree metadata such as sibling block numbers and level. Each sibling link names a block in the index relation. Each data entry's heap TID names a block in the heap relation. The same numeric block number in both relations can refer to unrelated pages. [Page layout](https://www.postgresql.org/docs/18/storage-page-layout.html) · [B-tree page inspection](https://www.postgresql.org/docs/18/pageinspect.html#PAGEINSPECT-BTREE-FUNCS)

### Diagram: key lookup from index to heap

This simplified tree shows two leaf pages. Real trees can have additional internal levels and many more entries per page.

```mermaid
flowchart TB
    subgraph idx["Index pages"]
        meta["Block 0 · metapage<br/>root block = 1"]
        root["Block 1 · root<br/>pivot keys and child block numbers"]
        left["Block 4 · leaf<br/>10 → (42, 3)<br/>20 → (9, 7)"]
        right["Block 8 · leaf<br/>30 → (42, 6)<br/>40 → (16, 2)"]
        meta -.-> root
        root -->|left key range| left
        root -->|right key range| right
        left <-->|sibling links| right
    end
    subgraph heap["Table heap pages"]
        p42["Block 42<br/>slot 3: row version for key 10<br/>slot 6: row version for key 30"]
        p9["Block 9<br/>slot 7: row version for key 20"]
        p16["Block 16<br/>slot 2: row version for key 40"]
    end
    left -->|TID for 10| p42
    left -->|TID for 20| p9
    right -->|TID for 30| p42
    right -->|TID for 40| p16
```

### How a scan finds and returns rows

1. **Seek.** Compare the search key with pivots and follow child block numbers to the starting leaf. All leaves are at the same depth. High fan-out keeps the number of levels small.
2. **Read the matching leaf interval.** For equality, read all entries sharing the key. For a range, seek to the lower bound and follow leaf siblings until the upper bound is reached. A backward scan walks the other way.
3. **Resolve candidates.** Follow the TIDs to heap pages, check MVCC visibility, fetch the required columns, and apply any remaining filters. Nearby index entries can reference scattered heap pages, so the cost includes both the tree walk and heap access.

For example, `WHERE key BETWEEN 20 AND 35` starts at `20` in leaf 4, continues to `30` in leaf 8, and stops before `40`. The two hits point to different heap blocks. Keys with identical values are physically ordered by heap TID as a tie-breaker in modern PostgreSQL B-trees. Eligible duplicate keys can be compacted in posting lists, which save space while retaining all the row references. Deduplication is unavailable for indexes with `INCLUDE`. [B-tree implementation](https://www.postgresql.org/docs/18/btree.html#BTREE-IMPLEMENTATION) · [PostgreSQL nbtree design](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/access/nbtree/README)

### Index Scan, Index Only Scan, and Bitmap Heap Scan

| Plan | How it reads | Useful when |
| --- | --- | --- |
| `Index Scan` | Walk the B-tree and visit heap rows as needed, preserving the scan's index order. | Few rows match, or matching `ORDER BY … LIMIT` allows early stop. |
| `Index Only Scan` | Return query data available in the index. Check the visibility map and visit the heap for tuples on pages whose all-visible bit is clear. | The index covers the query and many heap pages are all-visible. Check `Heap Fetches` in the actual plan. |
| `Bitmap Index Scan` → `Bitmap Heap Scan` | Collect matching locations, then visit heap pages in physical order. Bitmap scans can combine indexes. | Many scattered matches make page-oriented access cheaper. Index ordering is lost, so a separate sort may be needed. |
| `Seq Scan` | Read the table directly. | The table is small or the query needs enough of it that index traversal plus heap access costs more. |

An index-only plan can still perform heap reads for visibility. Recent table changes can clear all-visible bits, which is why a covering index tends to save more heap work on relatively stable data. [Index-only scans](https://www.postgresql.org/docs/18/indexes-index-only-scans.html) · [Bitmap scans](https://www.postgresql.org/docs/18/indexes-bitmap-scans.html)

## Clustered and Nonclustered B-trees

These terms describe how the tree relates to table storage. Uniqueness is a separate property.

| Layout | What the leaf stores | Effect on reads |
| --- | --- | --- |
| Clustered B-tree, as in SQL Server rowstore | The table rows themselves, organized by the clustered key. | A lookup by this key reaches the row at the leaf. A range can read neighboring rows in key order. A table can have one clustered layout. |
| Nonclustered B-tree | Index keys, optional payload, and a row locator. | A lookup can cover the query from the leaf or follow the locator to get the remaining fields. A table can have several independent indexes. |

The row locator depends on the engine and table layout. SQL Server uses a physical row identifier for a heap and the clustered key for a clustered table. A wide clustered key can therefore increase the size of nonclustered indexes. PostgreSQL's B-trees are secondary indexes over a heap and use heap TIDs, including when the B-tree enforces a primary key. [SQL Server rowstore indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/clustered-and-nonclustered-indexes-described) · [PostgreSQL index storage](https://www.postgresql.org/docs/18/indexes-index-only-scans.html)

### PostgreSQL CLUSTER

`CLUSTER table_name USING index_name` rewrites the heap in an existing index's order. This can improve locality for range scans because nearby keys are more likely to refer to the same heap pages. The B-tree stays separate from the heap. Subsequent writes can erode the ordering. PostgreSQL remembers the chosen index for later reclustering, and the operation takes an `ACCESS EXCLUSIVE` lock, blocking reads and writes on that table while it runs. Use `ORDER BY` when the query requires ordered results. [PostgreSQL CLUSTER](https://www.postgresql.org/docs/18/sql-cluster.html)

## Which Indexes PostgreSQL Creates Automatically

For an ordinary table, PostgreSQL creates an index when a constraint requires one. A column's name and auto-generated values do not determine indexing.

| Declaration | Index created or obtained |
| --- | --- |
| `id bigint` or `id bigint NOT NULL` | None. An ordinary table without index-backed constraints starts with no user indexes. |
| `id bigserial` or `id bigint GENERATED ALWAYS AS IDENTITY` | None from the declaration alone. The sequence generates values. |
| `id bigint PRIMARY KEY` | PostgreSQL creates a unique B-tree on `id` and enforces `NOT NULL`. |
| `UNIQUE (email)` or `UNIQUE (tenant_id, email)` | PostgreSQL creates a unique B-tree over the declared key columns. |
| `FOREIGN KEY (customer_id) REFERENCES customers(id)` | No automatic index on `customer_id`. The referenced columns already need a qualifying unique index or key constraint. |
| `CHECK (...)` or `NOT NULL` | None from the constraint alone. |

Exclusion constraints also create a supporting index using their specified access method. To verify what exists, list the table's indexes via `pg_indexes` or `\d` in `psql`. A primary key or unique constraint already supplies its backing index. Creating the same index again adds maintenance work. [PostgreSQL constraints](https://www.postgresql.org/docs/18/ddl-constraints.html) · [Identity columns](https://www.postgresql.org/docs/18/ddl-identity-columns.html)

```sql
CREATE TABLE index_demo (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email text UNIQUE,
    customer_id bigint
);

-- Two indexes, one for the primary key and one for email.
SELECT indexname, indexdef
FROM pg_indexes
WHERE schemaname = current_schema() AND tablename = 'index_demo'
ORDER BY indexname;
```

## Choosing a Single-Column Index

B-trees support equality and ordered comparisons, such as `=`, `<`, `>=`, `BETWEEN`, `IN` and `IS NULL`. They can also support some prefix searches such as `LIKE 'foo%'` with the appropriate collation or operator class. A leading wildcard gives the tree no ordered prefix to seek to. A query on `lower(email)` can use a B-tree on that expression. [B-tree operators](https://www.postgresql.org/docs/18/indexes-types.html#INDEXES-TYPES-BTREE) · [Expression indexes](https://www.postgresql.org/docs/18/indexes-expressional.html)

| Workload | What to check |
| --- | --- |
| Equality lookup on a unique email or identifier | Usually few rows match. A unique index can enforce the rule too. |
| Join or lookup by a foreign key | Check inner-side lookups and parent deletes or updates. PostgreSQL does not automatically index referencing foreign-key columns. |
| Timestamp range | A narrow range can find few rows. A broad range can make a sequential scan cheaper. |
| Boolean near 50/50, returning full rows | A standalone index usually finds too many scattered rows to save much. Ordering, an index-only scan, or a small limit can change the cost. |
| Boolean with a rarely queried value that matches few rows | If that query matters, test a full index or a partial index for the rare side. |
| Enum or status | Inspect the frequency of each value, including any skew within a tenant. The number of possible values alone gives little guidance. |
| Rarely used, frequently updated column | Read savings may not justify maintenance and lost opportunities for HOT updates. |

**Cardinality** counts different values. **Predicate selectivity** is the matching fraction. A boolean `is_failed` can have just two values, yet `WHERE is_failed` can match only 0.1% of rows. The opposite predicate matches nearly the whole table. The planner uses estimated row counts, locality, row width, and cost settings to compare scans. There is no universal percentage cutoff. [Planner statistics](https://www.postgresql.org/docs/18/planner-stats.html) · [Foreign keys](https://www.postgresql.org/docs/18/ddl-constraints.html#DDL-CONSTRAINTS-FK)

### Rare status with ordered retrieval

Set up a `tasks` table in a scratch database to run the examples in order. About one percent of rows are pending, so the partial B-tree can keep a small subset ordered by creation time.

```sql
CREATE TABLE tasks (
    id bigint PRIMARY KEY,
    tenant_id int NOT NULL,
    status text NOT NULL,
    created_at timestamptz NOT NULL
);

INSERT INTO tasks (id, tenant_id, status, created_at)
SELECT n, 1 + n % 50,
       CASE WHEN (n / 50) % 100 = 0 THEN 'PENDING' ELSE 'DONE' END,
       TIMESTAMPTZ '2026-10-01 00:00:00+00' + n * INTERVAL '1 minute'
FROM generate_series(1, 100000) AS g(n);

CREATE INDEX tasks_pending_created_idx
ON tasks (created_at, id)
WHERE status = 'PENDING';

SELECT id
FROM tasks
WHERE status = 'PENDING'
ORDER BY created_at, id
LIMIT 100;
```

The query can use the index predicate to restrict the data, and use the keys for ordering. Apply the same design to a boolean when one useful value represents a small subset. The planner must prove that the query implies the partial predicate. A generic plan for `WHERE status = $1` cannot assume that `$1` is `'PENDING'`. [Partial indexes](https://www.postgresql.org/docs/18/indexes-partial.html)

## Composite B-trees

A composite B-tree uses the same page structure as a single-column one. Each leaf data tuple contains **all key columns together**, plus a heap TID or an eligible posting list for duplicates of the **whole key**. It does not create a separate tree for each column or tenant. Internal pivots can omit trailing key fields when a shorter prefix separates the pages. `INCLUDE` columns are leaf payload and are omitted from internal pivots. [Multicolumn indexes](https://www.postgresql.org/docs/18/indexes-multicolumn.html) · [Suffix truncation and covering indexes](https://www.postgresql.org/docs/18/indexes-index-only-scans.html)

### Diagram: physical ordering of a composite key

For `(tenant_id, priority, created_at)` in ascending order, compare the tenant first, then priority within a tenant, then time within a tenant and priority. The following leaves happen to split between tenants. Real page boundaries depend on size and insert history and can split a single prefix group.

```mermaid
flowchart TB
    parent["Internal page<br/>pivot separating tenant 7 from tenant 9"]
    a["Leaf A · keys and heap TIDs<br/>(7, 1, 09:00) → (42, 3)<br/>(7, 1, 11:00) → (9, 7)<br/>(7, 2, 08:00) → (42, 6)"]
    b["Leaf B · keys and heap TIDs<br/>(9, 1, 08:00) → (16, 2)<br/>(9, 1, 10:30) → (3, 4)<br/>(9, 2, 09:00) → (25, 5)"]
    sought["tenant_id = 7 AND priority = 1<br/>Seek to the first (7, 1, time) and stop at (7, 2, 08:00)"]
    parent --> a
    parent --> b
    a <-->|leaf scan order| b
    sought -.-> a
```

`(7, 2, 08:00)` follows `(7, 1, 11:00)` because priority is compared before time. A search on `priority = 1` alone needs matches from both tenant groups. The two matches for a prefix share an ordered interval even if they sit on different physical pages.

### Leftmost prefix, ranges, and gaps

For `INDEX (a, b, c)`, leading equality predicates and a range on the first key without equality delimit the conventional scan interval. Later predicates may be checked within the index and save heap visits while still requiring a broad leaf scan.

| Query predicate | Expected navigation |
| --- | --- |
| `a = 7` | Seek to the start of the `a = 7` interval. |
| `a = 7 AND b = 1` | Seek directly into the narrower `(7, 1)` interval. |
| `a = 7 AND b = 1 AND c >= t` | Use both equalities and the time lower bound. |
| `a = 7 AND b >= 2 AND c >= t` | The leading equality and `b` range bound the conventional scan. `c` can reject entries within that range. |
| `a = 7 AND c >= t` | The `a` prefix helps. Matching `c` ranges occur separately within each `b` group. |
| `b = 1` | A conventional scan lacks a selective leading bound. A full index scan, skip scan, or a different plan may win. |

**Skip scan in PostgreSQL 18.** PostgreSQL can run repeated B-tree searches by supplying missing leading equalities internally, for example searching `(a = 1, b = 20)` and `(a = 2, b = 20)` for `WHERE b = 20`. This can be effective with few distinct leading values and selective later conditions. With many leading groups, repeated seeks can cost more than a scan or a separate `(b)` index. Skip scan can also skip within a bounded interval when later predicates make that profitable. [PostgreSQL 18 multicolumn indexes](https://www.postgresql.org/docs/18/indexes-multicolumn.html)

### How to choose columns and direction

| Dominant query pattern | Candidate | Why |
| --- | --- | --- |
| Tenant and status equality, time range, newest first | `(tenant_id, status, created_at DESC, id DESC)` | Seek by both equalities, then scan in time order. `id` makes timestamp ties deterministic. |
| Tenant timeline across all statuses | `(tenant_id, created_at DESC, id DESC)` | Fix tenant, then scan one time-ordered stream. Putting `status` between tenant and time would group rows by status first. |
| Pending jobs across tenants, oldest first | `(created_at, id) WHERE status = 'PENDING'` | Keep a small ordered subset without a leading tenant. |
| Global time range, many tenants | `(created_at)` | Time is the leading bound for this query. |
| Both `a` and `b` queried independently, plus occasional combined filters | Consider separate indexes on `a` and `b` | Each single-column lookup has a leading key. PostgreSQL can combine them with a bitmap when useful. |

- Choose equality keys that common queries supply together. Put the equality key used alone first when it should also support that workload. With equality on both keys, either order can seek to the pair. The textual order of `WHERE` conditions is irrelevant.
- Put the range or requested ordering where the fixed prefix allows it to narrow the scan. A selective predicate on a later key can be useful even when it cannot reduce the scanned interval.
- Match mixed sort directions and null ordering. A backward scan reverses every key's direction and null order. An ascending `(a, b)` index can satisfy `ORDER BY a DESC, b DESC` with compatible null ordering. A sort such as `ORDER BY a ASC, b DESC` across varying `a` values typically needs a mixed-direction index for a fully ordered scan.
- Keep the key narrow. Add stable output-only columns with `INCLUDE` when covering the query is worth the extra leaf space. A narrower prefix index can still be cheaper for some workloads, so measure before dropping it. [Index ordering](https://www.postgresql.org/docs/18/indexes-ordering.html) · [Combining indexes](https://www.postgresql.org/docs/18/indexes-bitmap-scans.html)

```sql
CREATE INDEX tasks_tenant_status_latest_idx
ON tasks (tenant_id, status, created_at DESC, id DESC);

SELECT id, created_at
FROM tasks
WHERE tenant_id = 42
  AND status = 'PENDING'
  AND created_at >= TIMESTAMPTZ '2026-10-01 00:00:00+00'
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

A unique composite index enforces uniqueness of the **combination**, for example `UNIQUE (tenant_id, external_id)` allows the same external ID in two tenants. `INCLUDE` columns do not participate in uniqueness. PostgreSQL normally treats nulls as distinct in unique indexes. Use `NULLS NOT DISTINCT` when nulls should count as equal. [Unique indexes](https://www.postgresql.org/docs/18/indexes-unique.html)

## Write Costs and Page Maintenance

- Inserts add leaf entries. If there is not enough space after eligible cleanup or deduplication, PostgreSQL splits the page, updates sibling links, and adds a downlink to the parent. A split can cascade up to the root and add one tree level.
- An update creates a new heap version. A HOT update can avoid new B-tree entries when indexed columns are unchanged and the new version fits on the same heap page. A non-HOT update can add entries even to indexes whose key value stayed the same.
- Obsolete index entries can coexist with newer versions until safe cleanup. Vacuum removes entries for versions no transaction needs. B-tree cleanup can also avoid some imminent splits. Wider keys, wide `INCLUDE` payload, and unnecessary indexes increase storage, cache pressure, and write work. [B-tree maintenance](https://www.postgresql.org/docs/18/btree.html#BTREE-IMPLEMENTATION) · [HOT updates](https://www.postgresql.org/docs/18/storage-hot.html)

## Verify the Plan and Inspect Real Pages

```sql
ANALYZE tasks;

EXPLAIN (ANALYZE, BUFFERS)
SELECT id, created_at
FROM tasks
WHERE tenant_id = 42 AND status = 'PENDING'
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

Check which clauses appear in `Index Cond` versus `Filter`, whether there is a sort, and how many rows and buffers the plan touches. An `Index Cond` on a trailing key can save heap visits without restricting the scan to a narrow interval. Check `Heap Fetches` for index-only plans. `EXPLAIN ANALYZE` executes the statement, including writes for DML. [Using EXPLAIN](https://www.postgresql.org/docs/18/using-explain.html)

On a test database with the `pageinspect` extension installed and appropriate privileges, read the index metapage, then list its leaf pages and inspect one. Page numbers depend on the actual index. Populate the table before inspection.

```sql
SELECT root, level FROM bt_metap('tasks_tenant_status_latest_idx');

SELECT blkno, live_items, btpo_prev, btpo_next
FROM bt_multi_page_stats('tasks_tenant_status_latest_idx', 1, -1)
WHERE type = 'l' OR (type = 'r' AND btpo_level = 0);

-- Use a leaf block number returned above in place of 1 when needed.
SELECT itemoffset, itemlen, data, htid, tids
FROM bt_page_items('tasks_tenant_status_latest_idx', 1);
```

`data` shows encoded entry bytes. For an ordinary leaf data item, `htid` identifies the heap tuple. For a posting list, `tids` exposes the array of heap TIDs. A page's high key can also appear among the inspected items. [pageinspect B-tree functions](https://www.postgresql.org/docs/18/pageinspect.html#PAGEINSPECT-BTREE-FUNCS)

## Best Practices

- Design for actual filter, join, and sort patterns. Test representative values and row distributions before and after changing indexes.
- Prefer a small number of narrow indexes that serve important workloads. Compare the benefit of covering or partial indexes with write cost.
- For a live PostgreSQL table, `CREATE INDEX CONCURRENTLY` permits writes during the build but can take longer and wait for transactions. Run it outside a transaction block. A failed build can leave an invalid index. [CREATE INDEX](https://www.postgresql.org/docs/18/sql-createindex.html)

## Common Pitfalls

- Assuming a primary-key index dictates the heap's physical order.
- Assuming `(a, b)` makes `b` globally ordered, or putting a status column before time in a query that needs chronological output across statuses.
- Skipping boolean or enum columns based only on cardinality, or creating an index for every field without checking the workload.
- Expecting a covering index to eliminate heap reads on pages whose all-visible bits are clear.

## Interview Questions

**Q: What exactly does a PostgreSQL B-tree leaf store?**

**A:** Each data entry stores the indexed key, optional included payload, and a heap TID. Eligible repeated keys can share an entry with a list of TIDs. The heap stores the full row versions.

**Q: How does an index find a heap row?**

**A:** Pivot keys guide the search to a leaf. Its TID identifies a heap block and item slot. The executor checks whether the row version is visible to the query.

**Q: Can `(a, b, c)` efficiently handle `WHERE a = ... AND c >= ...`?**

**A:** The `a` prefix limits the interval. The matching `c` ranges are grouped by `b`, so a conventional scan may read more entries than an index on `(a, c)`. PostgreSQL 18 can consider skip scan when repeated seeks are cheaper.

**Q: Should the highest-cardinality key always come first?**

**A:** No. Choose the key order from common equality prefixes, range conditions, and required ordering. A low-cardinality status can be useful in a composite or partial index.

**Q: When does a covering index still visit the heap?**

**A:** When the referenced heap page is not marked all-visible. PostgreSQL needs the heap to check visibility even if the index supplies all requested values.

**Q: Is a PostgreSQL primary-key index clustered?**

**A:** It is a separate unique B-tree whose leaves point to heap tuples. `CLUSTER` can reorder the heap once using that index. Later writes do not maintain that order.

**Q: Does an `id` column get indexed automatically?**

**A:** A `PRIMARY KEY` or `UNIQUE` declaration creates the backing index. An ordinary `id`, `serial`, or identity declaration by itself creates no index.
