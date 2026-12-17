# Retry patterns

Read this file when you write or review the retry code for a CamusDB
transaction. It gives the full contract, then one version per client.

Use the driver helpers in application code. The .NET, TypeScript, and Python
helpers recognize retryable conflicts and replay your callback, so you do not
write a loop or a backoff. A hand-written loop is for a client that manages the
transaction lifecycle itself, or that speaks HTTP or gRPC without a helper.

## Contents

- The contract
- A failed statement aborts the transaction
- Backoff
- .NET driver
- TypeScript connector
- Python driver
- Raw HTTP
- gRPC
- Review checklist

## The contract

| Code | Meaning | What the transaction is | Client action |
| --- | --- | --- | --- |
| `CADB0502` `TransactionConflict` | A lock conflict (wait-die or a lock-wait deadline), a conflicting concurrent write, a commit that returned `Aborted`, a schema change to a table or view that the transaction used, or a schema lease that expired before the commit. | Dead. Nothing committed. | Roll back. Replay from `BEGIN`. |
| `CADB0504` `TransactionMustRetry` | A transient condition exhausted internal retries: start, admission, routing, leader transition, transport, lock-wait or replication-wait deadline, storage write conflict before the write, a read that waited too long for a commit, an unservable read range, or a schema leader change during DDL. | Dead. Nothing written. | Roll back. Replay from `BEGIN` with backoff. |
| `CADB0505` `TransactionLifetimeExceeded` | A serializable read-write transaction passed its lifetime cap (1 hour by default). | Dead. | Roll back. Replay from `BEGIN`. Shorten it. |
| `CADB0509` `TransactionFinalizeUnresolved` | A `COMMIT` or `ROLLBACK` has no final answer after the server's own retries. | Unknown. It may have committed. | The driver's commit or rollback method resends the same finalize, with bounded retries. If the error still reaches you, send the same finalize again, on the same transaction id. Never replay the callback. |
| `CADB0506` `TransactionMutationLimitExceeded` | The transaction would pass the mutation cap. | Rejected before storage. | Do not retry. Split the work. |
| `CADB0503` `SchemaCatchingUp` | The node is more than one schema version behind, or cannot renew its schema lease. | Rejected. | Not in the helpers' automatic set. Retry after the node catches up, or on another node. |
| `CADB0555` `LockNotAvailable` | `SELECT ... FOR UPDATE NOWAIT` met a held row. | Dead. | Roll back. Do not replay automatically: `NOWAIT` asked not to wait. Let the application decide. |
| `CADB0558` `ConcurrencyLimitExceeded` | `BEGIN` passed `max_open_explicit_transactions` on the node. HTTP 503. | Not started. | Retry after a back-off. |
| `CADB0562` `StatementTimeout` | A statement ran longer than `statement_timeout_ms`. | Autocommit: rolled back. Explicit: rollback-only. | Not in the helpers' set. Roll back. Make the statement cheaper, or ask an operator about the timeout. |
| `CADB0565` `TransactionKilled` | `KILL TRANSACTION` ended the transaction. HTTP 409. | Rolled back. Its next statement and its `COMMIT` fail. `ROLLBACK` succeeds. | Not retried automatically. Begin a new transaction if the work is still wanted. |
| `CADB0824` `TransactionRollbackOnly` | A statement, or the commit, ran after an earlier statement failed. | Dead. A commit rolled it back. | Roll back. Fix the code that swallowed the error. Handle the error that the message names. |
| `CADB0847` `SnapshotTooOld` | Retention removed history that a snapshot read needs: an `AS OF SYSTEM TIME` read, or a long snapshot transaction. HTTP 409. | The read failed. In an explicit transaction, the failure aborts it. | Do not retry the same snapshot. Read at a newer timestamp, or begin a new transaction. Raise retention if you need older history. |
| `CADB0849` `ReadOnlyTransaction` | A write, a schema statement, `nextval()`, or `setval()` in a read-only transaction. HTTP 400. | Dead. Nothing changed. | Do not retry. Run the write in a read-write transaction. |
| `CADB0400` "Unknown transaction" | HTTP or gRPC: a handle used after a failed statement, after the idle timeout, or on another node. | Gone. | Start a new transaction. Fix the code if it swallowed an error. |

The server raises `CADB0509` after `transaction_finalize_retry_budget_ms`
(15 seconds by default) of same-handle retries. Four conditions cause it: a
leadership change during the finalize, a drain, a participant that shed a write
under load, or a transport fault after the commit request left the node.

After a finalize starts, CamusDB accepts no further data statement on that
transaction.

If the client leaves the outcome unresolved, the node that ran the transaction
keeps trying to resolve it in the background. This also covers autocommit,
where the client has no handle. A repeated `COMMIT` on the same handle can
return the recorded outcome. If an autocommit write returns `CADB0509`, check
whether it took effect before you send the write again.

The schema can change during a transaction. If DDL changes a table that the
transaction used, the next statement or the commit gives `CADB0502`. A write
transaction also gets `CADB0502` at commit when another transaction changed a
view that it read. Replay it.

## A failed statement aborts the transaction

Any failed statement in an explicit transaction aborts it, whether or not it wrote
anything. So do a cancelled statement (`CADB0554`), a statement refused inside
a transaction block (`CADB0538`), a write in a read-only transaction
(`CADB0849`), and a statement over the statement timeout (`CADB0562`). There are
no savepoints. A client cannot tell from the error whether the statement staged
a write, so one rule covers all cases.

The docs note one exception in the current release: a statement that fails to
parse (`CADB0406`) does not abort the transaction, and the earlier and later
writes can commit. Do not rely on it. Roll back after any error.

- The engine refuses each later statement, reads included, with `CADB0824`. The
  SQL of a trigger or procedure sees this code.
- `COMMIT` rolls back and reports `CADB0824`. Nothing is stored.
- `ROLLBACK` ends the transaction.
- The HTTP and gRPC transports roll back as soon as the statement fails. The client
  sees the failure once. A later statement or `COMMIT` gets `CADB0400` "Unknown
  transaction". A `ROLLBACK` still succeeds.
- The gRPC `COMMIT_IF_OK` answers with the first failure's code instead.

Never catch a statement error in the body and go on. This code worked in other
databases, and it never commits here:

```text
BEGIN
try:   INSERT INTO users (id, email) VALUES (...)
catch duplicate key: pass          # the transaction is already dead
UPDATE users SET last_seen = ...   # refused
COMMIT                             # refused, nothing is stored
```

Choose one of these instead:

- Prevent the expected error in SQL, with `INSERT ... ON CONFLICT` or `UPSERT INTO`.
- Let the error reach the retry helper or loop. It rolls back, then replays or raises.
- To run a fallback, roll back first. Then do the fallback in a new transaction.

## Backoff

The .NET, TypeScript, and Python helpers use one schedule:

```text
delay before retry n = min(20 ms * 2^(n - 1), 400 ms), with 25 percent random jitter
                       (20, 40, 80, 160 ms with the default of five attempts)
default maximum attempts = 5 (the first attempt included)
```

Before `CamusDB.Client` 0.19.10 and `camusdb-py` 0.2.6, the .NET and Python
helpers wait 40 ms before the first retry.

Jitter stops conflicting clients from retrying in step. Always back off on
`CADB0504`: it can mean that the node is shedding load at admission.

## .NET driver

Package namespace: `CamusDB.Client`. The exception type is `CamusException`,
with a `Code` property.

The recommended form: keep the transaction inside the callback, so each attempt
starts fresh. Disposal rolls back unfinished work.

```csharp
using CamusDB.Client;

await SerializableRetryHelper.ExecuteAutocommitAsync(async ct =>
{
    await using var tx = await connection.BeginTransactionAsync(ct);
    await using var command = connection.CreateCamusCommand("""
        UPDATE products SET stock = stock - 1 WHERE name = @name AND stock > 0
        """);
    command.Transaction = tx;
    command.Parameters.Add("@name", ColumnType.String, "kettle");
    await command.ExecuteNonQueryAsync(ct);
    await tx.CommitAsync(ct);
}, maxAttempts: 5);
```

For a single autocommit statement, the callback can run the command without an
explicit transaction. A generic overload
`ExecuteAutocommitAsync<T>(Func<CancellationToken, Task<T>>, int maxAttempts = 5,
CancellationToken)` returns a value.

If you own the loop, use `IsRetryable` and replay every read and write:

```csharp
const int MaxAttempts = 5;

for (int attempt = 1; ; attempt++)
{
    CamusTransaction tx = await connection.BeginTransactionAsync();
    try
    {
        // Do not catch CamusException in these calls. A failed statement ends tx.
        long balance = await ReadBalance(tx, accountId);
        if (balance < amount)
            throw new InvalidOperationException("Insufficient funds");

        await Debit(tx, accountId, balance - amount);
        await tx.CommitAsync();
        break;
    }
    catch (CamusException ex) when (SerializableRetryHelper.IsRetryable(ex))
    {
        await tx.RollbackAsync();
        if (attempt >= MaxAttempts)
            throw;

        await Task.Delay(Math.Min(20 * (1 << (attempt - 1)), 400));
    }
    catch
    {
        await tx.RollbackAsync();
        throw;
    }
}
```

Notes:

- `IsRetryable` returns true for `CADB0502`, `CADB0504`, and `CADB0505`. It
  always returns false for `CADB0509`. In the driver source it also matches the
  message markers `MustRetry`, `AlreadyLocked`, and `commit returned Aborted`.
  The TypeScript `isRetryable` uses the same codes and markers.
- Other codes, such as `CADB0555`, `CADB0565`, `CADB0824`, and "Unknown
  transaction", are not in the code set.
- An overload `IsRetryable(Exception?)` walks the inner-exception chain. The EF
  Core provider uses it.
- `CommitAsync` and `RollbackAsync` resend the same finalize on `CADB0509`, with
  backoff, before they throw it (driver source, up to 10 extra attempts).
- Set options per transaction with `CamusTransactionOptions`: `IsolationLevel`,
  `Mode`, `Locking`, `Affinity`. Use `CamusTransactionOptions.Snapshot` for a
  serializable read-only snapshot.
- Connection-string defaults: `IsolationLevel`, `TransactionMode`, `Locking`.
  Precedence: per-transaction options, then the connection string, then the
  server default.
- Transaction commands are pinned to the transaction endpoint, even with a
  multi-endpoint `Endpoint` list.
- After a commit, `tx.CommitTimestamp` holds the HLC commit timestamp. It is
  `null` before the commit, after a rollback or a failed commit, and for a
  transaction that wrote nothing. See `distributed-and-historical.md`.

Docs: https://camusdb.github.io/docs/dotnet-driver#serializable-retries

## TypeScript connector

Package: `camusdb`. Helpers exported: `CamusClient`, `withRetry`,
`isRetryable`, `computeDelayMs`, `OPTIMISTIC_TRANSACTION_OPTIONS`,
`SNAPSHOT_TRANSACTION_OPTIONS`.

The common case:

```ts
await client.transaction(async (txn) => {
  await client.execute(
    'UPDATE accounts SET balance = balance - @amount WHERE id = @id',
    { amount, id: from },
    { transaction: txn },
  );

  await client.execute(
    'UPDATE accounts SET balance = balance + @amount WHERE id = @id',
    { amount, id: to },
    { transaction: txn },
  );
});
```

- `transaction(work, options?)` commits when `work` returns and rolls back when
  it throws. On a retryable error it runs `work` again on a fresh transaction.
- In the connector source, `options` accepts `maxAttempts` (default 5),
  `transactionOptions` (`isolationLevel`, `mode`, `locking`, `affinity`), and
  `signal` (an `AbortSignal`).
- `work` must be safe to run more than once. Do not send email or charge a card
  inside it.
- Do not catch a statement error in `work` and return. The commit then fails with
  a code that is not retryable.

Your own unit of work:

```ts
import { withRetry } from 'camusdb';

await withRetry(async (attempt) => {
  await using txn = await client.beginTransaction();
  await client.execute(
    'UPDATE robots SET year = @year WHERE id = @id',
    { year: 1984, id },
    { transaction: txn },
  );
  await txn.commit();
}, { maxAttempts: 5 });
```

- `withRetry(operation, { maxAttempts, signal })` retries only while
  `isRetryable(error)` is true.
- Wrap a whole unit from `BEGIN` to `COMMIT`. Never wrap a commit alone.
- `txn.commit()` and `txn.rollback()` resend the same finalize on `CADB0509`.

Docs: https://camusdb.github.io/docs/typescript-connector

## Python driver

Package: `camusdb` (`camusdb-py`). Start with no transaction open. The helper
begins and commits each attempt, and rolls back on failure:

```python
import camusdb


def reserve_kettle(conn):
    return conn.execute(
        "UPDATE products SET stock = stock - 1 WHERE name = @name AND stock > 0",
        {"name": "kettle"},
    ).rowcount


with camusdb.connect(
    endpoint="http://localhost:5095", database="shop", autocommit=True,
) as conn:
    changed = camusdb.run_transaction(conn, reserve_kettle, max_attempts=5)
```

- For asyncio, pass an async callback to
  `await camusdb.aio.run_transaction(conn, callback, max_attempts=5)`.
- Call the helper with no open transaction. Otherwise it raises
  `ProgrammingError`.
- `CADB0502`, `CADB0504`, and `CADB0505` map to `SerializationFailure`, a
  subclass of `OperationalError`. `camusdb.is_retryable(exc)` supports a custom
  loop.
- `commit()` resends an unresolved finalize (`CADB0509`), up to 10 times. It
  does not replay the callback.
- After a statement failure, the driver raises `InternalError` for each
  statement or commit until you call `rollback()`.

Docs: https://camusdb.github.io/docs/python-driver#transactions-and-retries

## Raw HTTP

Read this section only for a custom client. The drivers do these steps for you.
Do not send `BEGIN` to the SQL endpoints. They return `CADB0407`.

1. `POST /start-transaction` with `databaseName` and optional
   `isolationLevel`, `transactionMode`, `locking`, `priority`.
2. Read `txnIdPT` and `txnIdCounter` from the response.
3. Send each statement with those two fields, to the same node.
4. `POST /commit-transaction` or `POST /rollback-transaction` with the same
   ids.
5. On `CADB0509`, send the same commit or rollback request again.
6. After any other statement error, the server has already rolled back. The ids
   are dead. A `/rollback-transaction` is safe but not needed. Start again.

A successful commit returns `causalToken` and `commitTimestamp`. The commit
timestamp is `null` for a transaction that wrote nothing or rolled back. A
commit retried after `CADB0509` returns the same value.

If a commit or a rollback for the same ids is still in progress, a second one
returns `CADB0501 TransactionAlreadyCompleted`. The server does not guess the
outcome.

A client that disconnects does not start a new write transaction or trigger
another Serializable retry. A write that already started can still commit, so
the outcome is unknown to the client.

An error response looks like this:

```json
{ "status": "failed", "code": "CADB0502", "message": "..." }
```

A streaming query can fail after HTTP `200`. Read the code from the last
trailer line. A streaming autocommit query runs one attempt only.

`ROLLBACK` is idempotent by transaction id.

Docs: https://camusdb.github.io/docs/http-api

## gRPC

- Unary: `StartTransaction` returns a `TxnHandle`. Pass it to each call. End with
  `CommitTransaction` or `RollbackTransaction`.
- The error code travels in the `camus-error-code` trailer. A batch operation
  carries it in `BatchError`.
- A transaction started inside a `BatchExecute` stream belongs to that stream.
  CamusDB rolls it back if the stream ends without `COMMIT` or `ROLLBACK`.
- A failed operation in a transaction rolls it back. A later `COMMIT` on that
  handle fails. A `ROLLBACK` succeeds as a no-op.
- `COMMIT_IF_OK` commits only when no earlier operation of the transaction
  failed. Otherwise it answers with the first failure's code, so a conflict stays
  a conflict for your retry code. A short transaction can fit in one frame.
- `CommitReply` carries the commit timestamp in `commit_timestamp_*`. The fields
  are all zero when the transaction wrote nothing. A batched `COMMIT` or
  `COMMIT_IF_OK` reply has them too. Autocommit replies do not.

Docs: https://camusdb.github.io/docs/grpc-api and
https://camusdb.github.io/docs/sql-transactions#failed-statements

## Review checklist

- [ ] The loop restarts at `BEGIN`, not at the failed statement.
- [ ] The body catches no statement error and continues. There are no savepoints.
- [ ] An expected duplicate uses `ON CONFLICT`, not a caught `CADB0300`.
- [ ] `CADB0555`, `CADB0565`, and `CADB0849` are not replayed automatically.
- [ ] An autocommit write that returned `CADB0509` is checked before it is sent
      again.
- [ ] Every read happens inside the loop, so the replay sees fresh data.
- [ ] The body has no external side effect, or the side effect is idempotent.
- [ ] `CADB0509` is not in the replay set.
- [ ] `CADB0506` is not retried. The code splits the work instead.
- [ ] `CADB0847` is not retried at the same snapshot timestamp.
- [ ] Backoff with jitter is present, and attempts are bounded.
- [ ] Rollback runs on every failure path.
- [ ] All statements of one transaction go to one node. The drivers do this; a
      custom protocol client must do it itself.
- [ ] Application code uses the driver's retry helper, not a hand-written loop.
