# Spill to disk and statement limits

Read this file when a query spills, when a hash join runs as a nested loop, or
when a statement fails with a limit error: `CADB0549`, `CADB0536`, `CADB0507`,
`CADB0556`, `CADB0557`, `CADB0558`, `CADB0560`, `CADB0561`, `CADB0562`,
`CADB0563`, `CADB0564` or `CADB0413`.

## Spill to disk

Spill is on by default on the server (`spill_enabled: true`). It is off in the
browser playground, because its file system is in memory. An operator works in
memory until its buffer passes `spill_threshold_rows` or
`spill_threshold_bytes`. Then it writes temporary files under
`{data_dir}/tmp/spill/`.

A spilled query trades memory for disk I/O. It is slower than the same query in
memory. Queries below the thresholds create no spill file. To measure the
in-memory path, set `spill_enabled` to `false`.

### What spills

| Operator | Spill behavior |
| --- | --- |
| `ORDER BY` sort | External merge sort |
| Hash join | Grace or hybrid hash join over spill files (`ran=grace-hash`) |
| `GROUP BY` | Hash-partitions rows by group key, then aggregates one partition at a time |
| `SELECT DISTINCT`, `UNION` | Hash-partitions rows, then removes duplicates one partition at a time |
| `INTERSECT`, `EXCEPT` (also `ALL`) | Hash-partitions both inputs, then combines each pair in memory |
| Window functions | External sorts and partition buffers |
| Derived tables, subqueries, computed-once CTE rows, recursive work tables | A spill buffer that is read again |
| `DELETE` and `UPDATE` match sets | A spill buffer that the change phase reads back |

These never spill: a simple scan, `UNION ALL`, a global aggregate such as
`COUNT(*)` with no `GROUP BY`, a streaming `DISTINCT` over an ordered index,
and a merge join.

- Spill applies to one operator. It is not a memory budget for a whole query.
- A window function keeps the arguments, sort values and results of the current
  partition in memory, even with spill on.
- `jsonb_agg` and `jsonb_object_agg` states count their bytes as they grow. A
  spill by bytes can happen with few groups.
- GIN scans use the spill thresholds to cap their candidates, also with spill
  off. Past the cap, the query continues as a table scan with the same filter.
- A spilled `GROUP BY ... ORDER BY COUNT(...) DESC LIMIT n` with `top_k` in the
  plan can skip spill partitions that cannot beat the n-th count. It still scans
  the input.

### Bounded sorts

An `ORDER BY` with `LIMIT` keeps only `LIMIT + OFFSET` candidates (`topk`) when
that number is within `spill_threshold_rows`. If the kept rows pass
`spill_threshold_bytes`, it changes to an external sort. A larger bound uses the
regular sort, which can spill, from the start.

### Settings

All are runtime settings with node scope. Change them with
`SET CLUSTER SETTING`.

| Setting | Default | Meaning |
| --- | --- | --- |
| `spill_enabled` | `true` | Main switch. `false`: no operator spills |
| `spill_threshold_rows` | `500000` | Rows one operator holds before it spills |
| `spill_threshold_bytes` | `268435456` (256 MiB) | Estimated bytes one operator holds before it spills. `0` or less removes the byte limit |
| `spill_merge_fan_in` | `16` | Spill runs read at once in a merge pass |
| `spill_max_total_bytes` | `8589934592` (8 GiB) | All spill files on the node. `0` or less removes the limit |
| `spill_max_frame_bytes` | `268435456` (256 MiB) | Largest record read from a spill file. A larger length means a corrupt file and `CADB0507` |
| `hash_join_max_build_rows` | `1000000` | With spill off only: largest hash build before a nested-loop fallback |
| `hash_join_max_build_bytes` | `1073741824` (1 GiB estimated) | With spill off only: same, by estimated bytes. `0` or less removes it |

### Hash joins with spill off

With `spill_enabled: false`, a hash build past `hash_join_max_build_rows` or
`hash_join_max_build_bytes` runs as a nested-loop join. A nested loop uses the
same limits for its right side. Past them, it reads the right side again for
each left row. Such a join slows down fast as both inputs grow.

- `EXPLAIN (ANALYZE)` shows `ran=nested-loop-fallback`. Plain `EXPLAIN` still
  shows `hash-join`.
- `SHOW ENGINE STATS` counts each fallback in `join.nested_loop_fallbacks`
  (source `camusdb`), from process start. The row appears while spill is off,
  or after a fallback.
- The server logs a warning with the database and the build size, at most once
  per minute.
- Fix: turn spill on, filter the build side, or index the right join key.

### Spill errors

The statement fails and its spill files are deleted. A spilling `DELETE` or
`UPDATE` changes no rows.

| Error | Cause | Action |
| --- | --- | --- |
| `CADB0549` SpillLimitExceeded | A spill write would pass `spill_max_total_bytes` on the node, for all spilling queries together | Add `LIMIT`, an index for the order, or a filter |
| `CADB0536` InsufficientDiskSpace | A spill write would go below `min_free_disk_bytes` | Free disk space |
| `CADB0507` SpillStorageUnavailable | A spill file could not be created or opened | Fix `data_dir` permissions or space. CamusDB does not fall back to unbounded memory |

## Statement timeout

```sql
SET CLUSTER SETTING statement_timeout_ms = 30000;
```

- `statement_timeout_ms` is off by default (`0`). It is a runtime cluster
  setting. It applies from the next statement.
- A statement past the limit fails with `CADB0562 StatementTimeout`. An
  autocommit statement rolls back. In an explicit transaction, the transaction
  becomes rollback-only. Roll it back before you retry.
- Each automatic retry of a Serializable autocommit statement gets a new
  deadline.
- It covers reads and writes, including the query of `CREATE TABLE ... AS SELECT`.
  A commit, and schema DDL such as an index backfill, can run past it.
- A timeout does not make the query faster. Find the full scan, spill or
  nested-loop rescan with `EXPLAIN (ANALYZE)`.

## Request and statement limits

These are runtime settings. `0` or less turns a limit off.

| Setting | Default | Error | What counts |
| --- | --- | --- | --- |
| `max_buffered_result_rows` | `1000000` | `CADB0556` | Rows of one buffered response |
| `max_buffered_result_bytes` | `268435456` (256 MiB) | `CADB0556` | Estimated memory of one buffered response |
| `max_statement_bytes` | `8388608` (8 MiB) | `CADB0557` (HTTP 413) | Inline SQL text. Bound parameter values do not count |
| `max_open_explicit_transactions` | `10000` | `CADB0558` (HTTP 503) | Open explicit transactions per node |
| `cluster_activity_max_concurrent_fan_outs` | `8` | `CADB0558` | Concurrent `SHOW CLUSTER QUERIES` and `SHOW CLUSTER CONNECTIONS` |
| `max_tables_per_statement` | `64` | `CADB0564` | Relations one statement reads |
| `max_table_function_rows` | `5000000` | `CADB0561` | Rows one read of a function in `FROM` produces |
| `max_recursive_cte_iterations` | `10000` | `CADB0560` | Recursive steps that produce rows |
| `max_recursive_cte_rows` | `10000000` | `CADB0560` | Output rows of one recursive CTE run, seed included |

### Buffered results (`CADB0556`)

- A buffered `/execute-sql-query` or `/query` response is checked before the
  commit. A statement over a cap rolls back, including a write with `RETURNING`.
- Ordinary streaming reads (`/execute-sql-query-stream`, the gRPC query stream)
  bypass the caps. A write with `RETURNING` and a locking read buffer their rows
  before an autocommit, so they can reach the caps on a streaming endpoint too.
- The byte estimate counts in-memory overhead and strings at two bytes per
  character. It is not the JSON size.
- Fix: stream the read, or page with `LIMIT` and `OFFSET`.

### Tables per statement (`CADB0564`)

- The count includes the tables of subqueries and view bodies, functions in
  `FROM`, and the target table of an `UPDATE` or `DELETE`.
- Repeated references count separately. A derived table counts as at least one
  relation, even when it reads no table.
- Split the statement, or raise the setting.

### Table functions (`CADB0561`)

- The count covers `generate_series`, the JSON table functions and extension
  table functions. It includes rows that `WHERE` removes later.
- A join that reads the function again starts a new count.
- A `LIMIT` that stops the read early prevents the error. A `LIMIT` after a sort
  or an aggregate cannot stop the read: `COUNT(*)` over a huge series fails.
- A retry with the same input fails again. Narrow the arguments.

### View expansion (`CADB0563`)

`CADB0563 ViewComplexityLimitExceeded` names the setting that was passed.

| Setting | Default | Scope |
| --- | --- | --- |
| `max_view_expansion_depth` | `32` | Nesting depth of views over views |
| `max_view_expanded_relations` | `10000` | View references one statement expands. A view counts each time it is expanded |
| `max_view_expanded_nodes` | `2000000` | Syntax-tree nodes one statement expands. A write through a view counts too |
| `max_view_definition_bytes`, `max_view_definition_nodes`, `max_view_output_columns`, `max_view_direct_dependencies` | `1048576`, `200000`, `1600`, `1000` | One view body, checked at `CREATE` |

`0` or less turns each view limit off, except `max_view_expansion_depth`. A view
chain where each level reads the level below twice doubles at each level.
The tables of a view body also count against `max_tables_per_statement`. With
the defaults, that limit usually stops such a chain first.

### Nesting (`CADB0413`)

- A parse tree deeper than 1,000 levels fails with
  `CADB0413 StatementTooDeeplyNested`. Long `OR` or `AND` chains and long `IN`
  lists cost about `log2` of their length.
- The `WITH` queries of one statement can copy at most 250,000 parse nodes. A
  chain of small CTEs where each reads the previous one twice reaches it after
  about 13 steps.
- These limits cannot be changed. A retry fails again. Rewrite the statement.

Sources: https://camusdb.github.io/docs/spill-to-disk,
https://camusdb.github.io/docs/settings-reference (request resource limits,
statement timeout, query execution, schema limits),
https://camusdb.github.io/docs/engine-stats (join fallbacks),
https://camusdb.github.io/docs/http-api,
https://camusdb.github.io/docs/functions-set-returning (row limit),
https://camusdb.github.io/docs/views (size limits),
https://camusdb.github.io/docs/statement-nesting-limit,
https://camusdb.github.io/docs/json (GIN scans),
https://camusdb.github.io/docs/error-codes
