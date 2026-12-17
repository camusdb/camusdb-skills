# Distributed transactions and historical reads

Read this file when a transaction spans partitions or nodes, when you need to
reason about commit durability or commit order (the commit timestamp), or when
you write an `AS OF SYSTEM TIME` query.

## Contents

- Two-phase commit
- HLC timestamps
- Commit timestamp
- Durability and failure outcomes
- Node affinity of a transaction
- AS OF SYSTEM TIME syntax
- AS OF SYSTEM TIME rules
- Choosing between snapshot options

## Two-phase commit

A transaction that touches several partitions commits on all of them or on
none. The flow:

1. `BEGIN` asks Kahuna for an HLC transaction id and a coordinator handle.
2. Statements read, write, maintain indexes, and take locks. Each confirmed
   operation registers with the coordinator.
3. `COMMIT` validates the schema pins.
4. Kahuna validates read dependencies when needed.
5. Kahuna prepares the mutations on every participant, with a fresh commit
   timestamp.
6. If every participant prepares, Kahuna commits. If one fails, it rolls back.
7. The coordinator releases the locks and finalizes the session.

What you can rely on:

- A committed write never becomes partly visible across partitions.
- A conflicting write is reported as a failure or a retry. It is never merged.
- A serializable transaction keeps a stable snapshot (read-only) or lock
  semantics (read-write) across partitions.
- Internal retries are idempotent. Each operation carries an operation id.

What you still must do:

- Treat a failed explicit transaction as a failed unit. Any failed statement
  aborts it. Replay it from `BEGIN`. The replay may observe different data.
- On `CADB0509`, resend the same finalize. Do not replay.

Under hash routing (the default), all rows and indexes of one table live on one
partition. A transaction across tables can still span partitions. Key-range
sharding splits a table across partitions, so more writes become distributed.

The isolation choices apply on one node and across a cluster. Writes that span
several partitions commit atomically.

## HLC timestamps

- Kahuna assigns each read-write transaction a Hybrid Logical Clock timestamp.
  A client never assigns one.
- An HLC timestamp has a node id `N`, a physical time in milliseconds `L`, and a
  counter `C`. CamusDB prints it as `HLC(N:L:C)`, for example
  `HLC(1:1795038481949:17)`. Timestamps sort by `L`, then `C`, then `N`.
- The commit timestamp is newer than the start timestamp, and newer than every value
  the transaction modified or depended on.
- The order is logically consistent. It is not tied to real time. CamusDB has no
  externally consistent commit-wait guarantee.
- A read at a timestamp can miss a commit from a node with a later clock. The
  .NET and TypeScript gRPC clients carry the causal token for you. Python does
  not track causal tokens. A custom client passes the token at `BEGIN`. See
  `isolation-and-locking.md`.

## Commit timestamp

A successful commit of an explicit transaction reports its commit timestamp: the
HLC timestamp of all its writes.

| Client | Where |
| --- | --- |
| .NET | `tx.CommitTimestamp`. `null` before the commit, after a rollback or a failed commit, and when nothing was written. |
| HTTP | `commitTimestamp` in the `/commit-transaction` response. `null` when nothing was written or the transaction rolled back. |
| gRPC | `commit_timestamp_*` in `CommitReply`, and in a batched `COMMIT` or `COMMIT_IF_OK` reply. All zero when nothing was written. |

- Autocommit replies do not carry it.
- A commit retried after `CADB0509` returns the same value.
- Two transactions that write the same row are in commit-timestamp order.
- If a transaction reads a value that another wrote, the order is certain only
  with optimistic locking or read validation. With the default pessimistic
  locking, the later commit can have a lower timestamp.
- The causal token is a later reading of the server clock. It is above the
  commit timestamp, but it does not give the position of the commit. Use the
  token for read-your-writes, and the commit timestamp for ordering.

## Durability and failure outcomes

| Event | Outcome |
| --- | --- |
| Failure before the durable commit decision | Not reported as committed. Replay from `BEGIN` if you still want the change. |
| Node restart after an acknowledged commit | CamusDB restores committed log entries and applies them to the KV store. |
| Partition leader change | The new leader continues from a Raft-safe log. |
| A partition cannot reach a majority | It stops all commits rather than accept a change that could conflict with another copy. |
| Coordinator lost before a decision | Recovery resolves the transaction by presumed abort. |
| Coordinator lost after the commit decision | The decision-anchor partition drives the remaining participants to commit. |
| Finalize outcome not known within the budget | `CADB0509`. Resend the same finalize. The node also keeps resolving it in the background. |

CamusDB never exposes a half-committed SQL transaction.

## Node affinity of a transaction

- An explicit transaction lives in memory on the node that started it.
- Every statement and the `COMMIT` or `ROLLBACK` must go to that node. Other
  nodes do not know the handle and reject it. Let the driver keep this
  affinity. A custom protocol client must keep it itself.
- An autocommit statement can go to any node.
- A transaction is not tied to a socket. A client can reconnect and continue
  with the same handle, on the same node.
- A transaction opened inside a gRPC `BatchExecute` stream belongs to that
  stream. It rolls back if the stream ends without a finalize.
- The .NET driver and TypeScript connector pin transaction commands to the
  transaction endpoint for you.

## AS OF SYSTEM TIME syntax

Write the clause after the `FROM` source, before `WHERE`, `GROUP BY`,
`ORDER BY`, `LIMIT`, and `OFFSET`:

```sql
SELECT *
FROM accounts AS OF SYSTEM TIME '-10s'
WHERE id = 9910;

SELECT c.name, o.total
FROM customers c
JOIN orders o ON o.customer_id = c.id
AS OF SYSTEM TIME '-5m'
WHERE o.total > 100;
```

Accepted values:

| Form | Example |
| --- | --- |
| Relative offset (must be negative) | `'-500ms'`, `'-10s'`, `'-2m'`, `'-1h'`, `'-1d'` |
| Absolute timestamp, UTC when no zone is given | `'2026-07-19T20:00:00Z'`, `'2026-07-19 20:00:00+00:00'` |
| Epoch milliseconds | `1721420000000` |
| Bound parameter | `@ts` (string, epoch milliseconds, or datetime) |

Every table, join, subquery, and CTE of the statement reads the same snapshot.
Write the clause once, on the outer query. To read a set operation at a past
time, put it in a derived table:

```sql
SELECT *
FROM (
  SELECT id FROM orders
  UNION
  SELECT order_id FROM refunds
) AS ids AS OF SYSTEM TIME '-10m';
```

Copy historical rows into current tables:

```sql
CREATE TABLE orders_before_incident AS
SELECT customer, total
FROM orders AS OF SYSTEM TIME '-2h';

INSERT INTO orders (id, customer, total)
SELECT gen_id(), customer, total
FROM orders AS OF SYSTEM TIME '-2h'
WHERE customer = 'acme';
```

## AS OF SYSTEM TIME rules

- A historical `SELECT` runs in autocommit only. In an explicit transaction it
  fails with `CADB0409`, and the transaction rolls back.
- Allowed on the outer source query of `INSERT INTO ... SELECT` and
  `CREATE TABLE ... AS SELECT`. The writes target the current state. Such a copy
  also works inside an explicit transaction: the source reads the snapshot, and
  the writes are part of the transaction.
- Fails with `CADB0409` in a subquery or a CTE body, on one operand of a set
  operation such as `UNION`, and in any subquery of `INSERT`, `UPDATE`,
  `DELETE`, or `CREATE TABLE ... AS SELECT` below its outer source query.
- Not allowed directly on `UPDATE`, `DELETE`, or `INSERT ... VALUES`. `SELECT ...
  FOR UPDATE` with this clause fails with `CADB0400`.
- Past instants only. A future time, or a time at or before the Unix epoch, is
  rejected.
- A read can go back only as far as the retained history. When retention removed
  history that the read needs, it fails with `CADB0847 SnapshotTooOld`. It never
  returns a partial result. A read older than the retention age can still
  succeed while the old revisions are not removed yet. A retry at the same
  timestamp fails again. Pick a newer timestamp. For a long snapshot
  transaction, roll back and begin a new one.
- Two settings, under `kahuna:`, control the retained history.
  `persistent_revision_retention_age_seconds` keeps old revisions for that age.
  With neither key set, it follows `pitr_window_seconds` (3,600 by default). A
  value below `pitr_window_seconds` stops the startup. `0` turns age pruning
  off. `persistent_revision_retention_count` caps revisions per key. Its
  default, `0`, turns count pruning off. Raise retention before a workload that
  needs older history.
- A row that has not changed for longer than the retention age stays readable
  anywhere in the window. The latest revision before the window is kept.
- A read before the latest `TRUNCATE` cut fails with `CADB0537`. Recover old
  rows with `CREATE TABLE ... RELINK TO`.
- In a branch database, a snapshot before the branch's fork fails with
  `CADB0850 SnapshotPrecedesBranchFork`, also as the source of a copy. Query the
  source database that `SHOW ANCESTORS FROM <branch>` lists.

Errors:

| Code | Cause |
| --- | --- |
| `CADB0409` `InvalidAsOfSystemTime` | Malformed duration such as `'-10x'`, a positive offset such as `'+10s'`, a future timestamp, epoch milliseconds `<= 0`, a missing or incompatible parameter, a clause in a nested query or a set-operation operand, or a historical `SELECT` inside an explicit transaction |
| `CADB0537` `SnapshotPrecedesContentsGeneration` | The snapshot precedes the current contents of a truncated table |
| `CADB0847` `SnapshotTooOld` | Retention removed history that the snapshot needs. HTTP 409. Do not retry the same snapshot. |
| `CADB0850` `SnapshotPrecedesBranchFork` | The snapshot predates the fork of a branch database. HTTP 400. Query the source database. |

## Choosing between snapshot options

| Need | Use |
| --- | --- |
| One query over a past state | `AS OF SYSTEM TIME` in autocommit |
| Several queries over one consistent current snapshot | `BEGIN; SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ ONLY; ... COMMIT;` |
| A dashboard that tolerates seconds of staleness and must not block writers | `AS OF SYSTEM TIME '-10s'` |
| Read, decide, then write | Serializable read-write (default), or `SELECT ... FOR UPDATE` in an explicit transaction |

Docs:

- https://camusdb.github.io/docs/distributed-transactions
- https://camusdb.github.io/docs/transactions-locking-internals
- https://camusdb.github.io/docs/time-travel-reads
- https://camusdb.github.io/docs/insert-select-and-ctas#time-travel-recover-historical-data
- https://camusdb.github.io/docs/grpc-api#commit-timestamp
- https://camusdb.github.io/docs/cluster
- https://camusdb.github.io/docs/connection-model
