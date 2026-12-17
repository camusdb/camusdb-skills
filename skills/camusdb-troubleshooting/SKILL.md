---
name: camusdb-troubleshooting
description: Diagnoses CamusDB errors and runtime problems. Explains the cause, fix, and retry rule of any CADBxxxx code, such as CADB0502 TransactionConflict, CADB0504, CADB0509, CADB0506, CADB0503, CADB0536, CADB0538, CADB0556, CADB0558, CADB0562, CADB0824, CADB0847, CADB0849, CADB0400, CADB0406, CADB0420, CADB0600, CADB0517, CADB0837 StorageCorrupted, inline C# codes CADB0838 to CADB0852, or schema edition codes CADB0853 to CADB0859. Diagnoses slow, stuck, or blocked workloads with SHOW QUERIES, SHOW TRANSACTIONS, KILL TRANSACTION, CANCEL QUERY, SHOW CONNECTIONS, SHOW SLOW QUERIES, SHOW STATEMENT STATS, SHOW INDEX USAGE, SHOW ENGINE STATS, SHOW PARTITIONS, SHOW VARIABLES, /v1/cluster/health, and the operator dashboard. Use when a user pastes a CamusDB error, an HTTP "status":"failed" body, a gRPC camus-error-code trailer, or a "Slow dispatch" log line, or reports latency spikes, hung queries, idle transactions that hold locks, conflicts, refused writes, statements that fail after an upgrade, or nodes that disagree.
---

# CamusDB troubleshooting

This skill turns a CamusDB error or symptom into a cause and a fix. It covers
every `CADBxxxx` code and the built-in observability tools. Query-plan tuning is
out of scope here. For plans and indexes, use the `camusdb-query-performance`
skill. For writing retry code, use the `camusdb-transactions` skill.

## Workflow

1. **Capture the facts.** Get the exact code, the message, the statement, the
   transport (HTTP, gRPC, driver), the node, and whether the statement ran in an
   explicit transaction or in autocommit.
2. **Error code present?** Look it up in
   [references/error-codes.md](references/error-codes.md). State the name, the
   cause, the fix, and the retry class.
3. **Apply the retry class.** Replay, retry, resend the finalize, fix first, or
   escalate. See "Retry classes" below.
4. **No code, or a performance symptom?** Match the symptom in the triage table
   below. Read [references/symptom-playbooks.md](references/symptom-playbooks.md)
   for the step-by-step checks.
5. **Collect evidence per node.** Most tools are node-local. Run them on each
   node, or use the `CLUSTER` forms where they exist.
6. **Escalate corruption codes.** For `Operator` codes, collect logs and the
   tool output. Do not suggest blind retries.
7. **Explain the fix in CamusDB terms.** Check the "Common mistakes" list before
   you suggest a habit from another database.

## Where the code appears

| Surface | Location |
| --- | --- |
| HTTP | `{"status": "failed", "code": "CADB0502", "message": "..."}` |
| HTTP streaming | The last trailer line, possibly after HTTP `200` |
| gRPC unary or streaming | The `camus-error-code` trailer |
| gRPC batch | The `BatchError` message of the operation |
| Drivers | The exception or error object: .NET `CamusException.Code`; TypeScript and Python expose the code too. `CADB0001` and `CADB0000` are driver connection codes. |
| Slow query log | The `error_code` column of a failed entry |

## Code families

| Prefix | Area |
| --- | --- |
| `CADB00xx` | Catalog, metadata, storage state. Many are corruption signals. |
| `CADB03xx` | Integrity constraints: unique, not null, check, foreign key. |
| `CADB04xx` | Invalid SQL, input, or expression shape. |
| `CADB05xx` | Transactions, schema, prepared statements, auth, views, sequences, query cancel, transaction kill, row locks, node and statement limits. |
| `CADB06xx` | Configuration validation. |
| `CADB07xx` | Backup and point-in-time recovery. |
| `CADB08xx` | C# extensions, inline functions, triggers, and procedures. Schema editions (`CADB0853` to `CADB0859`). Also `CADB0824`, an aborted transaction, `CADB0837`, detected storage damage, and the snapshot and read-only codes `CADB0847`, `CADB0849`, `CADB0850`. |

## Retry classes

| Class | Codes | Action |
| --- | --- | --- |
| Replay | `CADB0502`, `CADB0504`, `CADB0505` | The driver retry helpers replay the whole callback, with backoff. A custom client replays from `BEGIN`. |
| Finalize | `CADB0509` | The driver's commit or rollback resends the same finalize. If it still fails, resend it for the same transaction id. Never replay. After an autocommit `CADB0509`, check whether the write applied. |
| Retry | `CADB0503`, `CADB0520` (after re-prepare), `CADB0532`, `CADB0534`, `CADB0535`, `CADB0558`, `CADB0567` and `CADB0568` (resend the kill), `CADB070A`, `CADB070D` | Retry after the condition clears. |
| After fix | `CADB0516`, `CADB0518`, `CADB0536`, `CADB0817`, `CADB0834`, `CADB0845`, `CADB0848`, `CADB0856`, `CADB0859` | Fresh credentials, wait out the rate limit, free disk, deploy the extension file, or upgrade the nodes. Then retry. |
| Fix first | `CADB0506`, `CADB0538`, `CADB0555`, `CADB0556`, `CADB0560`, `CADB0562`, `CADB0565`, `CADB0824`, `CADB0847`, `CADB0849`, and most `03xx`, `04xx`, `05xx` codes | Change the request, data, schema, or limit. A retry fails again. For `CADB0847`, read at a newer timestamp. |
| Operator | `CADB0014`, `CADB0099`, `CADB0559`, `CADB0569`, `CADB0701`, `CADB0704`, `CADB0706`, `CADB070F`, `CADB0837` | Investigate. Collect logs. Never retry `CADB0837` or read it as an empty result. |

## The most common errors

**`CADB0502 TransactionConflict`.** A lock conflict, a conflicting write, or a
schema change under the transaction. The message samples the contended keys.
Under wait-die, a younger transaction that holds a lock fails at once; an older
one waits up to `lock_wait_deadline_ms` (500 ms). Replay from `BEGIN`. If it is
frequent, shard the hot row, shorten transactions, and look for idle blockers.

**`CADB0504 TransactionMustRetry`.** A transient condition exhausted the
server's internal retries: admission, routing, leader change, transport,
range-lock wait, a 30-second wait for the DDL lock, a schema change behind an
unsettled writer, or an unservable range.
Nothing was written. Replay with backoff. If it spikes, check admission gauges,
elections, and DDL lock holders.

**`CADB0505 TransactionLifetimeExceeded`.** A serializable read-write
transaction stayed open past 1 hour. Replay and shorten it.

**`CADB0509 TransactionFinalizeUnresolved`.** The commit outcome is unknown
after 15 seconds (`transaction_finalize_retry_budget_ms`) of server retries. The
commit may have applied. Resend the same finalize. A replay risks applying the
work twice. The node keeps resolving it in the background. After an autocommit
`CADB0509`, check whether the write applied before you send it again.

**`CADB0506 TransactionMutationLimitExceeded`.** The transaction exceeds
20,000 row and index mutations. A retry fails again. Split the work into
batches, or use `TRUNCATE` to empty a table.

**`CADB0503 SchemaCatchingUp`.** The node is more than one schema version
behind after DDL, or can't renew its schema lease. It rejects reads and writes
for that database until it catches up. Retry later or on another node.

**`CADB0536 InsufficientDiskSpace`.** Free space is below
`min_free_disk_bytes`. Every DML statement is refused, `DELETE` too; reads and
DDL still work. Check `belowWatermark` in `GET /v1/admin/stats`. Free disk,
then retry.

**`CADB0538 StatementNotAllowedInTransaction`.** Transactional DDL is on by
default, so most DDL runs inside `BEGIN`. `TRUNCATE`, `ALTER TABLE ... REWRITE
STORAGE`, `ALTER SEQUENCE ... RESTART`, `CREATE MATERIALIZED VIEW`, `REFRESH
MATERIALIZED VIEW`, and `CREATE TABLE ... RELINK` still need autocommit. So
does DDL in a second database, and an index build after writes to a committed
table. Roll back. See playbook 26.

**`CADB0824 TransactionRollbackOnly`.** An earlier statement failed, so the
explicit transaction is aborted. CamusDB has no savepoints. Roll back, and stop
catching the error and continuing. Over HTTP and gRPC, the same mistake shows as
`CADB0400` "Unknown transaction". A syntax error (`CADB0406`) doesn't abort the
transaction in the current release; roll back after any error anyway.

**`CADB0555 LockNotAvailable`.** `SELECT ... FOR UPDATE NOWAIT` met a held row. The
transaction ended. Do not replay automatically. The application decides.

**`CADB0556 ResultSetTooLarge`.** A buffered result passed its row or byte cap. The
statement rolled back. Use a streaming transport, or page it.

**`CADB0558 ConcurrencyLimitExceeded`.** The node has too many open explicit
transactions or cluster fan-outs. Retry after a back-off. Look for leaked
transactions in `SHOW TRANSACTIONS`.

**`CADB0562 StatementTimeout`.** The statement ran past `statement_timeout_ms`
(a cluster setting, `0` and off by default). An autocommit statement rolls back.
In an explicit transaction, roll back before you retry. Speed it up, or raise
the limit. Related limits: `CADB0561`, `CADB0563`, `CADB0564` (playbook 25).

**`CADB0565 TransactionKilled`.** `KILL TRANSACTION` rolled back the
transaction. Its next statement and `COMMIT` fail; its `ROLLBACK` succeeds.
Begin a new transaction. It isn't retried automatically.

**`CADB0849 ReadOnlyTransaction`.** A write, DDL, `nextval()`, or `setval()` in
a read-only transaction. Nothing changed, and the transaction aborted. Use a
read-write transaction for the writes.

**`CADB0517 InsufficientPrivilege`.** With auth on, the node diagnostics need a
superuser or `GRANT MONITOR ON *.* TO user`. `SHOW CLUSTER SETTINGS` needs a
superuser. A call to a routine needs `EXECUTE` (procedures have no `PUBLIC` grant).

**`CADB0010 DatabaseDoesntExist`.** The database was never created, or the
caller has no grant on it. Both cases return the same code on purpose.

**`CADB0400 InvalidInput` before any row is read.** Newer builds refuse a
non-boolean `WHERE` (`WHERE 1`), a constant division by zero, a negative `LIMIT`
or `OFFSET`, an ambiguous `ORDER BY` name, an array or repeated index key
column, malformed JSON on any REST endpoint, and half of a surrogate pair in a
string parameter. The statement fails even on an empty table. Fix the request.

**`CADB0406 SqlSyntaxError` at an odd position.** An unknown or invisible
character, such as a non-breaking space, an expression in an `IN` list, or a
second statement in one request. The message gives the line and column.

**`CADB0837 StorageCorrupted`.** The store detected damage and stopped. Not
retryable. Check `GET /v1/cluster/health` and keep the node out of service.

**`CADB0838` to `CADB0852`.** Mostly inline C# errors: compile, refused construct,
budget, feature off, missing owner, or the definition rate limit. See the
`camusdb-csharp-extensions` skill.

**`CADB0853` to `CADB0859`.** Schema editions, and a node build that is too old
(`CADB0856`). See playbooks 30 and 31.

**`CADB0847 SnapshotTooOld`.** Retention removed history that a snapshot read
needs. CamusDB fails instead of returning missing rows. Do not retry the same
timestamp. Read at a newer one, or begin a new transaction. `CADB0409` is a bad
`AS OF SYSTEM TIME` value or placement; `CADB0850` is a branch read before the
fork.

**`CADB0560 RecursiveQueryLimitExceeded`.** A recursive CTE passed
`max_recursive_cte_iterations` or `max_recursive_cte_rows`. Add a stopping
predicate, or raise the limit after you check the query.

## Triage by symptom

| Symptom | First tool | Playbook |
| --- | --- | --- |
| Many `CADB0502` | Error message key sample, `SHOW CLUSTER TRANSACTIONS` | 1 |
| `CADB0504` spikes | `SHOW ENGINE STATS LIKE 'kahuna.tx_admission%'` | 2 |
| Locks held, DDL waits, or a kill returns `CADB0566` to `CADB0569` | `SHOW CLUSTER TRANSACTIONS` | 3 |
| One query slow now | `SHOW QUERIES`, then `EXPLAIN` | 4 |
| Queries were slow earlier | `SHOW SLOW QUERIES` | 5 |
| Latency spikes once a minute, "Slow dispatch" log lines | `SHOW ENGINE STATS LIKE 'raft.executor%'`, twice | 6 |
| Node saturated | `raft.executor.rejections_total`, `SHOW PARTITIONS` | 7 |
| Writes refused | `GET /v1/admin/stats`, `CADB0536` | 8 |
| Spill errors, or slow hash joins with spill off | `CADB0507`, `CADB0549`, `join.nested_loop_fallbacks` | 9 |
| Reads and DML refused after DDL | `CADB0503` | 10 |
| Errors after restart or failover | Logs, `CADB0504`, `CADB0509`, `CADB0535` | 11 |
| Nodes behave differently | `SHOW VARIABLES` on each node | 12 |
| Wrong results, no error | Quoting, TTL, isolation, casts | 13 |
| `CADB0824`, or "Unknown transaction" after an error | The earlier failed statement | 14 |
| `UPDATE` or `DELETE` now fails with `CADB0400` on types | The operator and types in the message | 15 |
| `SUM` or arithmetic fails with `CADB0420` | Operands and totals | 16 |
| Result too large, `CADB0556` | Transport, `LIMIT` | 17 |
| Too many open transactions, `CADB0558` | `SHOW TRANSACTIONS`, `idle_ms` | 18 |
| Node refuses to start, `CADB0600` routing mode | `key_range_sharding` setting | 19 |
| Statement fails with `CADB0400` after an upgrade | The message and the SQL | 20 |
| `CADB0406` at an invisible character | The line and column in the message | 21 |
| `CADB0837`, or health endpoint returns 503 | `GET /v1/cluster/health` body | 22 |
| Historical read fails: `CADB0847`, `CADB0409`, `CADB0850` | Read timestamp, clause placement, retention | 23 |
| Recursive CTE fails with `CADB0560` | The stopping predicate, the two limits | 24 |
| `CADB0562`, `CADB0561`, `CADB0563`, or `CADB0564` | The limit setting | 25 |
| DDL in `BEGIN` fails with `CADB0538`, or waits, then `CADB0504` | `holds_ddl_lock` in `SHOW CLUSTER TRANSACTIONS` | 26 |
| Write refused with `CADB0849` | How the transaction became read-only | 27 |
| A user keeps access after `REVOKE` | The `REVOKE` warning, `SHOW GRANTS FOR` | 28 |
| Login refused with `CADB0518` | `Retry-After`, or its absence | 29 |
| DDL refused with `CADB0856` | The nodes in the message | 30 |
| `CADB0853` or `CADB0858` during a migration | `SHOW EDITIONS`, the `@edition` suffix | 31 |

## Observability tools

```sql
-- What runs now, and which transactions are open (node, or every node)
SHOW QUERIES;
SHOW CLUSTER QUERIES;
SHOW TRANSACTIONS;
SHOW CLUSTER TRANSACTIONS;
SHOW CONNECTIONS;
CANCEL QUERY 'b71a90e314-45';                    -- reads only
KILL TRANSACTION 'b71a90e314-t1764000000000.3';  -- rolls back, frees locks

-- Slow statements, totals per shape (both off by default), index use
SHOW SLOW QUERIES LIKE '%orders%';
SHOW STATEMENT STATS LIKE '%orders%';
SHOW CLUSTER INDEX USAGE FROM orders;

-- Engine metrics since process start (take two readings, subtract)
SHOW ENGINE STATS LIKE 'raft.wal%';

-- Raft leaders, terms, and follower lag as this node sees them
SHOW PARTITIONS;

-- Effective configuration and where each value came from
SHOW VARIABLES LIKE 'slow\_query%';
```

Rules for reading them:

- `SHOW ENGINE STATS`, `SHOW SLOW QUERIES`, `SHOW STATEMENT STATS`,
  `SHOW INDEX USAGE`, `SHOW PARTITIONS`, `SHOW VARIABLES`, and the dashboard
  metrics are node-local. Query every node.
- Engine counters, statement totals, and histograms never reset. One reading tells
  you nothing about a rate.
- The slow query log (`slow_query_log_enabled`) and statement statistics
  (`statement_stats_enabled`) are off by default. Turn either on with
  `SET CLUSTER SETTING`, with no restart. Both are lost on restart.
- An idle explicit transaction is not in `SHOW QUERIES`. Find it in
  `SHOW TRANSACTIONS`: `state = 'idle'`, a large `idle_ms`, and
  `modified_keys > 0` or `holds_ddl_lock = true` for a blocker.
- `CANCEL QUERY` stops reads only. `KILL TRANSACTION` rolls back an open
  transaction and frees its locks. Both accept a bound string id (`@id`). There
  is no `KILL CONNECTION`.
- `LIKE` in these statements is case-sensitive. Names are lowercase. `_` matches
  one character. Escape it for a literal underscore: `'ttl\_%'`.
- The operator dashboard is on the node's HTTP port. Its **Activity** view can
  cancel a read or kill a transaction. It keeps no history.
- For history and alerts, enable the `diagnostics:` section (Prometheus at
  `/metrics`, optional OTLP traces). Each node exports its own metrics.

Read [references/observability.md](references/observability.md) for every
column, metric name, setting, permission, and log line.

## Query plans, briefly

`full_scan = true`, or `rows_read` far above `rows_returned`, means the plan
needs work: run `EXPLAIN ANALYZE`. `spilled = true` means memory: add a `LIMIT`
or review the spill threshold. Use the `camusdb-query-performance` skill.

## Common mistakes

- **Replaying after `CADB0509`.** It is not like a PostgreSQL serialization
  failure. The commit may have applied. Resend the same finalize.
- **Retrying `CADB0506`.** Like a Spanner mutation-limit error, it is
  permanent for that transaction shape. Split the work. CamusDB counts the row,
  the primary-key entry, each secondary index entry, and each out-of-line value.
- **Looking for `pg_stat_activity`, `pg_locks`, or `SHOW PROCESSLIST`.** Use
  `SHOW QUERIES`, `SHOW TRANSACTIONS`, and `SHOW CONNECTIONS`. For
  `pg_stat_statements`, use `SHOW STATEMENT STATS`.
- **Catching an error and continuing in the same transaction** (MySQL and Oracle
  habit). Any failed statement aborts it. Roll back and start again.
- **`pg_cancel_backend`, `pg_terminate_backend`, `KILL QUERY`, or
  `KILL CONNECTION`.** Use `CANCEL QUERY '<query_id>'` to stop a read. Use
  `KILL TRANSACTION '<transaction_id>'` to roll back a transaction.
- **`SHOW GLOBAL STATUS` or `SET GLOBAL`.** Use `SHOW ENGINE STATS` for metrics.
  Use `SET CLUSTER SETTING` and `RESET CLUSTER SETTING` for `runtime` settings.
  A `restart` setting returns `CADB0400`; edit `config.yml` and restart.
  `SHOW VARIABLES` is read-only.
- **Reading `config.yml` to learn the running config.** `SHOW VARIABLES` shows the
  effective value and its `source`.
- **Expecting cluster-wide answers from one node.** Only the `SHOW CLUSTER` forms of
  `QUERIES`, `CONNECTIONS`, `TRANSACTIONS`, and `INDEX USAGE` span the cluster.
- **Expecting long lock waits or a lock-timeout error.** CamusDB uses
  wait-die. A younger transaction that holds a lock fails at once with
  `CADB0502`. An older one waits at most `lock_wait_deadline_ms` (default
  500 ms). Then it fails with a retryable error.
- **Expecting DDL inside `BEGIN` to commit at once.** Transactional DDL is on by
  default. `ROLLBACK` undoes it, and the transaction holds the database's DDL
  lock until it ends. Other DDL of that database waits.
- **Double-quoted identifiers.** In CamusDB, double quotes make a string
  literal. Use backticks for identifiers. A wrong quote can give wrong results
  with no error.
- **Expecting an empty result for history past retention, or retrying it.**
  CamusDB fails with `CADB0847` instead of returning missing rows. Pruned
  history does not come back, so read at a newer timestamp. A read before a
  `TRUNCATE` cut is a different error, `CADB0537`.

## References

Read these files when the task needs the detail:

- [references/error-codes.md](references/error-codes.md): every code with name,
  meaning, fix, and retry class, and the many causes of `CADB0400`. Read it for
  any `CADBxxxx` code.
- [references/symptom-playbooks.md](references/symptom-playbooks.md): ordered
  checks and fixes for 31 symptoms.
- [references/observability.md](references/observability.md): columns,
  metrics, settings, permissions, and log lines of each tool. Read it before
  you interpret `SHOW TRANSACTIONS`, `SHOW PARTITIONS`, or engine metrics.

Public docs:

- https://camusdb.github.io/docs/error-codes
- https://camusdb.github.io/docs/performance-diagnostics
- https://camusdb.github.io/docs/engine-stats
- https://camusdb.github.io/docs/query-activity
- https://camusdb.github.io/docs/slow-query-log
- https://camusdb.github.io/docs/statement-stats
- https://camusdb.github.io/docs/index-usage
- https://camusdb.github.io/docs/show-variables
- https://camusdb.github.io/docs/sql-inspection#raft-partitions
- https://camusdb.github.io/docs/node-stats
- https://camusdb.github.io/docs/operator-dashboard
- https://camusdb.github.io/docs/connection-model
- https://camusdb.github.io/docs/wal-recovery
- https://camusdb.github.io/docs/serializable-retries
- https://camusdb.github.io/docs/serializable-transactions#row-lock-waits
- https://camusdb.github.io/docs/sql-transactions
- https://camusdb.github.io/docs/transaction-limits
- https://camusdb.github.io/docs/settings-reference#statement-timeout
- https://camusdb.github.io/docs/time-travel-reads
- https://camusdb.github.io/docs/sql-queries#recursive-ctes
- https://camusdb.github.io/docs/cluster#check-storage-health
- https://camusdb.github.io/docs/csharp-extensions
- https://camusdb.github.io/docs/sql-authentication#monitor-the-cluster
- https://camusdb.github.io/docs/schema-editions
- https://camusdb.github.io/docs/camusdb-dba
