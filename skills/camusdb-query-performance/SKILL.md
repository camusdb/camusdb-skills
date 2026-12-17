---
name: camusdb-query-performance
description: Diagnoses and fixes slow CamusDB SQL queries. Covers SHOW STATEMENT STATS, SHOW SLOW QUERIES, SHOW QUERIES, SHOW INDEX USAGE, SHOW CLUSTER INDEX USAGE, EXPLAIN and EXPLAIN (ANALYZE) plans (table-scan, index-range-scan, index-only=true, gin-scan, topk, top_k, hash-join, merge-join, index-nested-loop-join, hash-semi-join, index-semi-join, anti-join, computed_once, estimate_trace, gather), SHOW STATISTICS FOR, ANALYZE TABLE, CREATE INDEX with INCLUDE or expressions, DROP INDEX, @{FORCE_INDEX=...}, {cache=...} result-cache hints and EVICT CACHE, AS OF SYSTEM TIME reads, correlated subqueries, WITH and WITH RECURSIVE CTEs, LATERAL joins, spill to disk, statement_timeout_ms and statement limits, distributed queries, SHOW RANGES, key-range sharding and SQL routing advice. Use when a CamusDB query is slow, a plan looks wrong, estimates differ from actual rows, a query does a full scan or spills, an index looks unused, or errors CADB0549, CADB0536, CADB0507, CADB0556, CADB0560, CADB0561, CADB0562 or CADB0564 appear.
---

# CamusDB query performance

This skill makes a slow CamusDB query fast. CamusDB has a rule-based planner
with cost-based passes on top. You read its choice with `EXPLAIN`, measure it
with `EXPLAIN (ANALYZE)`, and steer it with indexes, statistics, rewrites and
hints. Change one thing at a time and measure again.

## Workflow

Copy this checklist and work through it.

```text
- [ ] 1. Find the query; capture its exact SQL, parameters and table sizes
- [ ] 2. Run plain EXPLAIN and name the access path of every table
- [ ] 3. Run EXPLAIN (ANALYZE) and compare estimates with actuals
- [ ] 4. Check SHOW STATISTICS FOR each table; ANALYZE if stale or missing
- [ ] 5. Pick one fix: index, covering index, drop an index, rewrite, cache hint, historical read
- [ ] 6. Re-run EXPLAIN (ANALYZE) and compare counters with step 3
```

### 1. Capture the query

```sql
SHOW STATEMENT STATS LIKE '%orders%';   -- running totals per statement shape
SHOW QUERIES LIKE '%FROM orders%';      -- running now, with elapsed_ms and rows_returned
SHOW SLOW QUERIES LIKE '%orders%';      -- recent slow statements on this node
```

Start with `SHOW STATEMENT STATS` when you do not know which query to tune. It
finds a statement that is fast each time but runs often. The slow query log
never sees that statement.

| Column | Look for |
| --- | --- |
| `total_ms` | The statements that use the most node time |
| `rows_read`, `rows_returned` | Many rows read for few returned: a missing or unused index |
| `full_scans`, `spills` | Executions that read a whole relation or wrote a spill file |
| `plan_changes`, `last_plan` | A plan that changed between executions |
| `cv` | High means two regimes, such as a plan that changes. Rows sort by `cv`, highest first |

- Statement statistics are off by default. Run
  `SET CLUSTER SETTING statement_stats_enabled = true`. The next statement counts.
- The totals are cumulative: read twice and subtract. `sample_sql` is the first
  text seen, not the slowest.
- A moving `statement_stats.dropped` counter in `SHOW ENGINE STATS` means the table
  is full. Raise `statement_stats_max_shapes` (needs a restart).
- The slow query log is off by default. Run
  `SET CLUSTER SETTING slow_query_log_enabled = true` (threshold
  `slow_query_log_threshold_ms`, default 1000). In a row, read `full_scan`,
  `spilled`, `rows_read` and `rows_returned`.
- With authentication on, `SHOW STATEMENT STATS`, `SHOW SLOW QUERIES` and
  `SHOW INDEX USAGE` need a superuser or `MONITOR ON *.*`. `MONITOR` masks the literals
  of other users as `?`. All are node-local and in memory only.
- `SHOW CLUSTER QUERIES` lists every node. Past
  `cluster_activity_max_concurrent_fan_outs` it fails with `CADB0558`. Retry it.
- Stop a runaway read with `CANCEL QUERY '<query_id>'`. Only reads are
  cancellable. `KILL TRANSACTION '<transaction_id>'` rolls back an open
  transaction from `SHOW TRANSACTIONS`, such as an idle one that holds locks.
- `statement_timeout_ms` is off by default. When set, a longer statement fails
  with `CADB0562`.

### 2. Read the plan

```sql
EXPLAIN SELECT id, total FROM orders WHERE customer_id = 42 ORDER BY total DESC LIMIT 10;
```

Plain `EXPLAIN` builds the plan and does not run the query. Two exceptions read
storage: an uncorrelated subquery runs once during planning, and the join planner
can read a small filtered dimension table. Rows come parent first; read from
the bottom row upward. `depth` gives each row's level (`0` is the root). Read
[references/explain-nodes.md](references/explain-nodes.md) for every node
name, detail field and informational row.

Answer these questions:

- Is the leaf `table-scan`, `index-lookup`, `index-range-scan`,
  `index-in-list` or `gin-scan`?
- Is there a `filter` above the scan? Those predicates are not index bounds.
- Is there a `sort`? Then no index supplies the order. A `topk` is a sort that a
  `LIMIT` bounds.
- Does the `aggregate` show `top_k=[...]`? Then a grouped top k keeps fewer groups.
- Does the scan show `index-only=true`? Then the index covers the query.
- Which join algorithm runs, and which side is `build=`?

### 3. Measure

```sql
EXPLAIN (ANALYZE) SELECT id, total FROM orders WHERE customer_id = 42 LIMIT 10;
```

`EXPLAIN (ANALYZE)` executes the full query and drains it. Extra columns:
`actual_rows`, `rows_read`, `actual_time_ms`, `kv_lookups`, `kv_scan_entries`,
`estimate_trace`. Each operator has its own `actual_time_ms`. It includes the
time of its inputs, so subtract the child's time to find the slow step.

**Warning: `EXPLAIN (ANALYZE)` of `SELECT ... FOR UPDATE` takes real row locks**
until the transaction ends, and `NOWAIT` can fail it with `CADB0555`. Roll back
after you measure. Plain `EXPLAIN` of it takes no lock.

| Signal | Meaning |
| --- | --- |
| `rows_read` ≫ `actual_rows` on a scan | The filter rejects most rows. Index the filter columns. |
| `estimated_rows` far from `actual_rows` | Statistics are missing or stale. Read `estimate_trace` for the rule and inputs, then go to step 4. |
| `rows_read = 0` on an index scan | Covered read. No primary-row fetch. |
| High `kv_scan_entries` on `table-scan` | Full scan. Look for a usable index. |
| `ran=nested-loop-rescan` on a join | Right side reread for each left row. Index the right join key. |
| `hash-semi-join` with many inner rows | No index on the inner key, or the hash was cheaper. |
| `ran=grace-hash` on a join | Hash join spilled to disk. |

### 4. Check statistics

```sql
SHOW STATISTICS FOR orders;
ANALYZE TABLE orders;
```

- `histogram_buckets` or `distinct_count` is `NULL`: `ANALYZE` has not collected
  that column. The planner uses fixed fallback selectivity.
- `last_analyzed` is `NULL`: never analyzed. The cost-based access-path pass
  stays off for this table.
- `stale_mutations` near `estimated_rows`: distributions are old.
- Run `ANALYZE TABLE` after a bulk load, a `TRUNCATE` and refill, or a big
  change in data distribution. It reads the whole table.
- Automatic analyze is on by default. It re-analyzes when mutations reach
  `0.20 × row_count + 500`. It sweeps every 60 s.
- Statistics are cached per node. Run `SHOW STATISTICS` on the node that ran
  `ANALYZE`. Another node plans with its older copy until it reloads them.
- Estimates still wrong with fresh statistics? The cost model is the limit.
  Change the query or the index, not the statistics.

### 5. Fix

**Index the filter, join and sort columns.** Equality columns go first, then
one range column:

```sql
CREATE INDEX orders_customer_created_idx ON orders (customer_id, created_at DESC);
```

**Cover a hot read.** `INCLUDE` adds payload columns. The scan then fetches no
primary row:

```sql
CREATE INDEX orders_customer_idx ON orders (customer_id) INCLUDE (status, total);
SELECT customer_id, status, total FROM orders WHERE customer_id = 42;
```

**Index a computed value.** Write the same expression in the query and the index:

```sql
CREATE UNIQUE INDEX users_lower_email ON users ((lower(email)));
SELECT id FROM users WHERE lower(email) = 'alice@example.com';
```

The scan detail shows `expressions=[...]`. Expression keys have no statistics.
Joins and streaming `GROUP BY` or `DISTINCT` do not use them.

**Match the sort direction.** CamusDB scans an index forward only.
`ORDER BY created_at DESC` needs an index declared `created_at DESC`.

**Bound the result.** Add `LIMIT`. An ordered index scan can then stop early.
Without such an index, `topk` still bounds memory but reads every candidate.

**Drop an unused index.** An index that no statement reads still costs writes:

```sql
SHOW CLUSTER INDEX USAGE FROM orders;   -- one row per index and node
DROP INDEX orders_legacy_ref_idx ON orders;
```

- Drop only when `reads` and `constraint_reads` are 0 and `writes` is not 0 on every
  node. Check that no row has an `error`, that `counting` is true on all, and that the
  latest `tracked_since` covers the workload. A restart resets the counts.
- Do not drop a unique index or a primary key because `reads` is 0. It enforces
  a constraint. Think of jobs that run monthly. Plain `EXPLAIN` adds no count.

**Rewrite.** An `IN`, `NOT IN`, `EXISTS` or `NOT EXISTS` subquery can run as a semi-join
or an anti-join, with a hash table or with index probes. Keep it a direct `AND`
condition of the `WHERE`, not under `OR` or `NOT`. Index the inner key column when the
outer side is small. Use qualified names in joins.

- Other uncorrelated subqueries run once. Other correlated ones, a correlated `IN`
  included, run per outer row. See
  [references/planner-rules.md](references/planner-rules.md#subqueries).
- A column in an `IN` list, such as `IN (preferred_status, 'pending')`, makes
  the list per row. It is not an index seek.
- A CTE read twice or more is computed once, in full, even under a reader's
  `LIMIT`. Write `AS NOT MATERIALIZED` when a reader needs only part of it.
- A `LATERAL` source runs per left row, as a nested loop in the written order.
  Filter the left side first. Give a `WITH RECURSIVE` walk a stopping predicate.
  See [references/planner-rules.md](references/planner-rules.md#with-queries).

**Cache a repeated single-table read.**

```sql
SELECT id, total FROM orders {cache=recent_orders, ttl=30s} WHERE status = 'paid';
```

Read [references/result-cache.md](references/result-cache.md) before you add a
hint. It works only in autocommit mode, for one table, per node.

**Read the past for reports.** A historical read blocks no writer:

```sql
SELECT player_id, score FROM leaderboard AS OF SYSTEM TIME '-10s'
ORDER BY score DESC LIMIT 100;
```

Put the clause once, on the outer query. In a subquery or a CTE body it fails
with `CADB0409`. A timestamp older than the retained history fails with
`CADB0847 SnapshotTooOld`. A retry at the same timestamp fails again. Pick a
newer timestamp.

**Index a JSONB filter.** Use a GIN index for `@>`, `?`, `?|`, `?&` and
`->> 'k' = text`. Other forms and joins do not use it:

```sql
CREATE INDEX events_payload_gin ON events USING GIN (payload);
```

**Test an index choice.** Force it, measure, then remove the hint:

```sql
SELECT id, name FROM robots@{FORCE_INDEX=robots_year_idx} WHERE year >= 1980;
```

When the predicate can bound the named index, that bounded scan is the plan, even
when it is slower. When it cannot, the automatic choice runs. A name that is not an
index of the table fails with `CADB0405`. Read
[references/planner-rules.md](references/planner-rules.md) to predict the choice.

### 6. Confirm

Re-run the same `EXPLAIN (ANALYZE)`. Compare `rows_read`, `kv_scan_entries`,
`kv_lookups` and root `actual_time_ms` with step 3. Keep the fix only when the
counters drop. Repeat with production-like data and statistics.

## Key rules

- **Unique equality is a point lookup.** `index-lookup` on `~pk` or a `UNIQUE`
  index reads one row. A non-unique equality is an `index-range-scan`.
- **Any index column type can serve an equality.** A value with no successor
  still seeks the index. The cost model can still pick a full scan.
- **Pattern predicates never drive an index.** `LIKE`, `ILIKE`, `~`, `~*`,
  `!~`, `!~*` are residual filters. The histogram still prices `LIKE`, `ILIKE`.
- **A predicate on an `INCLUDE` column is a filter**, not an index bound.
- **`IS NULL` can seek** an ordered non-unique index. A unique index cannot serve it,
  and `IS NOT NULL` is a filter.
- **Keep an indexed column outside the calculation.**
  `created_at > now() - INTERVAL '7 days'` can use an index range.
  `created_at + INTERVAL '7 days' > now()` cannot.
- **Composite indexes work left to right.** Skipping the leading column can
  make the index unusable.
- **Cost-based passes need statistics.** `cost_based_access_path_enabled`
  needs an analyzed table. `cost_based_join_order_enabled` needs loaded row
  counts and handles up to 30 tables. Past 2,000,000 costed steps it takes a
  greedy order.
- **`UPDATE` and `DELETE` scans use the heuristic path.** This keeps lock ranges
  small.
- **The plan cache is off by default** (`plan_cache_enabled: false`). When on,
  it reuses decisions across literal values. A fresh `ANALYZE` makes the next
  lookup on that node plan again. `EXPLAIN` never reads the plan cache.

## Spill and statement limits

Spill to disk is on by default (`spill_enabled: true`). It is off in the
browser playground. One operator spills past `spill_threshold_rows` (500,000) or
`spill_threshold_bytes` (256 MiB). A spill trades memory for disk I/O. An index
that supplies the order removes the sort. With spill off, a hash build past
`hash_join_max_build_rows` or `hash_join_max_build_bytes` runs as a nested loop.
Read [references/spill-and-limits.md](references/spill-and-limits.md) for what
spills, each setting and what each limit counts.

| Error | Cause | Action |
| --- | --- | --- |
| `CADB0549` SpillLimitExceeded | Spill files passed `spill_max_total_bytes` (8 GiB) on the node | Add `LIMIT`, an index for the order, or a filter |
| `CADB0536` InsufficientDiskSpace | A spill write would pass `min_free_disk_bytes` | Free disk space |
| `CADB0507` SpillStorageUnavailable | A spill file could not be created | Fix `data_dir` permissions or space |
| `CADB0556` ResultSetTooLarge | A buffered response passed 1,000,000 rows or 256 MiB | Stream the read, or page with `LIMIT` and `OFFSET` |
| `CADB0557` StatementTooLarge | Inline SQL text passed 8 MiB | Bind the values as parameters |
| `CADB0558` ConcurrencyLimitExceeded | Explicit transactions or cluster fan-outs at their cap | Retry after a back-off |
| `CADB0560` RecursiveQueryLimitExceeded | A recursive CTE passed 10,000 steps or 10,000,000 rows | Add a stopping predicate |
| `CADB0561` TableFunctionRowLimitExceeded | One read of a function in `FROM` passed 5,000,000 rows | Narrow its arguments |
| `CADB0562` StatementTimeout | The statement ran past `statement_timeout_ms` | Fix the plan. In a transaction, roll back first |
| `CADB0563` ViewComplexityLimitExceeded | A view expansion passed the view limit named in the message | Flatten the view chain |
| `CADB0564` TooManyTablesInStatement | More relations than `max_tables_per_statement` (64) | Split the statement |
| `CADB0413` StatementTooDeeplyNested | 1,000 nesting levels, or 250,000 parse nodes copied by `WITH` | Reduce nesting or CTE reuse |

## Clusters

Distributed execution is off by default. It needs `key_range_sharding: true`
and `distributed_query_execution: true`. Only full scans of primary rows split
into fragments. Read [references/distributed-execution.md](references/distributed-execution.md)
for `gather`, broadcast joins, `SHOW RANGES`, parallel scans and routing advice.

## Common mistakes

- Writing `EXPLAIN ANALYZE SELECT ...`, or adding `VERBOSE`, `BUFFERS` or
  `FORMAT JSON`. Write `EXPLAIN (ANALYZE) SELECT ...`. Unknown options fail with
  `CADB0400`. Valid options are `LOGICAL`, `PHYSICAL`, `ANALYZE`.
- Running `EXPLAIN` on `UPDATE` or `DELETE`. `EXPLAIN` accepts a `SELECT` only,
  including a set operation and `FOR UPDATE`. Explain the equivalent
  `SELECT ... WHERE`.
- Using CockroachDB `STORING (...)` or `table@index`, or MySQL `USE INDEX`.
  Write `INCLUDE (...)` and `table@{FORCE_INDEX=index}`.
- Declaring a `DESC` key on a `STRING` or `BYTES` column. CamusDB rejects it with
  `CADB0400`.
- Trusting `estimated_cost` as milliseconds. It is unitless model work.
- Adding a cache hint to a join, a view read or inside `BEGIN ... COMMIT`. It has
  no effect.
- Putting a correlated subquery in `HAVING`, `JOIN ON`, `ON CONFLICT DO UPDATE`
  or a grouped, aggregate or windowed select list. It fails with `CADB0533`. A
  subquery in `ORDER BY` or `GROUP BY` fails with `CADB0400`.
- Writing `COUNT(DISTINCT x)`, `FULL OUTER JOIN`, `NATURAL JOIN` or
  `JOIN ... USING`. These are not supported. Rewrite the query.
- Expecting a `LIMIT` to cut the rows a window function reads. Filter in `WHERE`.
- Parameterizing a filter you want pushed to remote fragments. A parameter
  placeholder is not shippable, so the filter runs on the coordinator.

## References

- [references/explain-nodes.md](references/explain-nodes.md): read when
  interpreting any `EXPLAIN` or `EXPLAIN (ANALYZE)` row.
- [references/planner-rules.md](references/planner-rules.md): read when
  predicting index choice, sort elision, join algorithm, join order, subquery
  rewrites, CTE materialization, recursive CTE limits or `LATERAL` joins.
- [references/result-cache.md](references/result-cache.md): read before adding
  `{cache=...}` or using `EVICT CACHE`.
- [references/distributed-execution.md](references/distributed-execution.md):
  read for clusters, key-range sharding, `SHOW RANGES` and routing advice.
- [references/spill-and-limits.md](references/spill-and-limits.md): read when a
  query spills, a hash join falls back to a nested loop, or a limit error or
  `CADB0562` appears.
- Public docs, under `https://camusdb.github.io/docs/`: `explain`,
  `query-planning`, `query-planner-internals`, `show-statistics`,
  `automatic-analyze`, `sql-indexes`, `query-result-cache`, `spill-to-disk`,
  `query-activity`, `slow-query-log`, `statement-stats`, `index-usage`,
  `engine-stats`, `json`, `best-practices`, `time-travel-reads`,
  `joins-and-subqueries`, `sql-queries`, `sql-expression-syntax`,
  `sql-fromless-select`, `distributed-queries`, `data-types`,
  `functions-datetime`, `functions-set-returning`, `views`,
  `statement-nesting-limit`, `settings-reference`, `camusdb-dba` (a tool that collects
  this evidence over time).
