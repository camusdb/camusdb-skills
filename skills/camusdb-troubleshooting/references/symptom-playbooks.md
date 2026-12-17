# Symptom playbooks

Read this file when the user reports a symptom instead of, or in addition to, an
error code. Each playbook lists checks in order, then fixes.

## Contents

1. Conflict storm (`CADB0502`)
2. Transient retry spikes (`CADB0504`)
3. A transaction seems stuck, holds locks, or blocks DDL
4. One query is slow right now
5. Queries were slow earlier
6. Periodic latency spikes or "Slow dispatch" warnings
7. Node overload
8. Writes refused for disk space (`CADB0536`)
9. Spill failures (`CADB0507`, `CADB0549`) and slow hash joins
10. A node rejects reads and DML after DDL (`CADB0503`)
11. Errors after a restart or leader change
12. Nodes behave differently
13. Wrong results with no error
14. Statement refused with `CADB0824` after an earlier error
15. `UPDATE` or `DELETE` now fails with `CADB0400` on a type mismatch
16. `SUM` or arithmetic now fails with `CADB0420`
17. Result too large (`CADB0556`)
18. Too many open transactions (`CADB0558`)
19. Node refuses to start with `CADB0600` routing mode
20. A statement fails with `CADB0400` after an upgrade
21. Syntax error at an invisible character (`CADB0406`)
22. Detected storage damage (`CADB0837`)
23. Historical read fails (`CADB0847`, `CADB0409`, `CADB0850`)
24. Recursive query fails with `CADB0560`
25. Statement stopped by a limit (`CADB0562`, `CADB0561`, `CADB0563`, `CADB0564`)
26. Schema change in a transaction refused or waiting (`CADB0538`, `CADB0504`)
27. Write refused in a read-only transaction (`CADB0849`)
28. A user keeps access after `REVOKE`
29. Login refused with `CADB0518`
30. Schema change refused with `CADB0856`
31. Requests fail with `CADB0853` or `CADB0858` during a migration

## 1. Conflict storm (`CADB0502`)

Checks:

1. Read the error message. It samples the contended keys and names the table, or it
   names the index and the bounds of a locked range.
2. Look for one row that every transaction updates: a counter, a balance, a
   configuration row.
3. `SHOW QUERIES` for long-running writers on the same table.
4. Check transaction length in the application code.
5. Check for wide serializable scans before a write. Range locks block writers.
6. Check for a parent row that many child inserts reference. Each child write
   takes a shared lock on the parent key.
7. A commit refused by the coordinator names its refusal class in the message.
8. `SHOW STATEMENT STATS` (if enabled): the `retries` column names the shapes that
   fail with `CADB0502`, `CADB0504`, or `CADB0505`.
9. `SHOW CLUSTER TRANSACTIONS`: an idle transaction with `modified_keys > 0`
   holds row locks. See playbook 3.

How row-lock waits end (wait-die):

- A transaction that is younger than the holder, and already holds a lock or a
  staged write, fails at once with `CADB0502`. A lock from an earlier
  `FOR UPDATE` counts.
- An older transaction, or one that holds nothing yet, waits up to
  `lock_wait_deadline_ms` (500 ms), then fails with `CADB0502`.
- Age starts at the first read or write, not at `BEGIN`. At Serializable, an
  `UPDATE` locks the row for its read first, so it can fail at once when an
  older transaction read the row.
- The server retries an autocommit write up to five attempts in total. Each
  attempt has its own lock-wait budget.

Fixes:

- Shard the hot row. Spread writes across N shard rows. Sum on read.
- Shorten transactions. Move reads that do not feed a write into a
  `SERIALIZABLE READ ONLY` transaction or an `AS OF SYSTEM TIME` read.
- Express read-modify-write as one `UPDATE ... SET x = x + 1`.
- Make sure the client replays from `BEGIN` with jittered backoff. The driver
  helpers make five attempts, with delays of 20, 40, 80, and 160 ms and 25%
  jitter. Older .NET and Python helpers (before
  `CamusDB.Client` 0.19.10 and `camusdb-py` 0.2.6) start at 40 ms.
- See the `camusdb-transactions` skill for retry code.

## 2. Transient retry spikes (`CADB0504`)

`CADB0504` has several causes. Find which one:

| Check | Points to |
| --- | --- |
| `SHOW ENGINE STATS LIKE 'kahuna.tx_admission%'` shows `queued` or `rejected_queue_full` rising | Admission gate saturation. `kahuna.max_concurrent_sessions` is too low, or no reserve. |
| `raft.elections_started_total` rising between two readings | Leadership churn. |
| `SHOW ENGINE STATS LIKE 'kahuna.range%'` shows splits or moves | Key-range sharding moved a range during the write. |
| A batched write waited for another Serializable transaction's range lock past `lock_wait_deadline_ms` (default `500`) | Contention, as in playbook 1. Row-lock waits give `CADB0502` instead. |
| The message names the budget that ran out and the key counts | `replication_wait_deadline_ms` (default `5000`) means a key still replicating or settling, not a held lock. |
| A read fails after about 5 s (scan page) or 16 s (point read) | The read waited for a commit in progress. |
| A schema statement fails after 30 s | It waited for the database's DDL lock. See playbook 26. |
| An index build or a constraint validation fails, and the message names nodes | An earlier writer on those nodes did not settle its commit. Retry after it settles. |

Fixes:

- Retry from `BEGIN` with backoff. Nothing was written.
- Set the gate ceiling at or above healthy concurrency. Set
  `transaction_priority_reserved_slots` to 1 or more.
- Keep `kahuna.default_admission_wait_ms` short (seconds). A long wait only
  makes refusals slower.
- Investigate the cause of elections (CPU, network, disk).

## 3. A transaction seems stuck, holds locks, or blocks DDL

Writes fail with a conflict, or a schema change waits, and `SHOW QUERIES` shows
no statement that explains it. An idle transaction often holds the locks.

Checks:

1. `SHOW CLUSTER TRANSACTIONS`. Look for a row of that database with
   `state = 'idle'` and a large `idle_ms`. A blocker has `modified_keys > 0`,
   or `holds_ddl_lock = true` for a waiting schema change. `last_sql`,
   `user_name`, and `client_address` show what it did and whose it is.
2. `SHOW QUERIES` for an active statement: `elapsed_ms`, `phase`, and
   `transaction_id`.
3. `SHOW VARIABLES LIKE 'transaction_%'` for the idle timeout and reaper
   interval.

Fixes:

- End the blocker: `KILL TRANSACTION '<transaction_id>'`, from any node or from
  the dashboard **Activity** view. It rolls back and releases the locks. Then
  retry the blocked work, and tell the owner of the client.
- `CADB0568` means the rollback hasn't ended yet: send the same kill again.
  `CADB0567` means the owner node didn't answer: send it again. `CADB0501`
  means the transaction's own commit or rollback won. `CADB0569` means the
  rollback failed: the locks free when the coordinator session ends, after its lease
  expires.
- Fix the client so it always commits or rolls back, including on errors.
- Never wait for user input inside a transaction.
- Lower `transaction_idle_timeout_ms` if abandoned transactions are common.

Facts:

- Without a kill, CamusDB rolls back an idle explicit transaction after
  `transaction_idle_timeout_ms` (default `300000`, 5 minutes). The reaper runs
  every `transaction_reaper_interval_ms` (default `30000`). The idle clock
  resets when each statement finishes, including the rows streamed to the
  client. A running statement can run past the idle limit.
- A serializable read-write transaction aborts after
  `max_serializable_transaction_lifetime_ms` (default 1 hour).
- A `BatchExecute` stream transaction rolls back when the stream ends.
- After a rollback by the reaper, the next statement gets `CADB0400` "Unknown
  transaction". After a kill, it gets `CADB0565`.
- `CANCEL QUERY` stops a read only. There is no `KILL CONNECTION`.

## 4. One query is slow right now

Checks:

1. `SHOW QUERIES LIKE '%<fragment>%'`. Note `phase`, `elapsed_ms`,
   `rows_returned`.
2. `phase = planning` for long: the statement has not read its first row yet.
3. `rows_returned` growing slowly: the client reads slowly. The statement stays
   listed until the cursor ends.
4. Run `EXPLAIN` on the statement. Look for full scans.

Fixes:

- `CANCEL QUERY '<query_id>'` for a read. The client gets `CADB0554`. Inside an
  explicit transaction, the client must roll back. A write can't be cancelled:
  `KILL TRANSACTION` stops an explicit transaction's write before its next
  write.
- A statement that calls an inline C# function for each row ignores
  `CANCEL QUERY` during each call. Set `statement_timeout_ms` to bound such
  statements.
- Tune the plan. Use the `camusdb-query-performance` skill.
- Fix a slow consumer, or use a buffered endpoint.

## 5. Queries were slow earlier

Checks:

1. `SHOW VARIABLES LIKE 'slow_query%'`. If `slow_query_log_enabled` is `false`,
   run `SET CLUSTER SETTING slow_query_log_enabled = true`. The next statement is
   recorded. Nothing earlier is available.
2. `SHOW SLOW QUERIES` on each node.
3. Read the flags:

| Pattern | Meaning | Next step |
| --- | --- | --- |
| `rows_read` far above `rows_returned` | Predicate lacks a selective index | Add or fix an index |
| `full_scan = true` | A relation was read whole, maybe a join side | Index the join or filter column |
| `spilled = true`, `rows_read` near `rows_returned` | Memory: large sort, group, or hash | Add `LIMIT`, raise the spill threshold, check `EXPLAIN` |
| `outcome = failed` | Statement failed | Look up `error_code` |
| `outcome = abandoned` | Client went away | Check client timeouts |

The log misses a statement that is fast each time but runs often. Use
`SHOW STATEMENT STATS` for that: look at `total_ms`, and compare `rows_read` with
`rows_returned`. A high `cv` or a rising `plan_changes` points to a plan change.

## 6. Periodic latency spikes or "Slow dispatch" warnings

Log line example:

```text
warn: Kommander.IRaft[0] [RaftPartitionExecutor/1] Slow dispatch: CheckLeader took 468ms
```

Checks:

1. `SHOW ENGINE STATS LIKE 'raft.executor%';` now and again one minute later.
2. If `operation_duration_ms.max` jumped while `operations_total` grew a little,
   the stall did not come from load.
3. Widen the filter. Find what advanced in the same interval:
   `kahuna.kv.write.*`, `raft.wal.*`, `kahuna.backup.*`, `kahuna.collect.*`.
4. Compare `max` with `total / count`. A high `max` with normal `last` means a
   periodic stall.
5. `SHOW ENGINE STATS LIKE 'kahuna.collect%'`. A `kahuna.collect.cycle.duration`
   spike that lines up with the latency spike points to a Kahuna collection
   cycle. `backlogged` close to `cycles` means collection cannot keep up.
   `inspected` far above `evicted` means the cycles spend their budget on pinned
   entries.

Fixes depend on the cycle found: backup schedule, WAL flush pressure, write
batch behavior, or collection cycles.

## 7. Node overload

Signals:

- `raft.executor.rejections_total` above zero over time: partition queues full.
- `raft.heartbeat_delay_ms` well above the heartbeat interval: CPU shortage.
- `raft.wal.batch_size` mean near 1: no WAL coalescing.
- `kahuna.kv.write.entries / kahuna.kv.write.batches` low: little write
  coalescing.
- `camus_request_in_flight` high in Prometheus.
- Dashboard Overview: node health and load.
- `SHOW PARTITIONS` on the leader: high `wal_queue_depth` or `commit_wait_ms`,
  a large `max_follower_lag`, or `stalled_followers` above zero.

Fixes:

- Add admission control with `kahuna.max_concurrent_sessions` and a reserve.
  Connections are cheap; work is not.
- Mark bulk jobs `SET TRANSACTION PRIORITY BACKGROUND` once the gate is on.
- Rate-limit background analyze with `auto_analyze_max_rows_per_second`.
- Use the snapshot script `scripts/bottleneck-snapshot.sh` from the source tree
  for a full bottleneck report.

## 8. Writes refused for disk space (`CADB0536`)

- Writes fail before mutation when free space on the data volume is below
  `min_free_disk_bytes` (default `67108864`, 64 MiB). HTTP 507.
- Every DML statement fails, `DELETE` included. `CREATE TABLE ... AS SELECT`
  fails too, because it writes rows.
- Reads, DDL, and internal work keep working, so you can recover space. For
  example, `DROP TABLE` and `TRUNCATE TABLE` work.
- Check the node with `GET /v1/admin/stats`: `belowWatermark`,
  `availableBytes`, and `minFreeDiskBytes` of the `data` volume. Only the data
  volume is checked; watch a separate `wal` volume yourself.
- Fix: free disk on that node, or lower the threshold. Then retry.
- Spill files share the volume. Check for large spilling queries too.

## 9. Spill failures (`CADB0507`, `CADB0549`) and slow hash joins

Spill to disk is on by default (`spill_enabled: true`). An operator past
`spill_threshold_rows` (500,000) or `spill_threshold_bytes` (256 MiB) writes
temporary files under `data_dir`.

| Code | Cause | Fix |
| --- | --- | --- |
| `CADB0507` | Cannot create the spill directory or open a spill file, or a spill record is over `spill_max_frame_bytes` (a corrupt file) | Free disk, fix permissions under `data_dir`, or run on another node |
| `CADB0549` | Live spill files would exceed `spill_max_total_bytes` (default `8589934592`) | Let other spilling queries finish, raise the limit, or reduce the spill with a `LIMIT` or an index |
| `CADB0536` during spill | Spill would cross `min_free_disk_bytes` | Free disk |

The failed statement keeps no partial write. A spilling `UPDATE` or `DELETE`
changes no row.

With `spill_enabled: false`, a hash join whose build passes
`hash_join_max_build_rows` (1,000,000) or `hash_join_max_build_bytes` (1 GiB)
runs as a nested loop. The plan still shows a hash join. Check:

- `SHOW ENGINE STATS LIKE 'join.%'`: a growing `join.nested_loop_fallbacks`.
- `EXPLAIN (ANALYZE)`: `ran=nested-loop-fallback`.
- A rate-limited warning in the server log, with the database and build size.

Fix: turn spill on, or review the build limits.

## 10. A node rejects reads and DML after DDL (`CADB0503`)

- The node fell more than one schema version behind the committed schema head,
  or it can't renew its schema lease for that database.
- It rejects reads and writes for that database until it catches up.
- Fix: retry later, or send the work to another node. This is temporary, not a
  stale-read mode.
- A write transaction whose schema lease is no longer valid at commit gets
  `CADB0502` instead. Replay it from `BEGIN`.
- The schema leader can skip an unreachable node after its lease expires. With
  the default `schema_ack_live_node_lease_ms` (`30000`), this can add up to 15
  seconds to a schema change. `-1` turns lease-based skipping off.
- In a cluster, a node can miss a schema delta. CamusDB reloads the schema
  before it returns `CADB0011 TableDoesntExist`, so that error reflects the
  durable schema, not a stale cache.

## 11. Errors after a restart or leader change

- At startup, each partition restores from its WAL. The node serves no normal
  work for that partition before the restore finishes.
- A transaction that never committed does not reappear. Uncommitted work is
  lost by design.
- A commit acknowledged before a crash is replayed from the WAL.
- During an election you may see `CADB0504`, `CADB0509`, or `CADB0535`
  (`SequenceUnavailable`). Retry each per its rule. `CADB0509` needs the same
  finalize, not a replay.
- `CADB0520` after a restart: prepared handles are gone. Prepare again.
- An explicit transaction lives on its node. If that node restarted, the
  transaction is gone. Replay from `BEGIN`.
- A partition that cannot reach a majority of its members stops all commits.
  It does not accept a change that could conflict with another copy. Restore
  enough healthy members, then retry. With a replication factor, only the partitions
  that lost a majority of their replicas stop.
- `GET /v1/cluster/health` lists `leaderlessPartitions`. A node returns HTTP 503 when
  the system partition, or more than half of its hosted data partitions, have no leader
  for 12 seconds (the default).
- A cluster node that stops normally (`Ctrl+C`, `SIGTERM`) hands its partition
  leadership to other nodes first, within 8 seconds, so a rolling restart has
  short pauses. The log shows `Handed off leadership of ...`. `kill -9` skips
  the hand-off, so the partitions elect new leaders.
- The last node you stop can't reach a majority. It can wait for minutes after
  `Graceful shutdown started`. Use `kill -9` if it doesn't stop.
- `SHOW PARTITIONS` on each node shows the leader each node sees, the term,
  and the commit index.

## 12. Nodes behave differently

- Run `SHOW VARIABLES` on each node. Compare line by line; the output is sorted.
- Check `source`: `cluster`, `cli`, `env`, `config`, `default`.
- A `config.yml` edit applies only after a restart. `SHOW VARIABLES` shows the
  value the node runs with, not the file. `SET CLUSTER SETTING` refuses a
  `restart` setting with `CADB0400`.
- Some defaults differ by mode, such as `initial_partitions` (`1` standalone,
  `3` in a cluster).
- `SHOW CLUSTER SETTINGS` (dashboard **Settings** view) lists runtime overrides.
- A settings change that breaks an invariant fails with `CADB0600` and applies
  nothing.
- `SHOW PARTITIONS` on each node: nodes that name different leaders for one
  partition point to an election or a placement change in progress.

## 13. Wrong results with no error

- A double-quoted token is a string literal in CamusDB, not an identifier.
  `WHERE "status" = 'x'` compares two strings. Use backticks for identifiers.
- An expired TTL row stays readable until the sweep deletes it. Filter with
  `WHERE expires_at > NOW()`.
- A historical read never returns empty for history that retention removed. It
  fails with `CADB0847`. See playbook 23.
- Under `READ COMMITTED`, a second statement can see different rows and phantoms.
  One `SELECT` reads one snapshot in a pessimistic transaction.
- A read at a snapshot can miss a commit from a node with a later clock. The .NET
  and TypeScript gRPC clients carry the causal token for you. Python does not
  track causal tokens. A custom client passes the token of that commit.
- After an upgrade, a stored `LIKE` pattern in a view uses the new rules: `_`
  matches one character and a backslash escapes. Escape literal underscores.
- An unaliased expression column is named by its zero-based position in the
  select list, not by the function name. Alias computed columns.
- `LIKE` in `SHOW` statements is case-sensitive. `LIKE 'TTL_%'` matches nothing.
- `CAST(x AS STRING(N))` returns the first `N` code points, and
  `BYTES(N)` the first `N` bytes. A view or `CHECK` saved by a build that
  dropped the length still ignores it. Recreate it to apply the length.
- An autocommit write that returned `CADB0509` can have applied. Check before
  you send it again, or it can apply twice.

## 14. Statement refused with `CADB0824` after an earlier error

Any failed statement in an explicit transaction aborts it. CamusDB has no
savepoints. Each later statement, reads included, gets `CADB0824`. `COMMIT` rolls
back and reports `CADB0824`. Nothing is stored. A refused statement
(`CADB0538`, `CADB0849`) and a timed-out statement (`CADB0562`) abort it too.
In the SQL of a trigger or procedure, a failed statement makes the transaction
rollback-only the same way.

Over HTTP and gRPC, the server rolls back as soon as the statement fails. The next
statement or `COMMIT` then gets `CADB0400` "Unknown transaction". A `ROLLBACK` still
succeeds. A killed transaction gets `CADB0565` instead.

Exception: in the current release, a statement that fails to parse
(`CADB0406`) doesn't abort the transaction. The earlier and later writes can
still commit. Roll back after any error anyway.

Checks:

1. Read the `CADB0824` message. It names the statement that failed and its code.
2. Look in the client for a `catch` that swallows an error and continues in the
   same transaction. A caught duplicate key (`CADB0300`) is the common case.
3. Find the first error of that transaction in the client log.

Fixes:

- Roll back and start a new transaction. Replay it if the first error is retryable.
- Replace the caught duplicate key with `INSERT ... ON CONFLICT` or `UPSERT INTO`.
- See the `camusdb-transactions` skill for the driver retry helpers.

## 15. `UPDATE` or `DELETE` now fails with `CADB0400` on a type mismatch

Two types with no comparison rule now fail with `CADB0400`. Before, the comparison
was `FALSE`, so the statement reported success and matched nothing.

```text
No matching signature for operator = for argument types: Integer64, String
```

- Pairs with no rule include `INT64` with `STRING`, `FLOAT64` with `STRING`, `BOOL`
  with `INT64`, `BYTES` with `STRING`, and `NUMERIC` with `STRING`.
- The rule covers `IN`, `BETWEEN`, simple `CASE`, `JOIN ... ON`, `HAVING`, and typed
  parameters. `1 IN (1, 'a')` fails even though an item matches.
- Known incompatible types fail before any row is read, even on an empty table.
  Types known only from a parameter's value are checked when the value compares.
- A `STRING` against `UUID`, `ID`, or `JSONB` that does not parse is still a non-match.
- `CASE`, `COALESCE`, `IFNULL`, and `IF` need one result type. Other pairs give
  `CADB0400` when the statement is bound.

Fixes:

- Bind the parameter with the column's type. The old statement never matched, so
  check whether earlier runs did the intended work.
- Compare on purpose with a cast: `CAST(s AS INT64) = a`.

## 16. `SUM` or arithmetic now fails with `CADB0420`

`INT64` never wraps. A result outside its range fails with `CADB0420`, and the
statement stores nothing. `CADB0421` is the same rule for floats.

- Checked: `+`, `-`, `*`, `/`, unary minus, integer literals, conversions to
  `INT64`, and the `SUM` total. Only the final `SUM` total is checked.
- A new `SMALLINT` column accepts -32768 to 32767. A new `INT` or `INTEGER` column
  accepts the signed 32-bit range. A write, cast, default, or sequence value
  outside it fails with `CADB0420`. Columns created before this rule keep the
  full `INT64` range.
- A float cast to an integer rounds half away from zero, then checks the range.
  NaN and infinity fail with `CADB0420`.
- `exp` overflow, or underflow to zero, fails with `CADB0421`.
- `AVG` of `INT64` divides the exact total and never overflows.

Fixes:

- Use `NUMERIC` for a wider exact value: `SUM(CAST(x AS NUMERIC))`.
- Declare `BIGINT` or `INT64` for a column whose values can pass 32 bits.
- Find bad values if the total should fit. Inside an explicit transaction, the
  failure aborts the transaction.

## 17. Result too large (`CADB0556`)

- `/execute-sql-query`, `/query`, and a write with `RETURNING` hold the whole result
  in memory. Past `max_buffered_result_rows` (default `1000000`) or
  `max_buffered_result_bytes` (default 256 MiB), the node stops the read. The
  statement rolls back, including its writes.
- The byte estimate counts two bytes per character, so it exceeds the JSON size.

Fixes:

- Use `/execute-sql-query-stream` or the gRPC query stream. They are not capped.
- Page with `LIMIT` and `OFFSET`.
- Raise a cap with `SET CLUSTER SETTING`. A value of `0` or less disables it. The
  cap protects the node from running out of memory.

## 18. Too many open transactions (`CADB0558`)

The code has two causes. Read the message:

- A `BEGIN` passed `max_open_explicit_transactions` (default `10000`, per node).
  Autocommit is never refused.
- A `SHOW CLUSTER` form (`QUERIES`, `CONNECTIONS`, or `TRANSACTIONS`) passed
  `cluster_activity_max_concurrent_fan_outs` (default `8`). Frequent dashboard
  or script polling of the cluster forms can cause it.

Nothing ran, so retry after a back-off.

Checks:

1. `SHOW TRANSACTIONS`: many rows with `state = 'idle'` and a large `idle_ms`
   point to leaked transactions. `user_name` and `client_address` name the
   client. `KILL TRANSACTION` ends one.
2. Check the client: every code path must commit or roll back.
3. `SHOW VARIABLES LIKE 'transaction_%'`: a shorter idle timeout reclaims leaks.

## 19. Node refuses to start with `CADB0600` routing mode

A cluster records its routing mode once, at creation, in `_system/routing/mode`. A
node whose `key_range_sharding` or `CAMUS_KEY_RANGE_SHARDING` names the other mode
refuses to start and exits with code 1. The message names both modes.

Fixes:

- Remove the setting, so the node follows the record. `SHOW VARIABLES` then
  shows `true` with `source = cluster` for key-range routing, or `false` with
  `source = default` for hash routing.
- Or set it to the recorded mode.
- To move data to the other mode, dump it and reimport it into a new cluster.

## 20. A statement fails with `CADB0400` after an upgrade

Newer builds check more mistakes before they read a row. The statement fails
even on an empty table, under `LIMIT 0` or `WHERE FALSE`, or in an unused
branch. Read the message, then match it:

| Cause | Example | Fix |
| --- | --- | --- |
| A condition that is not boolean | `WHERE 1`, `WHERE 'true'` | `WHERE TRUE`, or a real comparison. |
| A constant division by zero | `SELECT 1 / 0 WHERE FALSE` | Remove it. Guard a row divisor: `CASE WHEN q <> 0 THEN 1 / q END`. |
| A negative `LIMIT` or `OFFSET` | `LIMIT -1`, or a negative `@limit` | Validate the value in the application. |
| An ambiguous `ORDER BY` name | Two different output columns named `total` | Give unique aliases, or `ORDER BY 2`. |
| A bare input column in a global aggregate's `ORDER BY` | `SELECT COUNT(*) FROM t ORDER BY id` | Order by an output alias or position, or remove it. |
| Half of a surrogate pair in a string parameter | An emoji cut in half by the client | Fix the text at the application boundary. The message names the parameter and position. |
| Malformed JSON body on any REST endpoint, not only the SQL endpoints | `{`, or an escaped lone surrogate | Fix the client encoder. The message gives the JSON path and byte position. `/v1/cluster/` endpoints put it in `reason`. |
| A bad `LIKE` escape | `ESCAPE 'ab'`, or a pattern that ends with its escape character | Use a one-character `ESCAPE`. Escape or remove the trailing character. |
| A wrong argument count | `substring(s)` | Fix the call. An unknown function gives `CADB0407`. |
| An array column, or one column twice, in an index key | `CREATE INDEX ON t (tags)`, `(year, YEAR)` | Put the column in `INCLUDE`. Key names ignore letter case. |
| A date or datetime field out of range | `DATE '2026-02-30'` | The message names the field. Fix the value. |
| Incompatible `ARRAY[...]` elements | `ARRAY[1, true]` | Cast to one type. `ARRAY[1, 2.5]` now works as `FLOAT64`. |

These are not retryable. A gRPC client can replace a surrogate half with U+FFFD
before it sends, and the server cannot detect that change. Validate text before
you encode it.

`COALESCE`, `IFNULL`, and `NVL` now stop at the first value that is not NULL:
`COALESCE(1, 1 / 0)` returns 1. A proven unused branch is skipped, but a
row-dependent condition cannot hide a constant division error. A known type
mismatch still fails: `COALESCE(1, upper('a'))` is an error.

## 21. Syntax error at an invisible character (`CADB0406`)

The parser refuses an unknown character outside a literal, quoted identifier,
or comment. The message gives the line and column.

Checks:

1. Go to the line and column in the message.
2. Look for a non-breaking space (U+00A0), a byte-order mark (U+FEFF), a stray
   backslash, or a bare `$`. SQL copied from a web page or a document often has
   them.
3. Look for a raw line break or tab inside a string literal or quoted identifier.
4. Look for a second statement in the same request. A request holds one
   statement. Repeated trailing semicolons are allowed.

Fixes:

- Retype the whitespace as plain spaces.
- Use an escape string for a line break: `E'line\nnext'`.
- Split a script into one request per statement. A client that runs scripts
  sends each statement as its own request.
- Replace a comparison chain `a = b = c` with `a = b AND b = c`.
- Replace an expression in an `IN` list, such as `IN (x + 1, 2)`, with a
  subquery or separate comparisons. Columns and constants are allowed.

## 22. Detected storage damage (`CADB0837`)

A RocksDB or Solarium store that detects damage stops serving data. The node
gives up leadership and does not campaign.

Checks:

1. `GET /v1/cluster/health` on each node. A storage fault makes `ready` false
   and returns HTTP 503. HTTP 503 with `leaderlessPartitions` and no fault is a
   different problem: see playbook 11. Read `storageFault` and `partitionStorageFaults` in the
   body. With authentication on, only a superuser sees these details.
   `commitStalled` with `stalledPartitions` marks a replica that can't catch
   up through backfill or a snapshot.
2. Check the log for a Critical message about lost acknowledged log entries. By
   default (`kahuna.raft_lost_acknowledged_entries_policy: quarantine`) such a
   replica does not vote or campaign until its leader repairs it.

Fixes:

- Never treat `CADB0837` as an empty result, and do not retry it as a conflict.
- Keep the node out of service. Let the surviving replicas serve the data, or
  restore a backup. See the `camusdb-migrations-and-recovery` skill.
- The endpoint does not scan for damage or repair it. SQLite has no page
  checksums, so detection there is weaker.

## 23. Historical read fails (`CADB0847`, `CADB0409`, `CADB0850`)

Match the code first:

| Code | Cause | Fix |
| --- | --- | --- |
| `CADB0409` | A bad value: malformed, positive offset (`'+10s'`), future, or at or before the epoch. Or the clause is misplaced: in an explicit transaction, in a subquery or CTE body, on a set-operation operand, or in a subquery of a write. | Use a past time in autocommit. Write the clause once, on the outer query or on the outer source of `INSERT ... SELECT` or CTAS. Wrap a `UNION` in a derived table. |
| `CADB0850` | On a branch, the snapshot is older than the fork. | Query the source database from `SHOW ANCESTORS FROM <branch>`. |
| `CADB0537` | A `TRUNCATE` came after that time. | Recover the old rows with `RELINK`. |
| `CADB0847` | Retention removed the history. | See below. |

```sql
-- Read a set operation at a past time: the clause goes on the outer query
SELECT * FROM (
  SELECT id FROM orders UNION SELECT order_id FROM refunds
) AS ids AS OF SYSTEM TIME '-10m';
```

`CADB0847 SnapshotTooOld` (HTTP 409) means retention removed history that a
snapshot read needs. CamusDB fails rather than return missing rows or older
values. Two reads can get it: an `AS OF SYSTEM TIME` read, and a long snapshot
transaction.

Checks:

1. Compare the read timestamp with the retention window.
2. `SHOW VARIABLES LIKE 'kahuna.persistent\_revision%'`.
   `kahuna.persistent_revision_retention_age_seconds` keeps old revisions for
   that age. With neither retention key set, it follows
   `kahuna.pitr_window_seconds` (3,600 by default). `0` turns age pruning off.
   `kahuna.persistent_revision_retention_count` caps revisions per key. Its
   default, `0`, turns count pruning off.
3. A read before a `TRUNCATE` cut gives `CADB0537` instead. That is a
   different fix: `CREATE TABLE ... RELINK TO`.

Fixes:

- Do not retry at the same timestamp. Pruned history does not come back.
- Choose a newer `AS OF SYSTEM TIME` timestamp.
- For a long snapshot transaction, roll back and begin a new transaction.
- Raise retention before running work that needs older history. Set it under
  `kahuna:` in `config.yml` and restart. `SET CLUSTER SETTING` rejects every
  `kahuna.*` key. A nonzero age must be at least `kahuna.pitr_window_seconds`.
- A branch protects its fork snapshot with holds, apart from the age window.

## 24. Recursive query fails with `CADB0560`

`CADB0560 RecursiveQueryLimitExceeded` (HTTP 400) means a `WITH RECURSIVE`
query passed one of two limits. A retry of the same query hits the same limit.

| Setting | Default | Counts |
| --- | --- | --- |
| `max_recursive_cte_iterations` | `10000` | Recursive steps that produce rows |
| `max_recursive_cte_rows` | `10000000` | Total rows per run, seed rows included |

Checks:

1. Look for a stopping predicate in the recursive term, such as a depth bound.
   Recursion ends only when a step produces no rows. On a cyclic graph,
   `UNION ALL` keeps repeating rows. `UNION` drops repeated rows, but a changing
   depth or path column keeps them distinct.
2. Count the readers of the CTE. A single reader can stream rows, so its `LIMIT`
   can stop recursion early. With several readers, CamusDB computes the whole
   result first, and an outer `LIMIT` does not stop recursion.

Fixes:

- Add a terminating predicate, such as `WHERE depth < 20`.
- Raise a limit with `SET CLUSTER SETTING` only after you check the query. Both
  are runtime cluster settings. `0` disables a limit.
- A deep chain of CTEs that reuse each other can fail with `CADB0413` instead.
  See the `CADB0413` row in `error-codes.md`.

## 25. Statement stopped by a limit (`CADB0562`, `CADB0561`, `CADB0563`, `CADB0564`)

Each limit is a runtime cluster setting. A retry of the same statement hits
the same limit, unless load made it slow.

| Code | Limit | Default |
| --- | --- | --- |
| `CADB0562` | `statement_timeout_ms`: run time of one statement | `0` (off) |
| `CADB0561` | `max_table_function_rows`: rows from one read of a function in `FROM` | `5000000` |
| `CADB0564` | `max_tables_per_statement`: tables read, with subqueries and view bodies | `64` |
| `CADB0563` | View limits, such as `max_view_expanded_relations` (`10000`) and `max_view_expanded_nodes` (`2000000`) | Named in the message |

For `CADB0562`:

- The timeout covers reads and writes, also the load of
  `CREATE TABLE ... AS SELECT`. A commit and schema DDL, such as an index
  backfill, can run past it.
- An autocommit statement rolls back. Each automatic retry of a Serializable
  autocommit statement gets a new deadline.
- In an explicit transaction, the transaction becomes rollback-only. Roll back
  before you retry.
- Check `SHOW VARIABLES LIKE 'statement\_timeout%'`, then speed the statement
  up with `EXPLAIN`, or raise the limit.

```sql
SET CLUSTER SETTING statement_timeout_ms = 30000;
```

For the others:

- `CADB0561`: narrow the function's arguments. A `LIMIT` stops the read early
  only when no sort or aggregate needs all the rows.
- `CADB0564` and `CADB0563`: split the statement, flatten the view graph, or
  store an intermediate result. With the defaults, `CADB0564` usually stops a
  deep view chain first.
- `0` or less turns a limit off. Raise one only after you check the statement.

## 26. Schema change in a transaction refused or waiting (`CADB0538`, `CADB0504`)

Transactional DDL is on by default (`transactional_ddl_enabled: true`). A
schema statement in an explicit transaction commits and rolls back with it.
`ROLLBACK` discards the schema change too.

Checks:

1. Read the `CADB0538` message. These statements need autocommit: `TRUNCATE`,
   `ALTER TABLE ... REWRITE STORAGE`, `ALTER SEQUENCE ... RESTART`,
   `CREATE MATERIALIZED VIEW`, `REFRESH MATERIALIZED VIEW`, and
   `CREATE TABLE ... RELINK`. So does a drop of a materialized view that an
   interrupted refresh left storage for.
2. Other `CADB0538` causes: a schema change in a second database in the same
   transaction, or an index build or column fill on a committed table after
   the transaction changed its schema, wrote its rows, or took row locks
   (`SELECT ... FOR UPDATE`, Serializable locking reads).
3. A schema change that fails with `CADB0504` after 30 seconds waited for the
   database's DDL lock. The first schema change of a transaction holds it until
   the transaction ends. Autocommit schema statements on one node hold the lock
   together, and the first schema change of a transaction waits until they end. Run
   `SHOW CLUSTER TRANSACTIONS` and look for `holds_ddl_lock = true`.
4. `COMMIT` fails with `CADB0502` when another schema change committed while
   the transaction was open. A write planned on the old schema can get
   `CADB0502` too.

Fixes:

- Roll back. Run the refused statement in autocommit.
- On a committed table, put the index build or column fill first in the
  transaction, before writes and locking reads.
- Kill an idle holder of the DDL lock with `KILL TRANSACTION`. Waiters get the
  lock in arrival order across the cluster. Writes never wait for it.
- Replay a `CADB0502` or `CADB0504` from `BEGIN`.
- If `COMMIT` returns `CADB0509`, send `COMMIT` again on the same transaction.
  The row writes can already be committed.
- To restore the old rule, where each schema statement commits at once, set
  `transactional_ddl_enabled = false`. Server statements such as
  `CREATE DATABASE` and `GRANT` always commit separately.

## 27. Write refused in a read-only transaction (`CADB0849`)

A read-only transaction refuses `INSERT`, `UPSERT`, `UPDATE`, `DELETE` (joined
forms too), `CREATE TABLE ... AS`, schema statements, `COMMENT ON`,
`REFRESH MATERIALIZED VIEW`, `nextval()`, and `setval()`. Nothing changes, and
the transaction aborts. `SELECT ... FOR UPDATE` returns `CADB0400` there.

Checks:

1. Find how the transaction became read-only: `SET TRANSACTION ISOLATION LEVEL
   SERIALIZABLE READ ONLY`, `"transactionMode": "ReadOnly"` over HTTP, or
   `TRANSACTION_MODE_READ_ONLY` over gRPC.
2. A `SET TRANSACTION` that names neither `READ ONLY` nor `READ WRITE` keeps
   the current mode. It doesn't make the transaction writable.
3. `SET TRANSACTION ... READ WRITE` after the snapshot is fixed returns
   `CADB0400`.

Fixes:

- Roll back. Start a read-write transaction for the writes.
- An autocommit `SELECT nextval(...)` with no mode works. With
  `"transactionMode": "ReadOnly"`, it returns `CADB0849`.

## 28. A user keeps access after `REVOKE`

`REVOKE` removes a privilege at its own scope only: global `*.*`, database
`app.*`, or table `app.orders`. A grant at another scope stays. A `REVOKE` that
removes less than it names succeeds with a warning:

```text
REVOKE removed nothing: reader has no SELECT grant on app.orders. The grant on app.* still gives SELECT.
```

Fixes:

- Read the warnings of the `REVOKE` result. They name the broader grants.
- Run `SHOW GRANTS FOR <user>`, then revoke at the scope that holds the grant.

For routines, also check `SHOW GRANTS FOR PUBLIC`. `PUBLIC` has `EXECUTE` on functions
by default. After a revoke, column defaults, `CHECK` constraints, and triggers can still
call the function.

## 29. Login refused with `CADB0518`

The code has two causes:

| Cause | How to see it | Action |
| --- | --- | --- |
| Rate limit of the account or the source address | HTTP `Retry-After` (seconds), or the gRPC trailer `camus-retry-after-ms` | Wait for that time. |
| Too many password checks at the same time on the node | No wait time in the response | Retry after a short random delay. The rate counters did not change. |

Find the client that logs in for each request. A client must keep its token and renew it
before `expiresAtUnixMs`.

## 30. Schema change refused with `CADB0856`

A node runs a build that cannot apply the change. The message names the nodes. The
statements that can return it:

- `BEGIN EDITION`. A node that does not answer has the same effect.
- `CREATE`, `DROP`, or `ALTER PROCEDURE` of an inline procedure.
- `GRANT EXECUTE` or `REVOKE EXECUTE` for `PUBLIC`.

Upgrade or start the nodes in the message, then run the statement again. In an explicit
transaction, `COMMIT` does the check again.

## 31. Requests fail with `CADB0853` or `CADB0858` during a migration

The application runs while a schema edition changes the schema.

1. Run `SHOW EDITIONS` to see the current edition and the previous one.
2. Find the edition that the client names. It is the part after `@` in the database
   name, such as `shop@v2`. No suffix means the previous edition until completion.
3. `CADB0853`: the client names a retired edition. Change the connection string.
4. `CADB0858`: the deadline closed the previous edition. Deploy the new application
   version, or set a new deadline to open it again.

For the full workflow, use the `camusdb-migrations-and-recovery` skill.

## Docs

- https://camusdb.github.io/docs/query-activity
- https://camusdb.github.io/docs/slow-query-log
- https://camusdb.github.io/docs/statement-stats
- https://camusdb.github.io/docs/engine-stats
- https://camusdb.github.io/docs/performance-diagnostics
- https://camusdb.github.io/docs/sql-transactions#failed-statements
- https://camusdb.github.io/docs/sql-transactions#transactional-schema-changes
- https://camusdb.github.io/docs/sql-transactions#read-only-transactions
- https://camusdb.github.io/docs/serializable-transactions#row-lock-waits
- https://camusdb.github.io/docs/serializable-retries
- https://camusdb.github.io/docs/settings-reference#statement-timeout
- https://camusdb.github.io/docs/logical-dump-and-reimport
- https://camusdb.github.io/docs/transaction-priority
- https://camusdb.github.io/docs/transaction-limits
- https://camusdb.github.io/docs/spill-to-disk
- https://camusdb.github.io/docs/distributed-schema
- https://camusdb.github.io/docs/wal-recovery
- https://camusdb.github.io/docs/connection-model
- https://camusdb.github.io/docs/cluster
- https://camusdb.github.io/docs/node-stats
- https://camusdb.github.io/docs/time-travel-reads
- https://camusdb.github.io/docs/sql-queries#recursive-ctes
- https://camusdb.github.io/docs/functions-set-returning#row-limit
- https://camusdb.github.io/docs/views#size-limits
- https://camusdb.github.io/docs/sql-authentication
- https://camusdb.github.io/docs/schema-editions
- https://camusdb.github.io/docs/csharp-extensions
