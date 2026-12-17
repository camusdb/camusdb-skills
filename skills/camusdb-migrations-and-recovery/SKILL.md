---
name: camusdb-migrations-and-recovery
description: Plans and runs safe CamusDB schema changes and recovers lost data. Covers online DDL (ALTER TABLE, CREATE INDEX, DROP INDEX, backfill), transactional DDL (BEGIN ... COMMIT), schema editions (BEGIN EDITION, SHOW EDITIONS, COMPLETE EDITION, database@edition) for zero-downtime renames and type changes, database aliases (ALIAS = true), rehearsal on a branch (CREATE DATABASE ... BRANCH FROM, SHOW BRANCHES), batched backfills and UPDATE ... FROM under the mutation limit, AS OF SYSTEM TIME recovery, SHOW ORPHAN TABLES, SHOW ORPHAN DATABASES and RELINK TO, TRUNCATE recovery, physical backups and PITR (/v1/restore, camus-cli backup, pitr_bootstrap_from), camus-dump and reimport, and WAL recovery. Use when writing or applying a migration, after an accidental DROP, DELETE, UPDATE or TRUNCATE, when setting up backups, before a server upgrade, or on CADB0503, CADB0506, CADB0509, CADB0510, CADB0530, CADB0534, CADB0537, CADB0538, CADB0539, CADB0600, CADB0847, CADB0850, CADB0853 to CADB0859, CADB0837 or a CADB07xx error.
---

# CamusDB migrations and recovery

This skill helps you change a CamusDB schema without surprises, and get data
back after a mistake. CamusDB runs DDL online, also inside a transaction. It
keeps dropped objects as recoverable orphans, keeps MVCC history for
time-travel reads, and offers physical backups with point-in-time restore. Each
tool has a different window and a different cost. Pick the right one first.

Public docs: https://camusdb.github.io/docs/intro

## Safety rules (always apply)

- Confirm with the user before any destructive or irreversible command. This
  includes `DROP DATABASE`, `DROP TABLE`, `TRUNCATE`, `DELETE`, a wide `UPDATE`,
  `ALTER TABLE ... DROP COLUMN`, `DROP INDEX` in any form, `RESET CLUSTER
  SETTING`, backup `gc`, and any restore step.
- Never add `FORCE` to a `DROP` unless the user asks for a permanent delete.
  A forced drop creates no orphan and cannot be recovered.
- Rehearse every migration on a branch first. Apply to the real database only
  after the branch run passes.
- Record an absolute UTC timestamp before you apply a risky change. It is your
  `AS OF SYSTEM TIME` anchor if something goes wrong.
- Recover into a new name first. Inspect it. Only then copy data back.

## Pick the right tool

| Situation | Tool | Window |
| --- | --- | --- |
| Rows changed or deleted by mistake | `AS OF SYSTEM TIME` + CTAS, then `INSERT ... SELECT` or `UPDATE ... FROM` | MVCC history, about 1 hour by default |
| `DROP TABLE` or `DROP DATABASE` (root database) | `SHOW ORPHAN ...` + `RELINK TO` | `orphan_retention_ms`, 7 days by default |
| `TRUNCATE TABLE` | `SHOW ORPHAN TABLES` (`retired contents`, id ends in `~retired`) + `RELINK TO` | `orphan_retention_ms` |
| Node or cluster data loss, or a point before the MVCC window | Physical backup + offline restore | The chain's recoverable range |
| Move data to another machine, storage revision, storage engine, or routing mode | `camus-dump` + `camus-cli -f` | Not a recovery tool for large data |
| Add a node to a running cluster without a full snapshot | Restored backup + `pitr_bootstrap_from` | The chain's range, inside the leader's retention |
| Process crash or restart | WAL replay, automatic | Nothing to do |

Not recoverable by any in-engine tool: a dropped column, a dropped branch, a
table dropped inside a branch, a `FORCE` drop, and a reclaimed orphan. Only a
physical backup or a dump can bring those back.

Recovery recipes and retention: [references/recovery-playbook.md](references/recovery-playbook.md).

## Workflow: a safe migration

Follow this checklist for any schema change on a database with data.

1. **Inspect the current state.**
   ```sql
   SHOW CREATE TABLE orders;
   SHOW INDEXES FROM orders;
   SELECT COUNT(*) FROM orders;
   SHOW BRANCHES FROM prod;
   ```
2. **Check the preconditions for a branch.** The source must have no schema
   change in flight and no foreign key still being added. Otherwise branch
   creation fails with `CADB0400`.
3. **Create a rehearsal branch.** It copies no rows. It reads the source
   snapshot and writes into its own overlay.
   ```sql
   CREATE DATABASE prod_migration_test BRANCH FROM prod;
   USE prod_migration_test;
   ```
   `USE` is a `camus-cli` command. Other clients name the database in the
   connection string. With authentication on, a branch starts with no
   database or table grants.
4. **Run the migration script on the branch.** Use the same file you will run
   on the real database.
   ```bash
   camus-cli prod_migration_test -f migration.sql
   ```
   `-f` stops at the first failing statement and exits with status `1`.
   Without `BEGIN`, each statement commits on its own, and earlier statements
   stay applied. To make the script all or nothing, wrap it in
   `BEGIN; ... COMMIT;`. See [Transactional DDL](#transactional-ddl).
5. **Verify on the branch.** Check the new schema, row counts, constraints, and
   key query plans.
   ```sql
   SHOW CREATE TABLE orders;
   SHOW INDEXES FROM orders;
   EXPLAIN (ANALYZE) SELECT id, status FROM orders WHERE status = "paid";
   ```
6. **If the run fails,** fix the script, drop the branch, and repeat from
   step 3. Do not patch a half-migrated branch.
7. **Drop the branch** once it passed. Ask the user first. Drop descendants
   before parents (`SHOW BRANCHES FROM prod_migration_test`), or the drop fails
   with `CADB0508`. A live branch pins source history and disk space.
   ```sql
   DROP DATABASE prod_migration_test;
   ```
8. **Prepare a rollback anchor on the real database.** Note the UTC time. For a
   large or destructive change, also confirm a recent physical backup exists
   (`backup list` in `camus-cli`).
9. **Apply to the real database** after the user confirms. Use the same file.
10. **Verify the real database** with the checks from step 5. Run `ANALYZE` on
    tables whose shape or contents changed a lot.

Branch details: [references/branching.md](references/branching.md).

## Key rules for online DDL

CamusDB stages a new column or index through `DeleteOnly`, `WriteOnly`, then
`Public`, and backfills existing rows before `Public`. The backfill is
checkpointed and resumes after a restart or a schema leader change. A batch
that loses a row lock to a writer is retried without limit, so a busy table is
still indexed, only more slowly.

Common forms (the full catalog is in the reference):

```sql
ALTER TABLE machines RENAME COLUMN name TO display_name;
ALTER TABLE robots ADD INDEX robots_kind_idx (kind) INCLUDE (name, year);
DROP INDEX IF EXISTS robots.robots_kind_idx;
ALTER TABLE products ADD CONSTRAINT positive_price CHECK (price > 0);
ALTER TABLE employees ALTER COLUMN name SET NOT NULL;
```

Rules the agent must respect:

- **Renames are metadata only.** Renaming a table, column, or index moves no
  data. Foreign keys and `CHECK` constraints follow the rename. A trigger that
  names a column blocks its rename and its drop with `CADB0530`.
- **A NOT NULL column on a non-empty table needs a default.** Without one, the
  statement fails with `CADB0301`. Otherwise, add it nullable, backfill in
  batches, then run `ALTER COLUMN ... SET NOT NULL`.
- **Prefer `ADD COLUMN ... DEFAULT` over a mass `UPDATE`.** The internal
  backfill is exempt from the mutation limit. A user `UPDATE` is not.
- **Validation scans run before commit.** `ADD CONSTRAINT ... CHECK`,
  `ADD CONSTRAINT ... FOREIGN KEY`, and `SET NOT NULL` fail if an existing row
  violates the rule. Run a query for violators first.
- **Dependent objects block drops** with `CADB0530 DependentObjectsExist`: a
  view, a foreign key, or a `CHECK` constraint that uses the target. You also
  cannot drop a column that an index uses (key, `INCLUDE`, or expression). Drop
  the index or constraint first.
- **A type change needs a schema edition.** Without one, add a new column, backfill
  it, switch readers, then drop the old column.
- **A dropped column is gone for good.** Time travel reads through the current
  schema, so it cannot project a dropped column. Copy the column out first.
- **A transaction pins the schema** of its tables and views. A concurrent schema
  change fails a later statement or the commit with `CADB0502`. Retry from `BEGIN`.
- **DDL on another table does not wait.** A backfill or validation holds only
  its own table, in standalone and cluster mode. DDL on that table waits.
  Let staged changes on a source finish before you branch it.
- **Drops purge in the background.** An autocommit `DROP INDEX` deletes its entries
  after it returns. The name is free at once.
- **A failed `ADD COLUMN` or `ADD CONSTRAINT` leaves nothing.** Rerun it.
- **Read the schema before you rerun a failed DDL.** A `CADB0099` change can still
  commit. `CADB0504` means nothing was committed.
- **Quiesce writers before adding a foreign key.** A long transaction that
  wrote an orphan row before the constraint existed can still commit it.

### Transactional DDL

`transactional_ddl_enabled` is on by default. Inside `BEGIN ... COMMIT`, schema changes and row writes commit together, and `ROLLBACK` discards both.
Later statements in the transaction see the new schema.

```sql
BEGIN;
CREATE TABLE order_statuses (code STRING PRIMARY KEY, label STRING);
INSERT INTO order_statuses (code, label) VALUES ('pending', 'Pending');
COMMIT;
```

- Run `TRUNCATE`, `REWRITE STORAGE`, `ALTER SEQUENCE ... RESTART`,
  `CREATE MATERIALIZED VIEW`, `REFRESH MATERIALIZED VIEW`, and
  `CREATE TABLE ... RELINK` in autocommit. In a transaction they fail with
  `CADB0538`, and so does DDL in a second database. `CREATE DATABASE` and
  `GRANT` always commit on their own.
- On a table that existed before `BEGIN`, run `CREATE INDEX`, a column fill,
  and constraint checks before any other change or write to that table.
  Otherwise the statement fails with `CADB0538`.
- The transaction obeys the mutation limit (CTAS rows included) and the
  one-hour lifetime. Keep large data moves out of it.
- The first schema change holds the database's DDL lock until the transaction
  ends. Other DDL waits in arrival order and fails with `CADB0504` after
  30 seconds. Keep these transactions short.
- If `COMMIT` returns `CADB0509`, send `COMMIT` again on the same transaction.
  Do not run the work again.

Full rules and error codes: [references/online-ddl.md](references/online-ddl.md).

### Old and new application versions at the same time

A rename, a drop, or a type change breaks the application instances that still run
the old version. Put the change in a schema edition:

```sql
BEGIN;
BEGIN EDITION 'v2';                  -- first schema statement of the transaction
ALTER TABLE orders RENAME COLUMN note TO delivery_note;
COMMIT;
-- old application: database `shop` or `shop@base`; new application: `shop@v2`
ALTER DATABASE shop COMPLETE EDITION 'v2';   -- after the old application stops
```

Completion removes the old columns. Ask the user first. To rename the database
itself, use `WITH (ALIAS = true)`. Read
[references/editions-and-aliases.md](references/editions-and-aliases.md) first.

## Key rules for data backfills

A user transaction may hold at most 20,000 mutations by default
(`max_mutations_per_transaction`). The limit fails with
`CADB0506 TransactionMutationLimitExceeded`. Retrying the same statement fails
again. Split the work.

| Operation | Mutations per row |
| --- | --- |
| Insert or delete, table with `K` secondary indexes | `2 + K` |
| Update that changes `M` indexed columns | `1 + 2M` |
| Each out-of-line large value written or deleted | `+1` |

Pick a batch size well below `20000 / cost_per_row`. Use a predicate that
excludes rows already done, and repeat until a run affects 0 rows:

```sql
UPDATE orders SET status = "archived"
WHERE status = "closed" AND closed_at < "2026-01-01"
LIMIT 4000;
```

`UPDATE` and `DELETE` require a `WHERE` clause and accept `LIMIT`. To empty a
whole table, use `TRUNCATE` instead of `DELETE`. It costs no mutations.

`UPDATE ... FROM` and `DELETE ... USING` read other tables. They take no
`LIMIT`, so slice them with a `WHERE` range. See [references/online-ddl.md](references/online-ddl.md#fill-a-column-from-another-table).

`INSERT ... SELECT` and the row load of `CREATE TABLE ... AS SELECT` are user
writes. They also obey the limit. For a large copy, run CTAS `WITH NO DATA`,
then `INSERT ... SELECT` in `WHERE` or `LIMIT` slices. The source can be a
plain view.

A copy can lock its source range until commit, or fail to commit under
optimistic locking. A source with `AS OF SYSTEM TIME` takes no lock. Read
[copy locks](references/online-ddl.md#copy-locks) before a bulk copy.

Raise the cap only with the user's consent, and only temporarily
(`SET CLUSTER SETTING max_mutations_per_transaction = 40000;`, then
`RESET CLUSTER SETTING max_mutations_per_transaction;`).

## Key rules for recovery

- **Time travel is read-only and autocommit only.** It fails inside an
  explicit transaction with `CADB0409`. Feed it into `INSERT ... SELECT` or
  CTAS to write the old data into the present. Write the clause once, on the
  outer query. In a subquery or a CTE it fails with `CADB0409`.
- **Use an absolute timestamp for multi-statement recovery.** A relative
  offset such as `'-2h'` moves with each statement.
- **History past retention fails with `CADB0847 SnapshotTooOld`.** A retry at
  the same timestamp fails again. A copy that reads no rows returns a warning.
- **After a `TRUNCATE`,** time travel before the cut fails with `CADB0537`.
  Use `SHOW ORPHAN TABLES` and `RELINK TO` instead.
- **In a branch,** a snapshot before the fork fails with `CADB0850`. Query the
  source database that `SHOW ANCESTORS FROM <branch>` lists.
- **Put changed values back from a side table.** `AS OF SYSTEM TIME` does not
  work directly with `UPDATE`. Copy the old rows with CTAS, then run
  `UPDATE ... FROM` the copy.
- **`RELINK TO` needs a free name.** Copy the orphan id exactly. Run it in autocommit. Recovered tables come back without foreign keys. Add them
  again with `ALTER TABLE ... ADD CONSTRAINT`.

```sql
SHOW ORPHAN DATABASES;
CREATE DATABASE sales_recovered RELINK TO '7';
SHOW ORPHAN TABLES;                                  -- in the current database
CREATE TABLE orders_recovered RELINK TO 'A0';
CREATE TABLE orders_before_truncate RELINK TO '1~retired';
```

## Backups, dumps, and WAL

- **Physical backups** cover a whole node, and are off until you set
  `kahuna.backup_dir`. Use the HTTP API (`/v1/backups/*`, `/v1/restore`, port
  `5095`) or `camus-cli backup ...` (`backup restore` needs 0.20.4). A restore is
  offline into a fresh directory. See [references/backup-and-restore.md](references/backup-and-restore.md).
- **Add a node to a running cluster from a backup** with a seeded join
  (`pitr_bootstrap_from`). A restored data root started alone loses its data to
  the leader's snapshot.
- **`camus-dump`** writes replayable SQL with tables, sequences, functions, and
  triggers, but no views. Use it for small databases, single tables, moving
  data between machines, and crossing storage revisions. Do not use it for
  disaster recovery of large data. See
  [references/dump-and-reimport.md](references/dump-and-reimport.md).
- **WAL recovery is automatic.** At startup, each partition replays its
  committed Raft log before the databases open. Uncommitted entries are not
  applied. Never delete or edit the `kv` or `wal` directories under `data_dir`.
  Replay assumes intact data: it does not repair damaged files.
- **Detected storage damage** (`CADB0837 StorageCorrupted`) stops the store.
  It is not retryable and is never an empty result. `GET /v1/cluster/health`
  then returns HTTP 503. See Recipe 6 in
  [references/recovery-playbook.md](references/recovery-playbook.md).

## Upgrade a server

An upgrade can change how stored objects behave: integer ranges, `LIKE`
escapes, operator grouping, reserved words (`USING`, `CURRENT_DATE`), date patterns,
view column types, and expression indexes. Rehearse the upgrade on a branch, inspect
`SHOW CREATE TABLE` and `SHOW CREATE VIEW`, and keep all nodes on one version
when results must agree. Read
[references/upgrade-behavior.md](references/upgrade-behavior.md) first.

## Choices you cannot change in place

Each of these needs a logical dump and reimport into a new target. See
[references/dump-and-reimport.md](references/dump-and-reimport.md).

- **Routing mode.** `key_range_sharding` is recorded when the cluster is
  created. A node set to the other mode refuses to start (`CADB0600`).
- **Storage engine.** Solarium and RocksDB do not read each other's files.
- **Storage revision.** A newer revision does not read older files.
- **Standalone to cluster.** A standalone node refuses every join. To grow
  later, start one node in cluster mode.

## Common mistakes

- Assuming time travel reaches days back. By default history follows
  `kahuna.pitr_window_seconds` (3600 seconds). Older reads fail with `CADB0847`.
- Using `NOT IN (SELECT id FROM orders)` in a time-travel `INSERT ... SELECT`.
  Every subquery reads the same historical snapshot, not the live table. Copy
  the snapshot to a side table first, then diff against the live table.
- Leaving a transaction with DDL open. It blocks all other DDL in the database.
- Pointing a restore at the live `data_dir`, or its `kv` or `wal` subdirectory
  (`CADB0707`).
- Dropping an index first when you replace it on a live table. Create the new
  one, verify the plan, then drop the old one.
- Forgetting that `camus-dump` exports no views, passwords, or superuser status.

## References

- [references/online-ddl.md](references/online-ddl.md): read before any
  `ALTER TABLE`, index, `BEGIN ... COMMIT` migration, or backfill, or on a DDL error.
- [references/editions-and-aliases.md](references/editions-and-aliases.md): read before
  a rename, a drop, or a type change under live traffic, and for a database rename.
- [references/branching.md](references/branching.md): read when creating,
  inspecting, or dropping branches.
- [references/recovery-playbook.md](references/recovery-playbook.md): read
  after any accidental write, drop, or truncate.
- [references/backup-and-restore.md](references/backup-and-restore.md): read
  when enabling backups, taking one, or restoring.
- [references/dump-and-reimport.md](references/dump-and-reimport.md): read when
  moving data between servers or storage revisions.
- [references/upgrade-behavior.md](references/upgrade-behavior.md): read before
  an upgrade, or when a stored object acts differently after one.

Public docs, under `https://camusdb.github.io/docs/` (append the page name):
`sql-schema`, `sql-indexes`, `distributed-schema`,
`sql-transactions#transactional-schema-changes`, `schema-editions`,
`database-aliases`, `database-branching`,
`transaction-limits`, `time-travel-reads`, `insert-select-and-ctas`,
`recover-dropped-objects`, `truncate-table`, `check-constraints`,
`foreign-keys`, `materialized-views`, `sequences`, `backup-and-restore`,
`camus-dump`, `logical-dump-and-reimport`, `key-range-sharding`,
`growing-a-one-node-cluster`, `configuration`, `settings-reference`,
`wal-recovery`, `cluster#check-storage-health`, `views`, `databases`,
`sql-writes`, `joins-and-subqueries`, `error-codes`, and `csharp-extensions`.
