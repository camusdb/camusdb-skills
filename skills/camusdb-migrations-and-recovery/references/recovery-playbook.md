# Recovery playbook

Sources: https://camusdb.github.io/docs/time-travel-reads,
https://camusdb.github.io/docs/insert-select-and-ctas,
https://camusdb.github.io/docs/sql-writes,
https://camusdb.github.io/docs/error-codes,
https://camusdb.github.io/docs/recover-dropped-objects,
https://camusdb.github.io/docs/truncate-table,
https://camusdb.github.io/docs/sequences,
https://camusdb.github.io/docs/database-branching,
https://camusdb.github.io/docs/configuration,
https://camusdb.github.io/docs/cluster#check-storage-health,
https://camusdb.github.io/docs/wal-recovery

Before any recovery: stop the process that caused the damage. Then ask the user
to confirm the target time, the affected tables, and the recovery name.

## Retention windows

| Mechanism | Setting | Default | Notes |
| --- | --- | --- | --- |
| MVCC history (time travel) | `kahuna.persistent_revision_retention_age_seconds` | Unset: follows `kahuna.pitr_window_seconds` (`3600`) | Must be at least the PITR window, or `0` to disable age pruning. A restart setting. A read past it fails with `CADB0847`. |
| Per-key revision cap | `kahuna.persistent_revision_retention_count` | `0` (off) | Can trim history below the PITR window on hot keys. Prefer the age bound. |
| Orphans (dropped and truncated) | `orphan_retention_ms` | `604800000` (7 days) | `0` or below keeps orphans without limit. |
| Orphan reclaimer | `orphan_reclaim_interval_ms` | `300000` (5 minutes) | `0` or below disables the sweep. |
| Live WAL kept for PITR | `kahuna.pitr_window_seconds` | `3600` | Must be above `0`, at most `21600` (6 hours). |
| Backup chains | `kahuna.backup_retention_*` | `0` (no limit) | Each chain keeps its own recoverable range. |
| Branch hold lease | `branch_snapshot_hold_lease_ms` | `300000` | A live branch pins its source history. |

Use `SHOW VARIABLES LIKE 'orphan_%';` to see what a node resolved, and whether
a key can change at runtime. `SHOW VARIABLES LIKE 'kahuna.%retention%';` shows
the effective storage values. `kahuna.*` keys always need a restart.

A time-travel read that needs history that retention already pruned fails with
`CADB0847 SnapshotTooOld` (HTTP 409). It does not return missing rows or older
values. A retry at the same timestamp fails again. Choose a newer timestamp,
or raise retention before you need older history. Age retention keeps the
revision visible at the start of the window, so an unchanged row stays
readable through the whole window. A live branch protects its fork snapshot
with a hold, independently of the age window.

The expiry shown by `SHOW ORPHAN ...` is when an orphan becomes eligible for
reclamation. Recovery works until it is actually reclaimed.

## Recipe 1: rows deleted or overwritten by mistake

Time travel reads current tables as they were at a past instant. It works for
updated rows and deleted rows. It does not work for a dropped column, or for a
table that was dropped and created again (new internal id). In a branch, it
cannot read before the fork (`CADB0850`): run the recovery in the source
database that `SHOW ANCESTORS FROM <branch>` lists.

1. Pick an absolute UTC instant just before the incident. Do not use a
   relative offset across several statements.
2. Look at the old data. This is read-only and autocommit only.

   ```sql
   SELECT id, customer, total
   FROM orders AS OF SYSTEM TIME '2026-08-07 14:00:00+00:00'
   WHERE customer = 'acme';
   ```

3. Rescue the old rows into a new side table.

   ```sql
   CREATE TABLE orders_rescue AS
   SELECT id, customer, total
   FROM orders AS OF SYSTEM TIME '2026-08-07 14:00:00+00:00'
   WHERE customer = 'acme';
   ```

   CTAS adds its own key column. Because the query already outputs `id`, the
   new key column is named `id2`. CTAS copies no index, constraint, or default.
   Its row load counts against `max_mutations_per_transaction`. For a large
   rescue, create the table `WITH NO DATA`, then copy slices with
   `INSERT ... SELECT ... AS OF SYSTEM TIME` and a range predicate per slice.

4. Check the response. A historical copy that read nothing reports 0 rows and
   a warning. The warning lists the possible causes: the source was empty at
   that snapshot, the history was reclaimed, or the rows were deleted after
   the snapshot. Check the timestamp and the filter. A read that needs pruned
   history fails with `CADB0847 SnapshotTooOld` instead.
5. Put the rows back. Read from the side table, not from a historical query.
   In a historical statement, every subquery also reads the past.

   ```sql
   INSERT INTO orders (id, customer, total)
   SELECT r.id, r.customer, r.total
   FROM orders_rescue r
   WHERE NOT EXISTS (SELECT * FROM orders o WHERE o.id = r.id)
   LIMIT 5000;
   ```

   Repeat until it inserts 0 rows. Size the batch by the mutation cost of the
   target table. A live source holds an exclusive range lock until commit under
   Serializable, and under key-range sharding at every isolation level. Under
   optimistic locking, every visited row is a commit dependency. Keep batches
   small on a busy source. A `GENERATED ALWAYS AS IDENTITY` column refuses
   supplied values unless the insert uses `OVERRIDING SYSTEM VALUE`.

6. For a wrong `UPDATE`, rescue the old values the same way. Then copy them
   back with `UPDATE ... FROM` the side table. `AS OF SYSTEM TIME` does not
   work directly with `UPDATE`, so always go through the side table.

   ```sql
   UPDATE orders AS o
   SET total = r.total
   FROM orders_rescue AS r
   WHERE o.id = r.id AND o.total <> r.total;
   ```

   - Only `orders` changes. The joined form takes no `LIMIT`. Slice a large
     set with a `WHERE` range on the side table, and repeat until a run
     updates 0 rows. `o.total <> r.total` skips rows already restored.
   - `<>` with a `NULL` on either side is unknown, so those rows are skipped.
     Restore them with a separate statement that tests `IS NULL`.
   - Each target row must match one side-table row. More than one match fails
     the whole statement with `CADB0400` before it writes.
   - You cannot assign the primary key in this form.
   - Under Serializable, the match takes exclusive range locks on `orders` and
     on the side table. Keep slices small on a busy table.

7. Verify counts and spot-check rows. Ask before dropping `orders_rescue`.

A historical copy is cheap. It takes no range locks, registers no commit
dependency, and blocks no writer. While it runs, the engine pins the revision
floor at the requested snapshot.

### Time-travel syntax

```sql
SELECT * FROM leaderboard AS OF SYSTEM TIME '-10s';
SELECT * FROM accounts AS OF SYSTEM TIME '2026-07-19T20:00:00Z' WHERE id = 9910;
SELECT * FROM accounts AS OF SYSTEM TIME 1721420000000;
SELECT c.name, o.total
FROM customers c JOIN orders o ON o.customer_id = c.id
AS OF SYSTEM TIME '-5m'
WHERE o.total > 100;
```

- Place the clause after the `FROM` source (after the joins), before `WHERE`.
  It applies to the whole statement. Subqueries and CTEs read the same
  snapshot.
- Write the clause once, on the outer query. In a subquery, a CTE body, or one
  operand of a `UNION`, it fails with `CADB0409`. To read a set operation in the
  past, wrap it in a derived table and put the clause after it:

  ```sql
  SELECT * FROM (
    SELECT id FROM orders UNION SELECT order_id FROM refunds
  ) AS ids AS OF SYSTEM TIME '-10m';
  ```

- Values: a negative offset (`ms`, `s`, `m`, `h`, `d`), an absolute timestamp
  (UTC if no zone), epoch milliseconds, or a bound parameter.
- Not allowed, with `CADB0409 InvalidAsOfSystemTime`: a historical `SELECT`
  inside an explicit transaction (the transaction is rolled back), the clause
  in a subquery of `UPDATE`, `DELETE`, or `INSERT`, a positive offset, future
  times, and times at or before the Unix epoch.
- `INSERT ... SELECT` and CTAS take the clause on their outer source query. They
  also work inside an explicit transaction. Only the source reads the past.

## Recipe 2: a dropped table

Applies to tables in a root database, dropped without `FORCE`.

```sql
USE sales;
SHOW ORPHAN TABLES;
CREATE TABLE orders_recovered RELINK TO 'A0';
SELECT * FROM orders_recovered LIMIT 10;
```

- `SHOW ORPHAN TABLES` needs a current database. Columns: `id`, `kind`,
  `former_name`, `dropped_at`, `expires_at`.
- `kind` is `dropped table` for a drop and `retired contents` for a truncate.
  The contents that a materialized view refresh replaced are not listed.
- The orphan id is opaque. Copy it exactly.
- Run `CREATE TABLE ... RELINK TO` in autocommit. Inside `BEGIN ... COMMIT` it
  fails with `CADB0538`.
- The recovered table keeps rows, indexes, primary key, unique and check
  constraints, and column definitions. It loses foreign keys. Add them back:

  ```sql
  ALTER TABLE orders_recovered ADD CONSTRAINT orders_customer_fk
    FOREIGN KEY (customer_id) REFERENCES customers (id);
  ```

- `RELINK TO` takes any free name, also the former name. A name in use fails with
  `CADB0013`. If you recovered into a new name, confirm with the user, then rename:
  `ALTER TABLE orders_recovered RENAME TO orders;`.
- A regular `DROP TABLE` keeps the table's owned sequences (identity and
  `SERIAL` columns) with the orphan. A new table with the same name gets a
  sequence with a suffix, such as `tickets_ticket_no_seq1`.
- In the current release, after a relink, an insert that leaves out the
  identity column fails with `CADB0301`. Test the insert path before you put
  the table back in service.

## Recipe 3: a dropped database

Applies to root databases dropped without `FORCE`. Branches are not
recoverable.

```sql
SHOW ORPHAN DATABASES;
CREATE DATABASE sales_recovered RELINK TO '7';
USE sales_recovered;
SHOW TABLES;
```

- `SHOW ORPHAN DATABASES` needs no current database. Columns: `id`,
  `former_name`, `dropped_at`, `expires_at`.
- Ids are never reused. If a new `sales` already exists, the old one is still
  recoverable under another name, such as `sales_before_migration`.
- `RELINK TO` takes any free name, also the former name. To restore the original
  name later, confirm with the user, then
  `RENAME DATABASE sales_recovered TO sales;` once the name is free. Rename
  when no application uses the database. An open transaction that sends its
  next statement with the old name gets `CADB0010` and is rolled back.

## Recipe 4: a truncated table

`TRUNCATE` keeps the old rows as `retired contents`.

```sql
SHOW ORPHAN TABLES;
CREATE TABLE orders_before_truncate RELINK TO '1~retired';
```

- New truncate records have an id with a `~retired` suffix, such as
  `1~retired`. Records from an earlier version can have a bare id. Use the id
  exactly as listed.
- If the table is later dropped with a regular `DROP TABLE`, the drop adds a
  separate `dropped table` record. Each record relinks its own rows while it
  is in retention.
- The live table is untouched. It keeps rows written after the truncate.
- Time travel to before the truncate fails with `CADB0537
  SnapshotPrecedesContentsGeneration`. Read the relinked table instead.
- Only the latest truncate cut is known. After several truncates, every
  snapshot before the last cut is refused.
- A dependent materialized view keeps stale rows until
  `REFRESH MATERIALIZED VIEW`. To empty a materialized view, use
  `REFRESH MATERIALIZED VIEW ... WITH NO DATA`. `TRUNCATE` on it fails with
  `CADB0525`.
- `TRUNCATE ... RESTART IDENTITY` resets only sequences owned by the table's
  identity or serial columns. If the restart fails after the table is empty,
  CamusDB lists the sequences it could not restart. Run
  `ALTER SEQUENCE ... RESTART` on them.
- A row-level TTL job that started before the truncate stops. It deletes no
  rows from the retired or the new contents.
- `camus-cli` 0.18.4 and earlier sent `TRUNCATE` outside an open transaction, so
  a later `ROLLBACK` did not restore the rows. Recover them with `RELINK`.
- After refilling, run `ANALYZE`. Old statistics are ignored.

## Recipe 5: outside every in-engine window

Use a physical backup. Restore offline into a new directory, start a server on
it, then copy the needed data back with `camus-dump` and `camus-cli`. See
[backup-and-restore.md](backup-and-restore.md) and
[dump-and-reimport.md](dump-and-reimport.md).

## Recipe 6: detected storage damage

With RocksDB or Solarium, a store that detects damage stops serving data. The
node gives up leadership and does not campaign. It does not rewrite the damaged
files.

- A read that reports `CADB0837 StorageCorrupted` failed. It did not find zero
  rows. It returns HTTP 500 or gRPC `DATA_LOSS`. Do not retry it as a
  transaction conflict.
- `GET /v1/cluster/health` returns HTTP 503 and `ready: false` when the node
  reports a store or partition storage fault. Read the body too: `storageFault`
  has the engine's message, and `partitionStorageFaults` lists hosted
  partitions. The messages can contain file paths. With authentication on,
  only a superuser sees these details.
- The endpoint does not scan for damage and does not repair it. A healthy
  endpoint does not prove that every stored byte is intact.
- Keep the damaged node out of service. Recover from the surviving replicas, or
  restore a [backup](backup-and-restore.md).

After a restart, `kahuna.raft_lost_acknowledged_entries_policy` decides what a
replica does when it finds that it lost log entries it acknowledged:

| Value | Behavior |
| --- | --- |
| `quarantine` (default) | The replica does not vote or campaign until its leader repairs it. With one replica there is no peer to repair from, so the partition stays leaderless and logs a Critical message. |
| `accept_and_log` | Accepts and logs the loss. This turns off the safety fence. It does not restore the entries. With one replica, the loss is permanent. |

A policy change needs a restart. An invalid value fails startup with
`InvalidConfig`. The policy does not repair damaged storage or restore a backup.

Backend limits:

- SQLite has no page checksums. Its WAL replay can stop at a damaged frame.
- SQLite Raft metadata uses `synchronous=NORMAL`, whatever `kahuna.wal_sync_writes` says.

To test recovery after a range split at a known point, call
`POST /v1/cluster/split-range` with `database`, `table`, optional `index`, and
`maxKeys` (default 1,000,000). The endpoint chooses the median key. With
authentication on, the caller must be a superuser. With it off, the endpoint
accepts loopback calls only. Automatic splits stay the normal way to handle growth. See
https://camusdb.github.io/docs/key-range-sharding#split-a-range-manually.

## Forced drops

`DROP TABLE ... FORCE` removes the table and frees its name at once. Its rows
and index entries are purged in the background, and the purge resumes after a
restart or a schema leader change. `DROP TABLE` in a branch works the same way.
Neither creates an orphan. Truncate records of the table stay recoverable for
their retention window. `DROP DATABASE ... FORCE` waits for its purge.

## Preventive habits

- Use plain `DROP` first. Use `FORCE` later, only when nobody needs the data.
- Raise `orphan_retention_ms` if a 7-day window is too short for your team.
- Keep a physical backup chain. A recoverable drop does not replace a backup.

## Error codes

| Code | Name | Meaning |
| --- | --- | --- |
| `CADB0409` | `InvalidAsOfSystemTime` | Bad timestamp form, positive offset, future time, a clause in a subquery or CTE, or a historical `SELECT` inside an explicit transaction. |
| `CADB0510` | `OrphanNotFound` | Unknown or reclaimed orphan id. |
| `CADB0012` | `DatabaseAlreadyExists` | `CREATE DATABASE ... RELINK TO` target name is taken, also by an alias, or the orphan was already recovered. |
| `CADB0013` | `TableAlreadyExists` | `CREATE TABLE ... RELINK TO` target name is taken, or the orphan was already recovered. |
| `CADB0537` | `SnapshotPrecedesContentsGeneration` | Time travel before a truncate cut. |
| `CADB0850` | `SnapshotPrecedesBranchFork` | Time travel in a branch before its fork. Query the source database. |
| `CADB0847` | `SnapshotTooOld` | Retention pruned history the read needs. HTTP 409. Do not retry the same timestamp. Choose a newer one, or begin a new transaction. |
| `CADB0538` | `StatementNotAllowedInTransaction` | `TRUNCATE` or `CREATE TABLE ... RELINK` inside `BEGIN`. |
| `CADB0525` | `ViewNotUpdatable` | `TRUNCATE` of a view or a materialized view. |
| `CADB0530` | `DependentObjectsExist` | `TRUNCATE` or `DROP` of a referenced parent. |
| `CADB0534` | `ConcurrentSchemaChange` | Lost a race with another truncate. Retryable. |
| `CADB0517` | `InsufficientPrivilege` | `TRUNCATE` needs both `DELETE` and `DROP` on the table. |
| `CADB0837` | `StorageCorrupted` | The store reports damage. Not retryable. Never read it as an empty result. |

An orphan that was already recovered fails with `CADB0012` (a database) or
`CADB0013` (a table). `CADB0510` means that the id does not exist or was reclaimed.
After any of these errors, check `SHOW TABLES` or `SHOW DATABASES` and `SHOW ORPHAN ...`
before you try again.
