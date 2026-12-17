# Isolation and locking

Read this file when you choose an isolation level or a locking strategy, or when
you explain why a transaction conflicted.

## Contents

- Guarantees
- Isolation levels
- Read-only and read-write modes
- Reads at a statement snapshot
- Correlated subqueries in writes
- Joined writes
- Locking strategy combinations
- Lock types
- Conflict resolution
- Schema pinning
- Schema changes in a transaction
- Where to set each option
- Server settings

## Guarantees

CamusDB gives these guarantees at all times:

- Writes are atomic. Commits are durable.
- There are no dirty reads.
- CamusDB detects write-write conflicts. It never merges two writes in silence.
- Execution is serializable by default.
- A write across partitions is atomic, through two-phase commit.
- A failed statement aborts its explicit transaction. See `retry-patterns.md`.

## Isolation levels

| Level | Reads | Protects against |
| --- | --- | --- |
| `SERIALIZABLE` | Snapshot, or locking scans in read-write mode | Read skew, phantoms, write skew, lost updates |
| `READ COMMITTED` | Pessimistic: one statement snapshot per `SELECT`, plus the transaction's own writes. Optimistic or read validation: the latest committed version of each key. | Dirty reads and write-write conflicts only |

Read Committed keeps these properties:

- A read returns committed versions and the transaction's own writes only.
- A write still uses locks, write intents, and atomic commit.
- A read takes no lock, so it blocks no writer. A scan takes no range lock in any
  routing mode.
- In a pessimistic transaction, one `SELECT` never sees half of another commit.
  The locate scan of an `UPDATE` or `DELETE`, and the source of an `INSERT ...
  SELECT`, also read one statement snapshot.
- The write phase reads the latest value. It locks each located row, reads it
  again, and checks `WHERE` again. Uniqueness and foreign-key checks also read
  the latest value.

Read Committed gives up these properties:

- One snapshot across statements. The next statement gets a new snapshot.
- Repeatable reads across statements.
- Phantom protection on a range scan.
- Write-skew protection.

A `SELECT` does not pin what it read. A later statement is never refused because
a key it read earlier changed. Nothing guards a value that you read in one
statement and write in a later one. That pattern needs Serializable, `SELECT ...
FOR UPDATE`, or a single `UPDATE ... SET v = f(v)`.

## Read-only and read-write modes

| Mode | How it works | Use for |
| --- | --- | --- |
| Serializable read-only | One HLC snapshot, fixed when `SET TRANSACTION ... READ ONLY` runs, or at the start when the client starts it read-only. No locks. A client can resume it across requests with the transaction id. | Reports, multi-step reads, snapshots across partitions |
| Serializable read-write | MVCC plus shared point locks, shared range locks, and exclusive key protection on writes. Optimistic mode validates single-key reads at commit instead of locking them. | Read-then-write invariants |

A read-only transaction creates no mutation and does not take the conflict
path. Choose it whenever the work does not write.

```sql
BEGIN;
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ ONLY;
SELECT COUNT(*) FROM orders WHERE status = 'open';
SELECT SUM(total) FROM orders WHERE status = 'open';
COMMIT;
```

To start it read-only from the client, send `"transactionMode": "ReadOnly"` over
HTTP, or `TRANSACTION_MODE_READ_ONLY` over gRPC.

A read-only transaction refuses these statements with `CADB0849
ReadOnlyTransaction` before they change anything. The refusal aborts the
transaction.

- `INSERT` (with `ON CONFLICT` or `SELECT`), `UPSERT`, `UPDATE`, `DELETE`, and
  the joined forms `UPDATE ... FROM` and `DELETE ... USING`.
- `CREATE TABLE ... AS` and other schema statements, such as `CREATE TABLE` or
  `TRUNCATE`.
- `COMMENT ON` and `REFRESH MATERIALIZED VIEW`.
- `nextval()` and `setval()`.

`SELECT ... FOR UPDATE` gives `CADB0400` instead. The same rules apply to an
autocommit statement that asks for a read-only transaction, and to the SQL of
triggers and procedures. An autocommit `SELECT` that asks for no mode can still
call `nextval()`.

Mode rules:

- A `SET TRANSACTION ISOLATION LEVEL` that names neither `READ ONLY` nor
  `READ WRITE` keeps the current mode.
- After the snapshot is fixed, `SET TRANSACTION ... READ WRITE` gives
  `CADB0400`. Start a read-write transaction for the writes.
- In `SET TRANSACTION`, `READ ONLY` and `READ WRITE` can follow `SERIALIZABLE` only.
- A Read Committed read-only transaction started from the client is different.
  `SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ WRITE` as its first
  statement makes it Serializable and writable.
- Server-level statements, such as `CREATE DATABASE` or `GRANT`, run outside any
  transaction. The mode does not apply to them.

## Reads at a statement snapshot

These reads use a timestamp from the node's clock, taken when the statement
starts: a pessimistic Read Committed statement, and an autocommit `SELECT` under
either default level. An autocommit `SELECT` takes no lock and makes no Kahuna
round trip, in every routing mode. Such a read has two costs:

- **It can wait for a commit in progress.** It does not wait for a transaction that
  is still open. It waits only for one that started its commit. The limit is about
  5 s for a scan page and about 16 s for a point read. The statement then fails
  with a retryable error. CamusDB does not resend a read after 15 s of attempts.
- **It can miss a commit from another node.** A commit made at a later clock time
  stays invisible, even when it finished first. For read-your-writes across
  nodes, use the session behavior of your driver. The .NET and TypeScript gRPC
  clients propagate causal tokens for you, so application queries do not copy
  token fields. Python does not track causal tokens yet.

A custom protocol client forwards the complete causal token of the last commit
to the next autocommit query or `BEGIN`. It sets a minimum snapshot timestamp:

| Transport | Commit returns | Pass it to |
| --- | --- | --- |
| HTTP | `causalToken` in `/commit-transaction` and in autocommit responses | `causalToken` on `/start-transaction` or `/execute-sql-query` |
| gRPC | `causal_token_*` in `CommitReply` | `causal_token_*` on `StartTxnRequest`, a batch `START`, or an autocommit `SqlRequest` |

The server does not read the token on `TxnHandle`, or on a statement inside an
explicit transaction. A change to it after the start does not advance the
snapshot floor. Give the transaction its floor at the start.

## Correlated subqueries in writes

A correlated subquery in `UPDATE ... SET`, `UPDATE ... WHERE`, or `DELETE ...
WHERE` uses the target row as its outer scope. It reads the target table and
the other tables at the statement timestamp. So it does not see changes that
the same statement made earlier:

```sql
UPDATE app_users
SET post_count = (SELECT COUNT(*) FROM posts p WHERE p.user_id = app_users.id)
WHERE active = true;
```

## Joined writes

`UPDATE ... FROM` and `DELETE ... USING` change rows of the target table only.
They run in two phases:

1. Matching collects the target keys and the source values before any write. A
   subquery in an assignment is computed here.
2. The write phase locks each target row and reads it again. Assignments read
   the target's current values and the collected source values. CamusDB checks
   again each `AND` term of `WHERE` that names a target column and holds no
   subquery. A row that no longer matches is skipped and not counted.

```sql
UPDATE accounts AS a
SET balance = a.balance + d.amount
FROM deltas AS d
WHERE d.account_id = a.id;
```

So `a.balance + d.amount` adds the collected delta to the balance read under the
lock. A concurrent change of `balance` is not lost.

- Under Serializable, matching takes exclusive range locks on the target and the
  source relations. The write phase also takes exclusive row locks on the target.
- An `UPDATE` whose target row matches several source rows fails with `CADB0400`
  before it writes anything. Aggregate the source first, for example
  `FROM (SELECT account_id, SUM(amount) AS amount FROM deltas GROUP BY account_id) AS d`.
  A `DELETE` removes such a row once.
- `WHERE` is mandatory. Write `WHERE TRUE` to change every matching row. `LIMIT`
  is not supported in these forms.
- Triggers, constraints, index maintenance, and the transaction limits apply as
  for a plain write.

## Locking strategy combinations

| Combination | Behavior |
| --- | --- |
| `SERIALIZABLE` + pessimistic | Default. CamusDB takes the locks first. |
| `SERIALIZABLE` + optimistic | Hybrid. Writes validate at commit. Single-key reads validate at commit, with no shared point lock by default. Scans keep shared range locks, so phantoms stay excluded. |
| `READ COMMITTED` + pessimistic | Writes lock. Each `SELECT` reads one statement snapshot. |
| `READ COMMITTED` + optimistic | No locks at all. Reads see the latest committed value. CamusDB validates observed rows only. No phantom protection. |

An optimistic transaction aborts at commit in two cases. Another transaction
wrote a key that this transaction wrote. Or a row that this transaction read
changed. The application then replays from `BEGIN`.

An optimistic transaction records a dependency on every key that a read touched.
This includes rows that a scan visited and `WHERE` then rejected. A committed write
to any column of such a row invalidates it. So an optimistic bulk scan of a busy
table does not commit while the writers run, at either isolation level. For that
read, use `AS OF SYSTEM TIME` or pessimistic locking.

Choose optimistic when conflicts are rare and you want fewer lock waits. Keep
pessimistic when the same keys are contended. Under contention, an optimistic
transaction does all its work and then aborts at commit.

Two cluster settings tune optimistic reads:

- `serializable_optimistic_point_locks` (default `false`). At `false`, a
  Serializable optimistic read-write transaction takes no shared point lock for a
  single-key read. CamusDB checks that the observed rows can belong to one
  consistent point in time, and validates the reads at commit. An incompatible
  read can abort before the commit. A younger write or delete can give way to an
  older active reader on the coordinating node. This reduces wasted work, but
  conflicts across nodes still happen. Set it to `true` to restore shared point
  locks. Scans keep range locks either way.
- `optimistic_intent_wait_ms` (default `100`). An optimistic row read waits this
  long for another transaction's staged write, so a read-modify-write can use the
  newly committed value. At the deadline, the read uses the committed value below
  that write, and it can still conflict later. `0` turns the wait off. The
  effective maximum is `1000` ms.

## Lock types

| Lock | Taken by | Effect |
| --- | --- | --- |
| Exclusive key lock plus write intent | Every write, for each modified row and index key | Detects write-write and unique-index conflicts |
| Exclusive row lock | `SELECT ... FOR UPDATE`, at every isolation level, on each returned row | Another transaction cannot update, delete, or lock the row. A plain `SELECT` is not blocked. |
| Shared point lock | A serializable read-write read of a row or index entry by key: a primary-key read, a row fetched through a secondary index, a unique join probe, and the index probes of a semi-join or `EXISTS`. An optimistic transaction takes it only with `serializable_optimistic_point_locks = true`. | A writer to that key waits, retries, or aborts. A key read as absent is locked too. Promoted to write protection if the same transaction writes the key. |
| Shared range lock | A serializable read-write scan, including join leaves, the inner scan of `IN (SELECT ...)` and `EXISTS`, and a non-unique index probe in a join | Overlapping scans still run together. A write into the range waits or retries. A join leaf filter that no index serves locks the whole table. |
| Bucket lock (escalated) | Point read locks in one table or index bucket that pass `lock_escalation_threshold` (default `1000`) | Bounded bookkeeping. Protects more rows than were read. |
| Foreign-key parent lock | A child write | A shared lock on each distinct parent key until the transaction ends |

A scan page takes its row locks as one batch, with one escalation decision for
the page. A bounded read below the threshold keeps precise point locks, even when
a page holds many rows.

The coordinator renews a live range lock while the transaction is alive. The
initial TTL (`range_lock_expires_ms`, default `150000`) is not a limit on run
time. The lifetime cap is.

## Conflict resolution

CamusDB orders lock waits by age, a rule called wait-die. It applies at both
isolation levels to a pessimistic write and to a plain `FOR UPDATE` that meet a
held row lock:

- A transaction waits if it is older than the holder, or if it holds no lock and
  staged no write yet.
- A younger transaction that already holds a lock or a staged write fails at
  once with `CADB0502`. A lock from an earlier `FOR UPDATE` counts, even if the
  row did not change.
- A transaction's age starts at its first read or write, not at `BEGIN`. The
  transaction that ran `BEGIN` first can be the younger one.
- At Serializable, an `UPDATE` locks the row for its read before it locks it for
  the write. So an `UPDATE` can fail at once with `CADB0502` when an older
  transaction read the row, even as the first statement of its transaction.
- If the holder commits or rolls back in time, the waiter takes the lock and
  continues. A row-lock wait that reaches `lock_wait_deadline_ms` (default
  `500`) gives `CADB0502`.
- A batched write into a range that another Serializable transaction locked
  follows the same age rule. A younger writer that holds a lock or a staged
  write fails at once with `CADB0502`. A writer that waits for the range lock
  gives `CADB0504` at `lock_wait_deadline_ms`.
- The server retries an autocommit write up to five attempts in total. Each
  attempt has its own lock-wait budget.
- `NOWAIT` and `SKIP LOCKED` never wait for a held row lock.
- A key that is still replicating or settling is not a lock conflict. It waits up
  to `replication_wait_deadline_ms` (default `5000`), then fails with `CADB0504`.
  The message names the budget that ran out.
- A commit that the coordinator refuses (`CADB0502`) names the refusal class, the
  reason, the staged mutation count, and the finalize time.
- A `CADB0502` message includes bounded context: the table or database, a small
  sample of contended keys, and the waiting transaction mode when available.
  It can also name the index and the bounds of a locked range. Use it to find the hot
  key.

Ways to reduce conflicts:

- Keep transactions short. Touch the keys of one entity.
- Read with a point lookup instead of a wide scan when you then write.
- Use a read-only snapshot transaction for reads that do not lead to a write.
- Shard hot rows. See `limits-and-batching.md`.
- Express read-modify-write as one `UPDATE` statement.

## Schema pinning

A transaction pins the schema versions of the tables and views it uses. If a
DDL statement changes such a table before the transaction ends, the next
statement or the commit gives `CADB0502`, and the transaction does not commit.
A write transaction can also get `CADB0502` at commit when another transaction
changed a view that it read. CamusDB never commits a write that mixes two
layouts. Replay from `BEGIN`.

In a cluster, a node needs a valid schema lease to serve a database:

- A node that cannot renew its lease, or that is more than one schema version
  behind, can give `CADB0503 SchemaCatchingUp` for reads and writes. Retry
  after it catches up, or use another node.
- A write transaction gives `CADB0502` when the lease is not valid at commit, or ran
  out after its first write. Replay it from `BEGIN`.

A transaction also keeps one schema edition. Its first statement selects it, from the
database name of the connection (`shop@v2`). A later statement that asks for another
edition gives `CADB0400`. See the `camusdb-migrations-and-recovery` skill.

## Schema changes in a transaction

Transactional DDL is on by default (`transactional_ddl_enabled`, a runtime
cluster setting). A supported schema statement in an explicit transaction
commits and rolls back with the transaction. Later statements see the new
schema at once.

```sql
BEGIN;
CREATE TABLE order_statuses (code STRING PRIMARY KEY, label STRING);
INSERT INTO order_statuses (code, label) VALUES ('pending', 'Pending');
COMMIT;
```

- Supported: create, drop, and rename tables; `CREATE TABLE ... AS SELECT`
  (its rows count toward the transaction limits); add or drop columns, indexes,
  and constraints; rename columns and indexes; set or drop `NOT NULL`; storage
  settings; regular views; drop or rename a materialized view; sequences;
  functions, procedures, triggers, and extensions; `EXECUTE` grants for `PUBLIC`;
  object comments.
- Refused inside a transaction with `CADB0538`: `TRUNCATE`,
  `ALTER TABLE ... REWRITE STORAGE`, `ALTER SEQUENCE ... RESTART`,
  `CREATE MATERIALIZED VIEW`, `REFRESH MATERIALIZED VIEW`, and
  `CREATE TABLE ... RELINK`. So is a drop of a materialized view that an
  interrupted refresh left to clean up. Run these in autocommit.
- `CREATE DATABASE`, other `GRANT` statements, and `COMMENT ON DATABASE` commit
  separately.
- One transaction can change the schema of one database only. A schema change
  in a second database gives `CADB0538`.
- On a table that existed before the transaction, run a change that scans its
  rows, such as an index build or a column fill, first: before other schema
  changes or writes on that table, and before locking reads of it, such as
  `FOR UPDATE` or Serializable reads. Otherwise the statement gives
  `CADB0538`. A nullable column with no default needs no fill. A table created
  in the same transaction has no such order.
- Add a foreign key to an existing table before you change the referenced
  table's schema or rows. The referenced table must already exist.
- New `CHECK`, `NOT NULL`, and foreign-key constraints apply to concurrent
  writes as soon as enforcement begins, before the commit.
- `nextval` and `setval` change a counter at once. A rollback keeps the change.

Locks and commit:

- The first schema change of a transaction takes the DDL lock of the database
  until the transaction ends. Other schema changes in that database wait, also
  in autocommit. Waiters get the lock in arrival order across the cluster.
  After 30 seconds a waiter gives `CADB0504`. Writes do not wait for this lock.
- With the setting on, autocommit schema statements that run at the same time on a node
  hold the DDL lock together. The first schema change of an explicit transaction waits
  until they finish, and can give `CADB0504` after 30 seconds.
- A backfill or a validation gives `CADB0504` when an earlier writer did not settle its
  commit. The message names the nodes. Retry from `BEGIN` after it settles.
- After the commit, a concurrent write planned against the old schema can give
  `CADB0502`. If another schema change commits while the transaction is open,
  its `COMMIT` gives `CADB0502`.
- On `CADB0509` at `COMMIT`, send `COMMIT` again on the same transaction. The
  rows can be committed while the schema change waits for confirmation. Do not
  run the work again.
- An idle transaction that holds the DDL lock blocks every schema change of the
  database. `SHOW TRANSACTIONS` shows it with `holds_ddl_lock = true`. See
  `limits-and-batching.md`.

Set `transactional_ddl_enabled` to `false` only if the application expects each
schema statement in a transaction to commit on its own. Its changes then
survive a later `ROLLBACK`.

## Where to set each option

| Option | SQL | HTTP field | gRPC field | .NET | TypeScript |
| --- | --- | --- | --- | --- | --- |
| Isolation | `SET TRANSACTION ISOLATION LEVEL ...` | `isolationLevel`: `Serializable`, `ReadCommitted` | `isolation_level`: `SERIALIZABLE`, `READ_COMMITTED` | `IsolationLevel` | `isolationLevel` |
| Mode | `... SERIALIZABLE READ ONLY` | `transactionMode`: `ReadWrite`, `ReadOnly` | `transaction_mode`: `READ_WRITE`, `READ_ONLY` | `Mode` / `TransactionMode` | `mode` |
| Locking | `SET TRANSACTION LOCKING ...` | `locking`: `Pessimistic`, `Optimistic` | `locking`: `PESSIMISTIC`, `OPTIMISTIC` | `Locking` | `locking` |
| Priority | `SET TRANSACTION PRIORITY ...` | `priority` | `priority`; unspecified means the server default | not documented | not documented |

Precedence for priority: `SET TRANSACTION PRIORITY`, then the request field, then
`default_transaction_priority`, then `Normal`.

HTTP ignores these fields when a request resumes an existing transaction with
`txnIdPT` and `txnIdCounter`. A read-only `/execute-sql-query` ignores
`locking`.

## Server settings

```yaml
default_isolation_level: serializable        # or read_committed
default_transaction_locking: pessimistic     # or optimistic
default_transaction_priority: normal         # background | low | normal | high | critical
range_lock_expires_ms: 150000
max_serializable_transaction_lifetime_ms: 3600000
lock_escalation_threshold: 1000
lock_wait_deadline_ms: 500
serializable_optimistic_point_locks: false
optimistic_intent_wait_ms: 100
replication_wait_deadline_ms: 5000
max_open_explicit_transactions: 10000
transactional_ddl_enabled: true
statement_timeout_ms: 0                      # 0 = no statement timeout
transaction_read_reuse_enabled: true
key_range_sharding: false                    # fixed when the cluster is created
```

- `max_serializable_transaction_lifetime_ms` at `0` or below disables the
  lifetime cap.
- `range_lock_expires_ms` at `0` or below disables expiry. A positive value must
  be at least twice the Kahuna collection interval.
- `lock_escalation_threshold`, `lock_wait_deadline_ms`,
  `serializable_optimistic_point_locks`, `optimistic_intent_wait_ms`,
  `transactional_ddl_enabled`, and `statement_timeout_ms` are runtime cluster
  settings. Change them with `SET CLUSTER SETTING`, with no restart.
- `transaction_read_reuse_enabled` lets an optimistic Serializable `UPDATE` or
  `DELETE` reuse an earlier read by key, when the transaction validates point
  reads at commit. `false` makes the write read the row again.
- `statement_timeout_ms` bounds one statement. See `limits-and-batching.md`.

Docs:

- https://camusdb.github.io/docs/serializable-transactions#read-committed-snapshots-and-limits
- https://camusdb.github.io/docs/serializable-transactions#row-lock-waits
- https://camusdb.github.io/docs/sql-transactions#read-only-transactions
- https://camusdb.github.io/docs/sql-transactions#transactional-schema-changes
- https://camusdb.github.io/docs/distributed-schema#transactions-and-schema-changes
- https://camusdb.github.io/docs/schema-editions
- https://camusdb.github.io/docs/transactions-locking-internals
- https://camusdb.github.io/docs/sql-writes#joined-writes
- https://camusdb.github.io/docs/settings-reference
- https://camusdb.github.io/docs/http-api
