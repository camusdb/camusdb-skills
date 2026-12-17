# Observability reference

Read this file when you need the exact columns, settings, metric names, or
permissions of a CamusDB diagnostic tool.

## Contents

- Tool summary
- SHOW QUERIES and CANCEL QUERY
- SHOW CONNECTIONS
- SHOW TRANSACTIONS and KILL TRANSACTION
- SHOW SLOW QUERIES
- SHOW STATEMENT STATS
- SHOW INDEX USAGE
- SHOW ENGINE STATS
- SHOW PARTITIONS
- Storage health endpoint
- Node resource stats
- SHOW VARIABLES
- Operator dashboard
- Prometheus and OpenTelemetry
- CamusDB DBA
- Server log lines

## Tool summary

| Tool | Answers | Scope | Privilege (auth on) | Off by default |
| --- | --- | --- | --- | --- |
| `SHOW QUERIES` | What runs now, for how long | Node; `SHOW CLUSTER QUERIES` for all | None for your own rows; `MONITOR` or superuser for all | No |
| `SHOW CONNECTIONS` | Which client sockets are open, idle, or busy | Node; `SHOW CLUSTER CONNECTIONS` for all | None for your own rows; `MONITOR` or superuser for all | No |
| `SHOW TRANSACTIONS` | Which explicit transactions are open, also idle ones, and which hold locks | Node; `SHOW CLUSTER TRANSACTIONS` for all | None for your own rows; `MONITOR` or superuser for all | No |
| `CANCEL QUERY '<id>'` | Stops a running read | Any node forwards it | None for your own; superuser for others | No |
| `KILL TRANSACTION '<id>'` | Rolls back an open transaction and frees its locks | Any node forwards it | None for your own; superuser for others | No |
| `SHOW SLOW QUERIES` | Which statements crossed a threshold, and why | Node | `MONITOR` or superuser | Yes |
| `SHOW STATEMENT STATS` | Running totals per statement shape | Node | `MONITOR` or superuser | Yes |
| `SHOW INDEX USAGE` | Which indexes statements read and write | Node; `SHOW CLUSTER INDEX USAGE` for all | `MONITOR` or superuser | No |
| `SHOW ENGINE STATS` | Kahuna and Kommander metrics since process start | Node | `MONITOR` or superuser | No |
| `SHOW PARTITIONS` | Raft leaders, replicas, terms, follower lag | Node's view | `MONITOR` or superuser | No |
| `GET /v1/cluster/health` | Readiness, storage faults, leaderless and stalled partitions | Node | None; superuser for the details | No |
| `GET /v1/admin/stats` | Disk, CPU, memory, write watermark | Node | `MONITOR` or superuser | No |
| `SHOW VARIABLES` | Effective configuration and its source | Node | `MONITOR` or superuser (`CADB0517` otherwise) | No |
| Operator dashboard | Browser view, plus cancel and kill | Node; Activity can ask the cluster | Some views | No |
| Prometheus/OTel | History, alerting, traces | Each node | Protect the endpoint | Yes |

All `SHOW` statements above are node-local unless they say `CLUSTER`. Run them
against each node.

### What a MONITOR account sees

`GRANT MONITOR ON *.* TO ops;` gives an operator the diagnostics without access to
rows. `MONITOR` is valid on `*.*` only (`CADB0515` on another scope), and
`ALL PRIVILEGES` does not include it.

- It reads all the tools above, lists all databases and tables, and reads their catalog
  metadata. It can run plain `EXPLAIN` of a simple table query.
- The SQL text of other users has `?` in place of each literal, and no comments.
  `sample_sql` of `SHOW STATEMENT STATS` is always masked. A `LIKE` filter uses the
  masked text.
- `SHOW STATISTICS` shows `NULL` bounds for a table with no `SELECT` grant.
- It cannot read rows, run `EXPLAIN (ANALYZE)`, run `SHOW CREATE TABLE` without
  `SELECT`, or use `SHOW`, `SET`, or `RESET CLUSTER SETTING`.
- It can cancel or kill its own work only. An attempt on the work of another user
  returns `CADB0517`.

## SHOW QUERIES and CANCEL QUERY

```sql
SHOW QUERIES;
SHOW QUERIES LIKE '%FROM orders%';
SHOW CLUSTER QUERIES;
CANCEL QUERY 'b71a90e314-45';
CANCEL QUERY @id;   -- bound string parameter, can be prepared
```

| Column | Meaning |
| --- | --- |
| `query_id` | The id for `CANCEL QUERY`. Unique across the cluster. |
| `node` | Node running the statement. |
| `connection_id` | Links to `SHOW CONNECTIONS`. |
| `client_address` | Client IP. |
| `transport` | `http`, `grpc`, `grpc-stream`, or `embedded`. |
| `user_name` | Authenticated user, or `NULL` with auth off. |
| `database_name` | Context database. |
| `transaction_id` | Explicit transaction handle, when inside one. |
| `isolation` | Isolation level of the transaction. An autocommit statement shows the level of the transaction CamusDB makes for it. `NULL` for a server-level statement. |
| `kind` | Statement kind, such as `select`, `update`, `create_table`. |
| `phase` | `planning` before the first row, then `executing`. |
| `started_at` | UTC start. |
| `elapsed_ms` | Run time so far. |
| `rows_returned` | Rows the client has read so far. |
| `cancellable` | Whether `CANCEL QUERY` can stop it now. |
| `cancel_requested` | Whether a cancel is pending. |
| `sql` | Text, credentials masked, length-limited. |
| `error` | Set only in cluster forms when a node did not answer. |

Facts:

- Rows are oldest first. `SHOW QUERIES` lists itself.
- A row-returning statement stays listed until its cursor ends. A slow reader
  shows a growing `rows_returned`.
- Only reads (`SELECT`, `SHOW`, `EXPLAIN ANALYZE`) are cancellable. They stop at
  the next row boundary. Writes and schema changes run to commit or rollback.
- The cancelled client gets `CADB0554` (HTTP 409). Buffered rows may still
  arrive first. In an explicit transaction, roll back after it.
- `CANCEL QUERY` doesn't stop a running inline C# call. The call budget stops
  it. `statement_timeout_ms` bounds the whole statement.
- Over HTTP, send `CANCEL QUERY` to `/execute-sql-non-query`.
- An id can be a bound string parameter (`CANCEL QUERY @id`). An unbound or
  non-string value returns `CADB0400`.
- Not listed, and `CANCEL QUERY` can't stop them: row operations with no SQL text
  (`/query`, `/insert`, `/update`, `/delete`, gRPC `CamusRows`), worker-side distributed scans, and idle explicit transactions.
  Find an idle transaction in `SHOW TRANSACTIONS`.
- There is no `KILL CONNECTION`.

| Code | Meaning |
| --- | --- |
| `CADB0551` | No visible running query has that id. For a regular user, a query of another user gives the same error. |
| `CADB0552` | Not cancellable now: a write, or still parsing. |
| `CADB0553` | The owner node didn't answer in time. The query can still run. |
| `CADB0554` | Returned to the client of the cancelled statement. |

Runtime settings (node scope, change with `SET CLUSTER SETTING`):

| Setting | Default |
| --- | --- |
| `query_activity_enabled` | `true` |
| `query_activity_max_sql_length` | `1024` |
| `cluster_activity_peer_timeout_ms` | `2000` |
| `cluster_activity_max_concurrent_fan_outs` | `8` |

`cluster_activity_peer_timeout_ms` is the wait for other nodes in the cluster
forms, forwarded cancels, and forwarded kills. A kill waits half of it for the
rollback. A cluster form past the fan-out cap fails with `CADB0558` (HTTP
503). It is safe to retry. A value of `0` or less disables the cap. The local
forms are never refused. A node that doesn't answer gives one row with `node`
and `error` set.

## SHOW CONNECTIONS

| Column | Meaning |
| --- | --- |
| `connection_id` | Referenced by `SHOW QUERIES.connection_id`. |
| `node` | Node holding the connection. |
| `client_address` | Client IP. |
| `protocol` | `HTTP/1.1`, `HTTP/2`, or `HTTP/3`. gRPC is `HTTP/2`. |
| `kind` | `client`, or `peer` for another node. |
| `user_name` | User of the last statement. |
| `opened_at`, `age_ms` | When and how long open. |
| `idle_ms` | Time since the last request; `0` while a statement runs. |
| `requests` | Requests started on the connection. |
| `active_queries` | Statements running now. |
| `open_streams` | Open `BatchExecute` streams. |
| `error` | Cluster forms only. |

One gRPC channel usually appears as one row, even with many concurrent calls.
A transaction isn't tied to a connection, so use `SHOW TRANSACTIONS` to find an
open transaction.

## SHOW TRANSACTIONS and KILL TRANSACTION

`SHOW TRANSACTIONS` lists the open explicit transactions of the node, oldest
first, also the ones idle between statements. The transaction of one
autocommit statement isn't listed; `SHOW QUERIES` shows that statement.

```sql
SHOW TRANSACTIONS;
SHOW CLUSTER TRANSACTIONS;
KILL TRANSACTION 'b71a90e314-t1764000000000.3';
KILL TRANSACTION @id;   -- bound string parameter, can be prepared
```

| Column | Meaning |
| --- | --- |
| `transaction_id` | The id for `KILL TRANSACTION`. It ends in the handle that `SHOW QUERIES.transaction_id` shows. |
| `node`, `database_name` | The node, and the database where it began. |
| `user_name`, `client_address`, `transport` | Who began it, from where, and how. |
| `isolation`, `locking`, `mode` | Isolation level, locking mode, read/write mode. |
| `started_at`, `age_ms` | When it began, and how long it has been open. |
| `idle_ms` | Time waiting for its client since the last statement. `0` unless `state` is `idle`. |
| `state` | `idle`, `running`, `finalizing` (in a commit or rollback), or `killing`. |
| `query_id` | The `SHOW QUERIES` id of a statement that runs in it now. |
| `last_sql` | Its last statement. Credentials masked, length-limited. |
| `modified_keys` | Keys it wrote. Each written key stays locked until it ends. |
| `holds_ddl_lock` | `true` when its DDL holds the database's DDL lock. Other DDL of that database waits. |
| `error` | Cluster forms only. |

How a kill works:

- `KILL TRANSACTION` rolls back the transaction and releases its locks. Send it
  to any node. The id names the owner node and process. An id from before a
  restart can't end a transaction of the restarted node.
- The killed client gets `CADB0565` on its next statement and on `COMMIT`. Its
  `ROLLBACK` succeeds. The node logs a warning that names the transaction and
  the user who killed it.
- If a statement of it runs, the kill takes effect at once. A read stops at its
  next row, and a write before its next write. The rollback starts when the
  statement ends.
- If the statement doesn't end within half of
  `cluster_activity_peer_timeout_ms`, or the rollback is slow, the kill returns
  `CADB0568` and the row shows `state = 'killing'`. Send the same kill again to
  check whether the rollback ended.
- If a `COMMIT` or `ROLLBACK` already started, one of the two wins. A kill that
  lost returns `CADB0501`.
- Superusers see and kill all transactions. A `MONITOR` account sees all and kills its
  own. Other users see and kill their own only. An id of another user's transaction returns `CADB0566`, as an unknown
  id does.
- `SHOW TRANSACTIONS` doesn't list the tables that a transaction locks, and a
  conflict error doesn't name the holder. Look for `state = 'idle'` with a
  large `idle_ms`, and `modified_keys > 0` or `holds_ddl_lock = true`.

| Code | Meaning |
| --- | --- |
| `CADB0565` | Returned to the client of the killed transaction. |
| `CADB0566` | No visible open transaction has that id. |
| `CADB0567` | The owner node didn't answer in time. The transaction can still be open. |
| `CADB0568` | The kill is in effect; the rollback hasn't ended yet. |
| `CADB0569` | The kill is in effect, but the rollback failed. Locks free when the coordinator session ends, after its lease expires. |
| `CADB0501` | A commit or rollback of the transaction won, or its last commit has no known outcome yet. |

## SHOW SLOW QUERIES

Enable it in `config.yml`, or run `SET CLUSTER SETTING slow_query_log_enabled =
true`. The next statement is recorded, with no restart.
`slow_query_log_max_entries` needs a restart. The other three apply at once.

```yaml
slow_query_log_enabled: true        # default false
slow_query_log_threshold_ms: 1000   # 0 records every statement
slow_query_log_max_entries: 200
slow_query_log_max_sql_length: 4096
```

```sql
SHOW SLOW QUERIES;
SHOW SLOW QUERIES LIKE '%orders%';
SHOW VARIABLES LIKE 'slow_query%';
```

| Column | Meaning |
| --- | --- |
| `seq` | Recording order. Keeps rising after the ring wraps. |
| `started_at` | UTC start. |
| `duration_ms` | Wall-clock duration. |
| `database`, `user`, `kind` | Context. |
| `rows_returned` | Rows returned, or rows affected. |
| `rows_read` | Rows fetched before filtering, all plan sides. A nested-loop join counts each read of its right side. A distributed scan counts rows when they reach the coordinator. |
| `full_scan` | Some part read a whole relation. |
| `spilled` | A blocking operator spilled to disk. |
| `outcome` | `completed`, `abandoned`, or `failed`. |
| `error_code` | Code for a failed statement. |
| `truncated` | SQL text was shortened. |
| `sql` | Text, password literals redacted. |

Facts: newest first; memory only, lost on restart; node-local; not an audit
log; `SHOW SLOW QUERIES` itself is never recorded. If `seq` jumped by more than
the ring size between reads, entries were overwritten.

## SHOW STATEMENT STATS

Running totals for each literal-free statement shape, like PostgreSQL's
`pg_stat_statements`. It finds fast statements that the slow query log never sees.

```yaml
statement_stats_enabled: true       # default false, runtime
statement_stats_max_shapes: 2000    # restart to change
```

```sql
SET CLUSTER SETTING statement_stats_enabled = true;
SHOW STATEMENT STATS;
SHOW STATEMENT STATS LIKE '%FROM orders%';
```

| Column | Meaning |
| --- | --- |
| `node`, `database` | Context. |
| `shape_id` | 16-character fingerprint. The same across nodes and restarts, for one build. |
| `kind` | `select`, `insert`, `update`, or `delete`. |
| `sample_sql` | Text of the first statement seen for the shape. Passwords masked. |
| `calls`, `errors` | Executions that ended, and those that failed. |
| `total_ms`, `sum_sq_ms` | Sum of durations, and of squared durations. |
| `min_ms`, `max_ms` | Shortest and longest duration. |
| `mean_ms`, `stddev_ms`, `cv` | Derived over the whole life of the shape. `cv` = stddev / mean. |
| `rows_read`, `rows_returned` | Rows read from storage, and rows returned or affected. |
| `full_scans`, `spills` | Executions that read a whole relation, or spilled. |
| `retries` | Failures with `CADB0502`, `CADB0504`, or `CADB0505`. |
| `plan_changes`, `last_plan` | Executions whose plan differed from the one before, and a hash of the last plan. |
| `first_seen_at`, `last_seen_at` | ISO-8601 UTC. |

Facts:

- It records `SELECT`, `INSERT`, `UPDATE`, and `DELETE`. Schema changes, transaction
  control, and `SHOW` are not recorded.
- Literals and parameters become `?`. A constant list becomes `?*`, so `IN`
  lists of any length are one shape.
- Rows come back sorted by `cv`, highest first. A high `cv` means two regimes, such
  as a changing plan or a cold cache.
- Totals are cumulative. Read twice and subtract for a window. Turning
  collection off keeps the totals.
- The table never evicts. When full, a new shape is dropped.
  `statement_stats.dropped` in `SHOW ENGINE STATS` counts it.
- Memory only, lost on restart. Node-local. Inspect each node.

## SHOW INDEX USAGE

Counts reads and writes per index, like PostgreSQL's `pg_stat_user_indexes`. It is
on by default (`index_usage_enabled`, runtime, node-scoped).

```sql
SHOW INDEX USAGE;
SHOW INDEX USAGE FROM orders;
SHOW CLUSTER INDEX USAGE FROM orders;   -- one row per index and node
```

The cluster form adds two columns:

- `counting` is `false` when the collection is off on that node.
- `error` is set when a node did not answer, or does not support the form.

It has the same timeout and fan-out limit as `SHOW CLUSTER QUERIES`.

| Column | Meaning |
| --- | --- |
| `node`, `database`, `table` | Context. |
| `index`, `unique` | Index name (`~pk` for the primary key), and whether it is unique. |
| `reads` | Statement reads opened through the index. |
| `constraint_reads` | Reads that enforce a unique key or a foreign key. |
| `entries_read` | Entries that query reads and foreign-key checks found, plus one for each unique-key check. |
| `last_read_at` | Newest read or constraint read. `NULL` when there was none. |
| `writes` | Index entries written or removed by DML. |
| `tracked_since` | When this node started counting the index. |

Facts:

- An index is a candidate to drop when, over a long window on every node, `reads`
  and `constraint_reads` are 0 and `writes` is not 0. In the cluster form, also check
  that all nodes answered and that all are `counting`.
- A unique index enforces a constraint. Zero reads does not make it removable.
- Compare the window with `tracked_since`. Zero reads since an hour ago proves
  nothing.
- A full table scan counts on no index. `EXPLAIN` without `ANALYZE` counts nothing.
- A transaction that rolls back still shows the writes it staged.
- Memory only, zero at node start. Node-local.

## SHOW ENGINE STATS

```sql
SHOW ENGINE STATS;
SHOW ENGINE STATS LIKE 'raft.executor%';
SHOW ENGINE STATS LIKE 'kahuna.kv.write%';
SHOW ENGINE STATS LIKE 'kahuna.tx_admission%';
SHOW ENGINE STATS LIKE 'kahuna.range%';
SHOW ENGINE STATS LIKE 'kahuna.collect%';
SHOW ENGINE STATS LIKE 'join.%';
```

| Column | Meaning |
| --- | --- |
| `node` | Local Raft endpoint. |
| `source` | `kommander` or `kahuna` for the library metrics. `camusdb` for the counters CamusDB keeps, such as `statement_stats.*` and `join.nested_loop_fallbacks`. `camusdb.server` for the server metrics, such as `camus.execute.duration`, when performance diagnostics are on. |
| `metric` | Instrument name. |
| `tags` | Sorted `k=v` pairs. |
| `kind` | `counter`, `histogram`, or `gauge`. |
| `count` | Counter total rounded down to a whole number, histogram observations, or `1` for a gauge. |
| `total` | Counter total or histogram sum. `NULL` for a gauge. |
| `min`, `max`, `last` | Histogram distribution. `last` for a gauge. `NULL` for a counter. |

Reading rules:

- Counters and histograms accumulate from process start. Take two readings and
  subtract.
- A gauge is sampled now and has no history. An observable counter shows as a
  gauge whose `last` is its running total.
- A metric appears after its first event. A counter that is still zero can be
  missing.
- Average = `total / count`. A `max` far above the average with a normal `last`
  means a periodic stall, not sustained load.
- With `engine_metrics_enabled: false`, the statement returns zero rows, not an
  error. A change needs a restart.

Useful metrics:

| Metric | Signal |
| --- | --- |
| `raft.executor.operation_duration_ms` | Dispatch latency per partition and operation class. |
| `raft.executor.operations_total` | Dispatch volume. Compare with the latency jump. |
| `raft.executor.rejections_total` | Proposals refused because a partition queue was full. Sustained above zero means overload. |
| `raft.wal.batch_size` | WAL batch efficiency. Mean near 1 means no coalescing. |
| `raft.wal.*` | WAL flush behavior. |
| `raft.heartbeat_delay_ms` | Leader scheduling pressure. Far above the heartbeat interval means CPU shortage. |
| `raft.elections_started_total` | Leadership churn. |
| `raft.transport.channel_rebuilds_total` | Rebuilds of inter-node gRPC channels that stayed in TransientFailure. A growing count means repeated transport recovery. |
| `raft.transport.channels_in_transient_failure` | Inter-node channels in TransientFailure now, tagged by peer. Use it to find an unreachable or stuck peer. |
| `kahuna.kv.write.batches`, `kahuna.kv.write.entries` | Write aggregation. Entries / batches = coalescing factor. |
| `kahuna.backup.*` | Backup or PITR cycles. |
| `kahuna.collect.cycles`, `kahuna.collect.cycle.duration` | Kahuna collection cycles, and how long each held the actor's mailbox thread. A duration spike lines up with the latency spike it causes. |
| `kahuna.collect.evicted`, `kahuna.collect.inspected` | Entries reclaimed (tagged `reason`) and entries walked (tagged `scan`). `inspected` far above `evicted` means the cycles spend their budget on pinned entries. |
| `kahuna.collect.backlogged` | Cycles that carried work past their budget. Close to `cycles` means collection cannot keep up. |
| `kahuna.tx_admission.queued` | Waiters at the admission gate, by priority. Zero means the gate does not bind. |
| `kahuna.tx_admission.in_flight`, `max_queue_depth`, `admitted`, `aged_promotions`, `abandoned_while_waiting`, `rejected_queue_full` | Admission detail. |
| `statement_stats.shapes`, `statement_stats.dropped` | Shapes held, and new shapes refused because the table was full. A moving `dropped` means `SHOW STATEMENT STATS` is incomplete. Present when statement statistics were enabled. |
| `join.nested_loop_fallbacks` | Hash joins that ran as nested loops because spill was off and the build passed `hash_join_max_build_rows` or `hash_join_max_build_bytes`. Present while spill is off, or after a fallback. A growing count explains slow joins whose plan shows a hash join. |
| `kahuna.range.splits`, `kahuna.range.split.indivisible_refusals`, `kahuna.range.split.no_relief_skips`, `kahuna.range.split.settle_skips`, `kahuna.range.merge.warm_skips` | Range splitter activity, with key-range sharding. Pair with `SHOW RANGES`. |

## SHOW PARTITIONS

```sql
SHOW PARTITIONS;
```

One row per Raft partition, system partition `0` first, as the answering node
sees it. It needs no database. Run it on each node to compare
their views during an election or a placement change.

| Columns | What to check |
| --- | --- |
| `partition_id`, `kind`, `state`, `routing`, `hash_start`, `hash_end`, `generation` | Role, routing range, and map generation. |
| `node`, `leader`, `leader_source`, `leader_is_local`, `hosted_locally` | The leader hint and the local role. `leader_source` is `local` for a hosted partition, or `gossip`. A `NULL` leader is unknown, or the hosted partition is leaderless. |
| `term`, `commit_index` | Local Raft term and commit frontier. `NULL` where the node doesn't host the partition. Partition `0` has a `NULL` term. |
| `replication_factor`, `voters`, `learners`, `removing`, `awaiting_placement` | Replica roles and placement. Factor `0` with empty `voters` means full replication. |
| `log_ops_per_sec`, `wal_queue_depth`, `commit_wait_ms` | The leader's write load. A zero can mean a missing report. |
| `max_follower_lag`, `stalled_followers` | Follower lag, on the leader only. `NULL` on other nodes. |

To find the partition of one table or index span, use `SHOW RANGES`.

## Storage health endpoint

`GET /v1/cluster/health` reports whether a node can serve. Use it as the readiness
check of a load balancer. It returns HTTP 503 when `ready` is `false`.

| Field | Meaning |
| --- | --- |
| `ready`, `initialized` | `initialized` means that the startup finished. `ready` also needs membership, no leave in progress, no storage fault, and partition leaders. The node is not ready when the system partition, or more than half of its hosted data partitions, stay without a leader past the threshold. |
| `leaderlessPartitions` | Hosted partitions without a leader for three times the upper election timeout (12 seconds by default). |
| `commitStalled`, `stalledPartitions` | A partition on this node has a replica that can't catch up through backfill or a snapshot. Alert on it. |
| `storageFault` | The engine's fault message. |
| `partitionStorageFaults` | Faults of hosted partitions. |

- Read the body as well as the status. A storage fault needs a repair. A leaderless
  partition often means that a majority of its replicas is not reachable.
- A node with a few leaderless data partitions can still answer `ready: true`. Writes
  to those partitions wait or fail.
- With authentication on, a caller that isn't a superuser sees only `ready`,
  `initialized`, and `commitStalled`. The fault messages can contain file paths.
- The endpoint does not scan for damage or repair it. Detection covers RocksDB
  and Solarium. A healthy answer does not prove that every stored byte is intact.

A read that hits the damage fails with `CADB0837 StorageCorrupted` (HTTP 500,
gRPC `DATA_LOSS`). It is not retryable.

## Node resource stats

`GET /v1/admin/stats` (gRPC `CamusSql.GetNodeStats`, .NET
`GetNodeStatsAsync()`) returns the disk, CPU, and memory of the node that
receives it. It reads cached samples. Call each node. With authentication on, it
needs a superuser or the global `MONITOR` privilege (`GRANT MONITOR ON *.*`).

- `disks[0]` is the `data` volume. A second `wal` entry appears when the WAL is
  on another volume.
- `belowWatermark` is `true` when free space is below `min_free_disk_bytes`.
  DML then fails with `CADB0536`. Alert before that, for example when
  `availableBytes` falls below a few times `minFreeDiskBytes`.
- The write check watches only the data volume. Alert on the `wal` entry's
  `availableBytes` yourself.
- CPU: `processCpuPercent` over `processCpuWindowMs` (60 s), `processorCount`,
  and load averages on Linux and macOS. Memory: `processWorkingSetBytes`,
  `gcHeapBytes`, `gcMemoryLimitBytes` (`0` means no limit), and host memory.
- A value the node can't read is `-1`, with a reason in `errors`.

## SHOW VARIABLES

```sql
SHOW VARIABLES;
SHOW VARIABLES LIKE 'ttl_%';
SHOW VARIABLES LIKE 'kahuna.%';
```

| Column | Meaning |
| --- | --- |
| `variable` | `snake_case` key. `kahuna:` keys appear dotted, such as `kahuna.wal_sync_writes`. |
| `value` | Effective value. `NULL` when the field is unset. |
| `type` | `bool`, `int`, `long`, `double`, `string`, `enum`, `duration_ms`, `list`. |
| `default` | The value this node uses when no layer sets the variable. |
| `source` | `default`, `config`, `env`, `cli`, or `cluster`. Precedence: cluster, cli, env, config, default. |
| `mutability` | `runtime` applies without restart. `restart` is read when the node starts. |
| `scope` | `cluster` (nodes must agree) or `node`. |

Facts:

- `LIKE` is case-sensitive. All names are lowercase. It uses the query wildcards:
  `_` matches one character. Escape a literal underscore: `SHOW VARIABLES LIKE 'ttl\_%'`.
- Some defaults depend on the node's mode. `initial_partitions` shows `1`
  standalone and `3` in a cluster.
- `kahuna.*` rows show the values the embedded engine runs with. Their defaults
  can depend on other settings, such as `memory_profile`. A field the engine
  resolves at start, or an optional field with no default, can still show
  `NULL`.
- Secrets render as `********` when set.
- Not listed: deployment and topology keys such as `mode` and the ports,
  certificate paths, the `diagnostics:` section, and computed values.
- Read-only. Change a `runtime` setting with `SET CLUSTER SETTING name =
  value`. Revert it with `RESET CLUSTER SETTING name`. Both need a superuser.
  `SET CLUSTER SETTING` on a `restart` setting, or any `kahuna.*` key, returns
  `CADB0400`. Edit `config.yml` and restart. `SHOW VARIABLES` doesn't read the
  file again, so an edit shows only after the restart.
- `key_range_sharding` left unset follows the routing mode recorded at cluster
  creation. Key-range routing shows `true` with `source = cluster`. Hash
  routing shows `false` with `source = default`.

## Operator dashboard

Open the node's HTTP port in a browser.

```yaml
dashboard_enabled: true          # default; false returns 404 after a restart
dashboard_refresh_seconds: 2     # top bar refresh, live, clamped 1..300
```

| View | Shows | Refresh |
| --- | --- | --- |
| Overview | Node health and load, activity and slow-query summaries | 5 s, slow queries 15 s |
| Activity | Open transactions, running statements, and connections | 5 s for this node; on demand for **Cluster** |
| Slow queries | Recent slow query log entries, full scans and spills marked | 15 s |
| Metrics | Request rates and engine metrics | 5 s |
| Top statements | Statement shapes, by total time | 15 s |
| Indexes | Index counters of the selected database, for this node or the cluster | On selection and on demand |
| Cluster | Member roster and resources, Raft partitions as this node sees them | 10 s for the roster; on demand for resources |
| Databases | Databases, branch parents, and relations | 30 s |
| Backups | Backups visible to this node | 60 s |
| Settings | Node settings and the cluster settings overlay | When opened |

- **Activity** can end work. Select a row, then **Cancel query** for a
  cancellable read, or **Kill transaction** to roll back a transaction and free
  its locks. A pending rollback can show `CADB0568`. Idle transactions that
  hold writes or the DDL lock are marked.
- Superusers and `MONITOR` accounts see all activity. Other users see their own rows.
  **Metrics**, **Slow queries**, **Top statements**, **Indexes**, **Cluster**, and the
  resource tiles need one of the two. **Settings** needs a superuser. **Databases**
  applies database grants.
- Metrics and slow-query entries are node-local. There is no history and no
  alerting.
- With auth enabled, sign-in is at `/SignIn` with a Secure, HttpOnly cookie.
  Use HTTPS for remote sign-in. With auth disabled, only a loopback caller that
  uses `localhost` or a loopback address gets in; others get HTTP 403.
- Scripts can call `POST /v1/dashboard/queries/cancel` (`{"queryId": ...}`)
  and `POST /v1/dashboard/transactions/kill` (`{"transactionId": ...}`) with
  `application/json`, and a matching `Origin` or `Sec-Fetch-Site: same-origin`. A
  reverse proxy must pass the browser's `Host` header. The SQL statements with a
  bound id are simpler.

## Prometheus and OpenTelemetry

Off by default. Prometheus needs both `enabled` and `prometheus_enabled`. Each node
exports its own metrics, in standalone and cluster mode:

```yaml
diagnostics:
  enabled: true
  prometheus_enabled: true
  prometheus_path: /metrics
  otlp_endpoint:                 # optional OTLP collector URL for traces
  trace_sample_ratio: 0.01
  include_runtime_metrics: true
```

Server metrics (Prometheus names):

| Metric | Type | Tags |
| --- | --- | --- |
| `camus_request_count_total` | counter | `operation`, `transport`, `outcome` |
| `camus_request_duration_milliseconds` | histogram | `operation`, `transport`, `outcome` |
| `camus_request_in_flight` | up-down | `transport` |
| `camus_execute_duration_milliseconds` | histogram | `operation`, `statement` |
| `camus_sql_parse_cache_total` | counter | `result` |
| `camus_sql_parse_duration_milliseconds` | histogram | none |
| `camus_query_rows_total` | counter | `scan`, `stage` |
| `camus_query_scan_duration_milliseconds` | histogram | `scan` |
| `camus_query_cache_requests_total` | counter | `result` |
| `camus_transaction_count_total` | counter | `operation`, `outcome` |
| `camus_transaction_active` | up-down | `transaction_mode` |
| `camus_transaction_commit_duration_milliseconds` | histogram | `outcome` |
| `camus_transaction_staged_mutations` | histogram | none |

- The `camus_request_*` metrics count gRPC requests (`transport` is
  `grpc_unary` or `grpc_batch`). For HTTP, use the ASP.NET Core metrics in the
  same scrape, such as `http_server_request_duration_seconds`.
- A metric appears after its first use.
- The exporter also carries Kahuna, Kommander, row-level TTL, and .NET runtime
  metrics. Protect the endpoint; it has no authentication.

`SHOW ENGINE STATS` is independent of this section. It is controlled by
`engine_metrics_enabled`.

## CamusDB DBA

CamusDB DBA (`camusdb-dba`, a separate repository) samples each configured node with
`SHOW` statements and keeps the history in a local SQLite file. It reports findings:
unused indexes, latency regressions, lock contention, and stale statistics. Use it when
the question is "when did this begin".

```bash
dotnet publish src/CamusDB.Dba -c Release -o .local/bin   # .NET 10 SDK
export CAMUS_DBA_CONFIG="$PWD/camusdb-dba.json"
.local/bin/camusdb-dba collect --once
.local/bin/camusdb-dba findings
.local/bin/camusdb-dba report --out report.md
```

- Turn on statement statistics and the slow query log on each node first. A detector
  with no input is marked as skipped. Read the coverage before you trust "no findings".
- It is tested against CamusDB 0.20.0, with a superuser account. The live diagnostic
  tools need 0.18.5 or later.
- `collect --agent` lets a coding agent examine the findings. The agent records
  recommendations only. The user applies each production change.
- The history file and the agent's input can contain SQL with literal values. Ask the
  user before you use it with production data. `diagnostics.allow_select: false` stops
  live diagnostic `SELECT` statements.
- Index experiments are off by default. Each one creates a database branch and drops it.

## Server log lines

| Line | Meaning |
| --- | --- |
| `Slow dispatch: <op> took <n>ms` (Kommander, warning) | One slow Raft dispatch. Use `SHOW ENGINE STATS` to tell a spike from a pattern. See playbook 6. |
| A warning per `KILL TRANSACTION` | Names the transaction and the user who killed it. |
| Dashboard cancel and kill, at Information | Names the target, the caller, and the outcome. |
| Hash-join fallback warning, at most once a minute | Names the database and the build size. |
| `Handed off leadership of ...` at shutdown | A graceful stop moved the node's partition leadership. |
| Transaction commit and rollback, at Debug | Category `CamusDB.Core.Transactions.KvTransactionsManager`. The development settings hide it. Set `CAMUS_LOG_FILTERS=CamusDB.Core.Transactions.KvTransactionsManager=Debug` to see it. |

Docs:

- https://camusdb.github.io/docs/query-activity
- https://camusdb.github.io/docs/slow-query-log
- https://camusdb.github.io/docs/statement-stats
- https://camusdb.github.io/docs/index-usage
- https://camusdb.github.io/docs/engine-stats
- https://camusdb.github.io/docs/sql-inspection#raft-partitions
- https://camusdb.github.io/docs/cluster#check-storage-health
- https://camusdb.github.io/docs/node-stats
- https://camusdb.github.io/docs/show-variables
- https://camusdb.github.io/docs/operator-dashboard
- https://camusdb.github.io/docs/performance-diagnostics
- https://camusdb.github.io/docs/configuration#transaction-lifecycle-logs
