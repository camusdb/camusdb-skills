---
name: camusdb-transactions
description: Guides writing and reviewing correct transactional code for CamusDB. Covers BEGIN, COMMIT, ROLLBACK, SET TRANSACTION ISOLATION LEVEL (SERIALIZABLE, READ ONLY, READ COMMITTED), SET TRANSACTION LOCKING and PRIORITY, wait-die lock waits, failed statements that abort a transaction (CADB0824, no savepoints), read-only refusals (CADB0849), DDL inside a transaction (transactional_ddl_enabled, CADB0538), SELECT FOR UPDATE NOWAIT or SKIP LOCKED, job queues, INSERT ON CONFLICT, UPSERT, retry helpers for CADB0502, CADB0504, CADB0505, CADB0509, CADB0503, CADB0506 and CADB0555, KILL TRANSACTION (CADB0565), statement_timeout_ms (CADB0562), the 20,000-mutation and one-hour limits, batching, hot rows, two-phase commit, commit timestamps, and AS OF SYSTEM TIME (CADB0409, CADB0847). Use when writing CamusDB transaction code or retry logic, with the .NET SerializableRetryHelper, TypeScript transaction() and withRetry(), or Python camusdb.run_transaction(), or when porting from PostgreSQL, MySQL, CockroachDB, or Spanner.
---

# CamusDB transactions

CamusDB runs every statement inside a transaction, serializable by default. A
serializable transaction can abort by design. The server never replays an
explicit transaction, but the .NET, TypeScript, and Python drivers have retry
helpers that do. Correct code needs the right isolation and mode, a replayable
callback, and a driver retry helper (or a loop that treats each code
differently). For an error that you must diagnose, use the
`camusdb-troubleshooting` skill.

## Workflow

Follow these steps for each unit of work:

1. Classify the work.
   - One statement: run it in autocommit. The server retries it with a bound.
   - Several writes that must commit together: use an explicit read-write
     transaction.
   - A consistent report of several queries: use `SERIALIZABLE READ ONLY`.
   - A read of a past state: use `AS OF SYSTEM TIME` in autocommit.
   - An insert that may hit an existing key: use `INSERT ... ON CONFLICT`.
   - A read that decides a later write on the same row: use `FOR UPDATE`.
2. Keep the default `SERIALIZABLE`. Choose `READ COMMITTED` only as a stated
   opt-out, with a reason.
3. Keep pessimistic locking unless contention is low and conflicts are rare.
4. Put every `SET TRANSACTION` statement right after `BEGIN`, before any read or
   write.
5. Make the body replayable. Move side effects (email, payment, queue publish)
   after a successful commit.
6. Do not catch a statement error and continue. Any failed statement aborts the
   transaction. Let the error reach the retry helper.
7. Wrap the whole unit of work in the driver's retry helper. Write your own loop
   only for a custom protocol client.
8. Estimate the mutation count. Batch the work if it nears 20,000 mutations.
9. Keep the transaction short. Let the driver keep it on its node.
10. Check for a hot row that every transaction updates. Shard it.

## Transaction syntax

```sql
BEGIN;                      -- or: START TRANSACTION;
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;   -- optional, the default
SET TRANSACTION LOCKING PESSIMISTIC;            -- optional, the default
SET TRANSACTION PRIORITY NORMAL;                -- optional, the default
UPDATE accounts SET balance = balance - 100 WHERE id = @from;
UPDATE accounts SET balance = balance + 100 WHERE id = @to;
COMMIT;                     -- or: ROLLBACK;
```

Rules:

- All of them must come before the first data statement. A late one fails with
  `CADB0400`. CamusDB does not ignore it.
- In application code, use the driver's transaction methods or the HTTP
  transaction endpoints. The HTTP SQL endpoints return `CADB0407` for `BEGIN`.
- Transactional DDL is on by default (`transactional_ddl_enabled`). Supported
  schema statements in an explicit transaction commit and roll back with it.
  The first one takes the database's DDL lock until the transaction ends. Read
  "Schema changes in a transaction" in
  [references/isolation-and-locking.md](references/isolation-and-locking.md)
  before you put DDL in a transaction.
- `TRUNCATE`, `ALTER TABLE ... REWRITE STORAGE`, `ALTER SEQUENCE ... RESTART`,
  `CREATE MATERIALIZED VIEW`, `REFRESH MATERIALIZED VIEW`, and
  `CREATE TABLE ... RELINK` fail inside an explicit transaction with
  `CADB0538 StatementNotAllowedInTransaction`, which aborts it. Run them in
  autocommit.

## Isolation and mode

| Statement | Use for |
| --- | --- |
| `SET TRANSACTION ISOLATION LEVEL SERIALIZABLE` | Default. Read-write. Protects against read skew, phantoms, write skew, and lost updates. |
| `SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ ONLY` | A report of several queries. One snapshot, fixed when this statement runs. Takes no lock and blocks no writer. Refuses writes, DDL, `nextval()`, and `setval()` with `CADB0849`. |
| `SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ WRITE` | The explicit form of the default mode. |
| `SET TRANSACTION ISOLATION LEVEL READ COMMITTED` | An explicit opt-out. `READ ONLY` cannot follow it in SQL. A client can start a Read Committed transaction as read-only. |

In a pessimistic Read Committed transaction, each `SELECT` reads its own
statement snapshot plus the transaction's own writes, and takes no range lock.
Read Committed gives up repeatable reads, phantom protection, and write-skew
protection. One `UPDATE` or `DELETE` still protects itself from a lost update:
it locks each candidate row, reads it again, and checks `WHERE` again. So write
read-modify-write as one statement:

```sql
-- Safe under both levels: adds to the latest committed balance.
UPDATE accounts SET balance = balance + 1 WHERE id = @id;
```

A `SELECT` followed by an `UPDATE` in a later statement is not protected under
Read Committed. Use Serializable or `SELECT ... FOR UPDATE`. `UPDATE ... FROM`
and `DELETE ... USING` are one statement too.

An autocommit `SELECT` reads one pinned snapshot at either level, with no lock.
For read-your-writes across nodes, the .NET and TypeScript gRPC clients carry
causal tokens for you. Python does not track them.

## Locking and conflicts

- Pessimistic (default): locks first. Conflicts surface at lock acquisition.
- Optimistic: writes validate at commit. Under `SERIALIZABLE`, single-key reads
  validate at commit (`serializable_optimistic_point_locks = true` restores
  point locks) and scans keep range locks. Under `READ COMMITTED`, no locks.
- Wait-die orders lock waits by age, for row locks and range locks. A
  transaction waits if it is older than the holder, or holds no lock and staged
  no write. A younger one that already holds a lock or a staged write fails at
  once with `CADB0502`. Age starts at the first read or write, not at `BEGIN`.
- One lock wait is capped by `lock_wait_deadline_ms` (default `500`). A row-lock
  wait then gives `CADB0502`, and a range-lock wait gives `CADB0504`.
- Many point read locks in one bucket escalate to one bucket lock (default
  `lock_escalation_threshold` is `1000`). Conflicts can then rise.

Read [references/isolation-and-locking.md](references/isolation-and-locking.md)
when you choose between the combinations or tune lock settings.

## A failed statement aborts the transaction

Any statement that fails inside an explicit transaction aborts it. This includes
a read, a cancelled statement, a statement over the statement timeout
(`CADB0562`), a write in a read-only transaction (`CADB0849`), and a statement
refused inside a transaction block. CamusDB has no savepoints. To continue, roll
back and start a new transaction. (The docs note that in the current release a
statement that fails to parse, `CADB0406`, does not abort it. Roll back after
any error anyway.)

| Next action | Engine rule | Over HTTP and gRPC |
| --- | --- | --- |
| Any statement, reads included | `CADB0824 TransactionRollbackOnly` | `CADB0400` "Unknown transaction" |
| `COMMIT` | Rolls back, reports `CADB0824` | `CADB0400` "Unknown transaction" |
| `ROLLBACK` | Ends the transaction | Succeeds as a no-op |

HTTP and gRPC roll the transaction back as soon as the statement fails. No
earlier write commits. Code that catches an error, such as a duplicate key, and
then runs more statements is wrong: nothing is stored. Prevent the expected
error in SQL instead:

```sql
BEGIN;
INSERT INTO users (id, email) VALUES (@id, @email)
  ON CONFLICT (id) DO NOTHING;
UPDATE users SET last_seen = @now WHERE id = @id;
COMMIT;
```

## Row locks and upserts

`SELECT ... FOR UPDATE [OF t] [NOWAIT | SKIP LOCKED]` locks each returned row
until the transaction ends. It needs a pessimistic read-write transaction. A held
row follows the wait-die rules: the statement waits, or gets `CADB0502`. With
`NOWAIT` it gives `CADB0555`. `SKIP LOCKED` leaves the row out and works at Read
Committed only, so a job queue runs at that level:

```sql
BEGIN;
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
SELECT id FROM jobs WHERE state = 'ready' ORDER BY id LIMIT 10 FOR UPDATE SKIP LOCKED;
UPDATE jobs SET state = 'running' WHERE id IN (@id1, @id2);
COMMIT;
```

Use `INSERT ... ON CONFLICT` or `UPSERT INTO` instead of a read followed by an
insert or update. It locks each key before it reads:
`ON CONFLICT (k) DO UPDATE SET n = counters.n + excluded.n`.

Read [references/locking-reads-and-upserts.md](references/locking-reads-and-upserts.md)
for the refused shapes, autocommit behavior, arbiter rules, and upsert conflicts.

## Retry with the driver helpers

Put the whole unit of work in a callback. The helper recognizes retryable
conflicts, rolls back, and runs the callback again in a fresh transaction. Each
helper defaults to five attempts in total: at most four retries, after 20, 40, 80,
and 160 ms, with 25% jitter.

| Driver | Helper | What it does |
| --- | --- | --- |
| .NET | `SerializableRetryHelper.ExecuteAutocommitAsync(async ct => { ... }, maxAttempts: 5)` | Repeats the callback. For an explicit transaction, begin and commit inside the callback. |
| TypeScript | `client.transaction(async (txn) => { ... }, { maxAttempts: 5 })` | Begins, commits, rolls back on a throw, and replays the callback. `withRetry(...)` wraps your own unit of work. |
| Python | `camusdb.run_transaction(conn, callback, max_attempts=5)` | Manages the transaction and replays the callback. `await camusdb.aio.run_transaction(...)` is the asyncio form. Start with no open transaction. |

Put every read and write of the operation inside the callback, so a replay reads
fresh data. Do not catch a statement error inside it. Keep external side effects
outside it, because it can run more than once.

## Retry contract

The helpers implement this contract. You normally do not dispatch on the codes:

| Code | Name | Recovery |
| --- | --- | --- |
| `CADB0502` | `TransactionConflict` | The helper replays the callback. |
| `CADB0504` | `TransactionMustRetry` | The helper replays the callback, with backoff. Also a schema change that met an unsettled earlier writer. |
| `CADB0505` | `TransactionLifetimeExceeded` | The helper replays the callback. Make the transaction shorter. |
| `CADB0509` | `TransactionFinalizeUnresolved` | The commit or rollback method resends the same finalize on the same transaction. It does not replay the callback. The work may have committed. For an autocommit write or schema change, check the outcome before you send it again. |
| `CADB0503` | `SchemaCatchingUp` | Not in the helpers' set. Retry after the node catches up, or on another node. |
| `CADB0506` | `TransactionMutationLimitExceeded` | Do not retry. Split the work into smaller transactions. |
| `CADB0555` | `LockNotAvailable` | Not retried: `FOR UPDATE NOWAIT` asked not to wait. The transaction ended. |
| `CADB0558` | `ConcurrencyLimitExceeded` | The node has too many open explicit transactions. Retry `BEGIN` after a back-off. |
| `CADB0562` | `StatementTimeout` | Not retried. The statement ran past `statement_timeout_ms`. Roll back. Make it cheaper, or batch it. |
| `CADB0565` | `TransactionKilled` | Not retried. `KILL TRANSACTION` rolled it back. Begin a new transaction if the work is still wanted. |
| `CADB0824` | `TransactionRollbackOnly` | Do not replay as is. An earlier error was swallowed. Fix that code. HTTP and gRPC show `CADB0400` "Unknown transaction" instead. |
| `CADB0847` | `SnapshotTooOld` | Do not retry the same snapshot. Retention removed the history it needs. Read at a newer timestamp, or begin a new transaction. |
| `CADB0849` | `ReadOnlyTransaction` | Do not retry. Run the write in a read-write transaction. |

Every other code needs a change to the request first. See
https://camusdb.github.io/docs/error-codes for the full list. The server retries
an autocommit statement with a bound, except a streaming HTTP query. It never
replays an explicit transaction.

Read [references/retry-patterns.md](references/retry-patterns.md) for the full
helper code in each language and for a hand-written loop for HTTP or gRPC.

## Limits

| Limit | Default | Setting | On breach |
| --- | --- | --- | --- |
| Serializable read-write lifetime | 1 hour | `max_serializable_transaction_lifetime_ms` | `CADB0505`, retryable |
| Mutations per transaction | 20,000 | `max_mutations_per_transaction` | `CADB0506`, not retryable |
| Idle time inside an explicit transaction | 5 minutes | `transaction_idle_timeout_ms` | CamusDB rolls it back. The next statement gets `CADB0400` "Unknown transaction". |
| Open explicit transactions per node | 10,000 | `max_open_explicit_transactions` | `CADB0558`, retry `BEGIN` after a back-off |
| Finalize retry budget on the server | 15 seconds | `transaction_finalize_retry_budget_ms` | `CADB0509` |
| Execution time of one statement | Off (`0`) | `statement_timeout_ms` | `CADB0562`. An explicit transaction becomes rollback-only. |

An idle transaction keeps its locks, and its DDL lock if it ran DDL.
`SHOW CLUSTER TRANSACTIONS` lists it. `KILL TRANSACTION '<id>'` rolls it back.

An insert or delete of one row costs `2 + K + L` mutations, with `K` secondary
indexes and `L` out-of-line values. An update changing `M` indexed columns costs
`1 + 2M`. A read-only transaction creates no mutation.

## Batching large writes

Split a large `UPDATE` or `DELETE` into bounded key ranges, such as
`id >= @start_id AND id < @end_id`, one transaction per range. Size each batch
well below 20,000 mutations, and make it idempotent. Use
`SET TRANSACTION PRIORITY BACKGROUND` for deferrable bulk work. To empty a
table, run `TRUNCATE` in autocommit (no mutations). For expiry, prefer
row-level TTL.

Read [references/limits-and-batching.md](references/limits-and-batching.md) for
worked examples, TTL, and hot-row patterns.

## Hot rows and priority

A row that every transaction updates makes all writers conflict, with
`CADB0502` storms. Shard it: spread the writes across N rows, pick a random shard
per write, and sum on read.

`SET TRANSACTION PRIORITY { BACKGROUND | LOW | NORMAL | HIGH | CRITICAL }` orders
admission only, when the gate is on (`kahuna.max_concurrent_sessions` above `0`).
The gate is off by default. Priority changes no isolation, lock, or commit order.

## Distributed transactions

A transaction across partitions commits through two-phase commit, on every
partition or on none. HLC timestamps give a logical order, with no real-time
guarantee. A commit reports its HLC commit timestamp. An explicit transaction
lives on the node that started it. The drivers keep its statements and its
`COMMIT` there. A custom protocol client must do it itself.

Read [references/distributed-and-historical.md](references/distributed-and-historical.md)
for 2PC, HLC, commit timestamps, and historical reads.

## Historical reads

```sql
SELECT player_id, score FROM leaderboard AS OF SYSTEM TIME '-10s' LIMIT 100;
```

- Use it for dashboards and reports that tolerate a few seconds of staleness.
  It blocks no writer.
- A historical `SELECT` works in autocommit only. Inside an explicit
  transaction it fails with `CADB0409`. Use a `SERIALIZABLE READ ONLY`
  transaction instead. A copy (`INSERT ... SELECT ... AS OF SYSTEM TIME`) works
  in an explicit transaction.
- Write the clause once, on the outer query. In a subquery, a CTE body, a
  set-operation operand, or a subquery of a write, it fails with `CADB0409`.
- A read of history that retention removed fails with `CADB0847 SnapshotTooOld`.
  A long snapshot transaction can get it too. Do not retry the same timestamp.
  Pick a newer one, or begin a new transaction.

## Common mistakes

- **Catching an error and continuing in the same transaction** (MySQL and Oracle
  habit). Any failed statement aborts the transaction. Roll back and start a new
  one. Use `ON CONFLICT` for an expected duplicate.
- **Retrying the failed statement** (PostgreSQL savepoint habit). CamusDB has no
  savepoints. Replay the whole callback through the driver's retry helper.
- **Reading, then inserting if absent.** Use `INSERT ... ON CONFLICT` or `UPSERT
  INTO`. `INSERT ... ON DUPLICATE KEY UPDATE` and `MERGE` are not supported.
- **`FOR SHARE`, or `SKIP LOCKED` at Serializable.** Both fail with `CADB0533`.
- **`FOR UPDATE` in autocommit to protect a later request.** The locks end with
  the statement. Use an explicit transaction.
- **`FOR UPDATE` in a read-only or optimistic transaction, or with `AS OF SYSTEM
  TIME`, a join, `GROUP BY`, or `DISTINCT`.** These fail with `CADB0400`.
- **`BEGIN ISOLATION LEVEL ...` or `START TRANSACTION READ ONLY`.** Write `BEGIN`,
  then `SET TRANSACTION ...` as the next statement. CamusDB accepts only
  `SERIALIZABLE` and `READ COMMITTED`, not `REPEATABLE READ` or `SNAPSHOT`.
- **Expecting DDL to commit on its own** (MySQL implicit-commit habit). With the
  default `transactional_ddl_enabled = true`, `ROLLBACK` also undoes the DDL.
- **Session settings** such as `SET SESSION CHARACTERISTICS`. CamusDB has no
  session state. Set the level per transaction, per request, or in driver options.
- **Replaying after an ambiguous commit** (CockroachDB `40003` habit). On
  `CADB0509`, resend the same `COMMIT`. Do not replay.
- **Retrying `CADB0506`** (Spanner "too many mutations" habit). The same batch
  fails again. CamusDB counts the row and every key and out-of-line value.
- **A transaction pooler** such as PgBouncer. CamusDB needs none, and a
  transaction must stay on its own node.

## References

Read these files when the task needs the detail:

- [references/retry-patterns.md](references/retry-patterns.md): full retry code
  for .NET, TypeScript, Python, and raw HTTP or gRPC; the backoff schedule.
- [references/isolation-and-locking.md](references/isolation-and-locking.md):
  isolation and locking combinations, read-only rules, wait-die, statement
  snapshots, joined writes, causal tokens, lock settings, schema pinning, and
  schema changes in a transaction.
- [references/locking-reads-and-upserts.md](references/locking-reads-and-upserts.md):
  `SELECT ... FOR UPDATE`, job queues, `INSERT ... ON CONFLICT`, `UPSERT INTO`.
- [references/limits-and-batching.md](references/limits-and-batching.md):
  mutation math, statement timeout, batching, TTL, hot rows, priority gate
  settings, idle transactions and `KILL TRANSACTION`.
- [references/distributed-and-historical.md](references/distributed-and-historical.md):
  2PC, HLC, commit timestamps, durability, `AS OF SYSTEM TIME` rules.

Public docs:

- https://camusdb.github.io/docs/sql-transactions#transactional-schema-changes
- https://camusdb.github.io/docs/sql-queries#for-update
- https://camusdb.github.io/docs/sql-writes#on-conflict
- https://camusdb.github.io/docs/sql-writes#joined-writes
- https://camusdb.github.io/docs/serializable-transactions#row-lock-waits
- https://camusdb.github.io/docs/transactions-locking-internals
- https://camusdb.github.io/docs/serializable-retries
- https://camusdb.github.io/docs/transaction-limits
- https://camusdb.github.io/docs/time-travel-reads
- https://camusdb.github.io/docs/distributed-schema#transactions-and-schema-changes
- https://camusdb.github.io/docs/query-activity#kill-a-transaction
- https://camusdb.github.io/docs/settings-reference#statement-timeout
- https://camusdb.github.io/docs/error-codes
- https://camusdb.github.io/docs/dotnet-driver,
  https://camusdb.github.io/docs/typescript-connector, and
  https://camusdb.github.io/docs/python-driver
