# Online DDL in CamusDB

Sources: https://camusdb.github.io/docs/sql-schema,
https://camusdb.github.io/docs/distributed-schema,
https://camusdb.github.io/docs/sql-indexes,
https://camusdb.github.io/docs/sql-transactions#transactional-schema-changes,
https://camusdb.github.io/docs/transaction-limits,
https://camusdb.github.io/docs/insert-select-and-ctas,
https://camusdb.github.io/docs/foreign-keys,
https://camusdb.github.io/docs/check-constraints,
https://camusdb.github.io/docs/sql-writes,
https://camusdb.github.io/docs/csharp-extensions,
https://camusdb.github.io/docs/schema-editions,
https://camusdb.github.io/docs/settings-reference,
https://camusdb.github.io/docs/error-codes

## Contents

- How a DDL statement runs
- Transactional DDL
- Statement catalog
- Changes blocked by dependent objects
- Patterns for common migrations
- Copy locks
- Error codes for DDL

## How a DDL statement runs

In cluster mode the schema is replicated state. The committed schema log in
Kommander (Raft) is the source of truth. A DDL statement follows this path:

1. A client sends the statement to a node.
2. A follower forwards the statement, or the change it built, to the schema
   leader. The request carries a stable operation id, so a retry after a lost
   response does not apply twice.
3. The leader validates it against the current schema version.
4. The change is written as a replicated log entry and committed by Raft.
5. Each node applies the change locally.
6. The leader waits for live nodes that hold the database open to acknowledge
   the version before the next stage.

Versions only increase. A database has a schema version counter. Each table has
its own version. Each stored row keeps the schema version of its write.

### Where to send DDL in a cluster

| Statement | Where to send it |
| --- | --- |
| Tables, columns, indexes, constraints, renames, `TRUNCATE`, `COMMENT ON` | Any node. |
| View and materialized-view DDL, `REFRESH MATERIALIZED VIEW` | Any node. A follower forwards the change. |
| `ALTER TABLE ... SET` and `RESET` | Any node. |
| Sequence DDL | Any node. A follower forwards the change. |
| Functions, triggers, and extensions | The database's schema leader. Another node returns `CADB0099` and names the leader. |

### Staged states

| State | Meaning |
| --- | --- |
| `DeleteOnly` | The element exists in metadata. Normal reads and writes ignore it. |
| `WriteOnly` | New writes maintain the element. Reads do not depend on it yet. |
| `Public` | The element is fully visible to queries. |

- Adding a column or an index is staged: metadata, then writes, then backfill,
  then publish.
- Removing a column can be staged in reverse order.
- In autocommit, `DROP INDEX` is also staged in reverse order. Its entries are
  deleted by a background job after the statement returns.

### Backfill

- A new column with a default is backfilled before it becomes `Public`.
- A new index is backfilled before the planner can use it.
- The backfill coordinator checkpoints progress. A new schema leader resumes
  from the checkpoint after a restart or leader change.
- A standalone node also records ordered index builds as jobs. It can resume an
  interrupted build when the database opens. A failed build, such as a unique
  index over duplicate keys, removes its entries.
- Each batch locks its rows, reads them again, writes, and commits. The locks
  apply under any configured locking mode. A concurrent update is not
  overwritten, and a concurrent delete is not undone.
- A batch that loses a lock is retried with no attempt limit. It halves on each
  loss and doubles on each win. Only a non-retryable error, such as a duplicate
  key or a cancellation, ends the build.
- Column fills use batches of 256 rows. Index builds scan 500 rows per batch.
- During a fill, an `UPDATE` that does not name the new column is accepted. The
  `NOT NULL` rule applies only to a value a statement assigns, until `Public`.
- A column fill also fills a `NULL` in a column with a default. No statement can
  name the column before it is readable, so that `NULL` is not a user's value.
- Internal DDL and backfill transactions are exempt from
  `max_mutations_per_transaction`. User DML is always counted.
- A column fill gives each existing row the value an `INSERT` would give it.
  A function default such as `gen_uuid_v7()` runs once per row.
- Plan for load. A build on a busy table competes with its writers.
- A read through an index checks the fetched row against the entry and skips a
  stale entry. It counts in `camus.index_read.stale_entries`. A covering read has
  no row to check, so it trusts the entry.

### Background purges

- An autocommit `DROP INDEX` waits for live nodes to remove the index from their
  schema. Then a background job deletes its entries. The index name is free as
  soon as the drop succeeds.
- `DROP TABLE ... FORCE` and `DROP TABLE` in a branch remove the table from the
  schema and free its name. Rows and index entries are purged in the background.
- A restart or a schema leader change does not stop a purge. It resumes.
- `DROP DATABASE ... FORCE` waits for its purge to finish.
- `keyspace_purge_batch_size` (default `512` keys, per node) sets the purge
  batch for dropped databases, tables, and indexes.

### The DDL gate

- Each database serializes its schema proposals. Each proposal is short.
- A staged change holds its table for the whole job: `CREATE INDEX`,
  `ADD COLUMN` with a fill, a foreign key validation, and a `CHECK` or
  `SET NOT NULL` validation. The gate is released during the row pass, in
  standalone and cluster mode.
- DDL on another table, `CREATE TABLE` included, runs at once.
- DDL on the same table waits, then runs.
- In a cluster, a backfill or a validation can fail with `CADB0504` when an earlier
  writer did not settle its commit. The error names the nodes that hold those
  commits. Retry after they settle. In an explicit transaction, retry from `BEGIN`.
- An autocommit `ADD FOREIGN KEY` fails with `CADB0099` in that case. The constraint
  is enforced while the job waits to validate it. Let the job resume before you
  change the constraint again.
- `DROP DATABASE` waits for every staged change. Create a branch only after
  the source's staged changes finish (`CADB0400` otherwise).
- With transactional DDL on, autocommit schema statements share the database's
  DDL lock on a node. They wait while a transaction that changed the schema holds it. See
  [Locks, limits, and retries](#locks-limits-and-retries).

### Failure and handover

- A failed `ADD COLUMN` or `ADD CONSTRAINT` leaves no element and no constraint.
  The same statement can run again.
- A job is resumed by the first of three triggers: the node becomes schema
  leader, the database opens on a node that leads, or the leader's sweep finds
  it. A failed attempt backs off, doubling from 5 s up to 2 minutes.
- After 8 failed attempts the job is abandoned and logged. The element stays in
  its current state. Drop it by hand before you create it again.
- If the schema leader moves, the old leader stops at its next batch. The
  statement answers from what the new leader did:

  | New leader's result | Statement result |
  | --- | --- |
  | Published the element | Success. Do not rerun it. |
  | Took the element back | Fails with the recorded error. It can run again. |
  | Still driving after ten minutes | Fails with an error that says so. Check the schema before you rerun. |

### Convergence, slow nodes, and the schema lease

- The leader first waits for every live node to apply a stage.
- After a bounded delay, a majority is enough to continue.
- A node needs a valid schema lease to serve statements on a database. The
  leader can skip an unreachable node after that node's lease expires. The lease
  lasts half of `schema_ack_live_node_lease_ms`. With the default of `30000`, this
  can add up to 15 seconds to a schema change. `-1` turns off lease-based
  skipping: the leader waits for all the configured nodes.
- A node that cannot renew its lease, or is more than one schema version
  behind, can return `CADB0503 SchemaCatchingUp` for reads and writes on that
  database. Retry later or on another node.
- The commit of a write transaction fails with `CADB0502` when the node's lease is
  not valid at commit, or ran out after the first write. Retry it from `BEGIN`.
- A node that missed a change reloads the schema when a database opens, before
  it returns `CADB0011`, and in a periodic freshness check.

Related settings (see https://camusdb.github.io/docs/settings-reference):

| Key | Default | Meaning |
| --- | --- | --- |
| `schema_ack_wait_timeout_ms` | `30000` | How long a DDL statement waits for the live nodes to acknowledge. Restart, per node. |
| `schema_ack_live_node_lease_ms` | `30000` | How long after its last contact a node counts as live. The schema lease of a node lasts half of it. `-1` waits for all configured nodes. Restart, per node. |
| `schema_freshness_check_interval_ms` | `10000` | Cluster check that reloads a stale in-memory schema. `0` or below turns it off. |
| `coordinator_job_sweep_interval_ms` | `10000` | Leader sweep that finishes an interrupted staged change, in standalone and cluster mode. `0` or below turns it off. |
| `transactional_ddl_enabled` | `true` | Schema changes in an explicit transaction commit and roll back with it. Runtime, cluster-wide. |
| `transactional_ddl_resolve_after_ms` | `30000` | Age at which the schema leader can resolve a pending schema change after an interrupted commit. Runtime, per node. |

## Transactional DDL

`transactional_ddl_enabled` is `true` by default. Check the value a node uses
with `SHOW VARIABLES LIKE 'transactional_ddl_enabled';`. With it on:

- Supported schema changes and the data migration in `BEGIN ... COMMIT` commit
  together. `ROLLBACK` discards both.
- Later statements in the transaction see the new schema at once.
- Some changes to existing tables enforce new constraints before `COMMIT`.

```sql
BEGIN;
CREATE TABLE order_statuses (code STRING PRIMARY KEY, label STRING);
INSERT INTO order_statuses (code, label) VALUES ('pending', 'Pending');
COMMIT;
```

`camus-cli` accepts `BEGIN` and `COMMIT`, also in a `-f` script. `-f` stops at
the first failed statement and exits with status `1`. The SQL endpoints of the
HTTP API refuse `BEGIN` (`CADB0407`). In code, use the driver's transaction
methods or the HTTP API's transaction endpoints.

### What runs in the transaction

| Objects | Supported statements |
| --- | --- |
| Tables | Create, drop, and rename. `CREATE TABLE ... AS SELECT` includes its rows. |
| Columns, indexes, constraints | Add and drop. Rename columns and indexes. Set and drop `NOT NULL`. |
| Storage settings | `ALTER TABLE ... SET` and `RESET`, and `ALTER COLUMN ... SET STORAGE`. |
| Views | Create, replace, drop, and `ALTER VIEW` (name or owner). |
| Materialized views | Drop and rename. |
| Sequences | Create and drop. `ALTER SEQUENCE` renames and option changes. |
| Functions, triggers, extensions | Create and drop. Replace a function, change its owner, update an extension. |
| Comments | `COMMENT ON` objects. `COMMENT ON DATABASE` commits separately. |

Run these in autocommit. In an explicit transaction they fail with `CADB0538`:

- `TRUNCATE`
- `ALTER TABLE ... REWRITE STORAGE`
- `ALTER SEQUENCE ... RESTART`
- `CREATE MATERIALIZED VIEW`
- `REFRESH MATERIALIZED VIEW`
- `CREATE TABLE ... RELINK`
- `DROP MATERIALIZED VIEW`, when an interrupted refresh left storage to clean up

`TRUNCATE`, `REWRITE STORAGE`, and `ALTER SEQUENCE ... RESTART` need autocommit
at either setting. Server and database statements, such as `CREATE DATABASE`
and `GRANT`, always commit on their own.

### Changes that scan existing rows

- On a table created in the same transaction, a scanning change can run after
  writes to it. It reads the transaction's own rows.
- On a table committed before the transaction, run `CREATE INDEX`, a column
  fill, `ADD CONSTRAINT ... CHECK` or `FOREIGN KEY`, and `SET NOT NULL` before
  any other schema change or row write on that table. Run an index build or a
  column fill also before reads that take row locks, such as
  `SELECT ... FOR UPDATE` or locking reads at Serializable. Otherwise the
  statement fails with `CADB0538`.
- A nullable column with no default needs no fill.
- The online build or fill starts during the statement. Concurrent writes
  maintain the new index or column before it is readable. New `CHECK`,
  `NOT NULL`, and foreign key rules apply to concurrent writes as soon as
  enforcement begins. `COMMIT` keeps the change, and `ROLLBACK` removes it.
- For a foreign key on a committed table, the referenced table must already
  exist. Add the key before you change the referenced table's schema or rows.
  If the key needs a new backing index, the row lock rule applies to the
  referencing table.

### Locks, limits, and retries

- A transaction can change the schema of one database only. A schema change
  in a second database fails with `CADB0538`.
- The first schema change takes the database's DDL lock until the transaction
  ends. Other schema changes in that database wait, also in autocommit. Waiters
  get the lock in arrival order across the cluster. After 30 seconds a waiter
  fails with `CADB0504`. Writes do not wait for this lock.
- Autocommit DDL statements that run at the same time on a node hold this lock
  together. The first schema change of a transaction waits until they finish, and
  can fail with `CADB0504` after 30 seconds.
- At commit, queries that open the changed tables wait for the new schema. A
  concurrent write planned against the old schema can fail with `CADB0502`.
  If another schema change commits while the transaction is open, its `COMMIT`
  fails with `CADB0502`. Retry from `BEGIN`.
- If `COMMIT` returns `CADB0509`, send `COMMIT` again on the same transaction.
  The rows can already be committed while the schema change waits for
  confirmation. Do not run the work again.
- The transaction obeys the transaction limits: the mutation limit (CTAS rows
  included), the 5-minute idle timeout, and the one-hour Serializable
  lifetime. Keep large data moves in separate batches.
- A failed statement aborts the transaction. Roll back after any error. In the
  current release, a parse error (`CADB0406`) does not abort it by itself.
- `nextval` and `setval` change counters at once, and a rollback leaves them.
  `ALTER SEQUENCE` on an existing sequence changes its counter during commit.

To make DDL in an explicit transaction commit on its own, set
`transactional_ddl_enabled` to `false`. Its changes then survive a later
`ROLLBACK`. The setting is cluster-wide. Ask the user first.

### CREATE TABLE ... AS SELECT

- In an explicit transaction with transactional DDL on, the table and its rows
  publish together. A rollback discards both.
- In autocommit, the table is published before the rows load. Other sessions
  can see an empty table until the rows commit. If the load fails, or the
  server finds that the transaction did not commit, it tries to drop the table.
  A crash or a cleanup failure can leave an empty table. Check the server log
  before you retry.
- If the commit outcome is unknown, the table stays. Check whether the rows
  committed before you replay the copy.
- With transactional DDL off, an explicit transaction also publishes the table
  separately. A rollback after a successful load keeps the empty table.
- The source can be a plain view, also `WITH NO DATA`. A scalar subquery
  column keeps its declared type, even when it has no row.
- CTAS cannot store an `INTERVAL` projection. Cast it to `STRING`.

### Long autocommit DDL

- An autocommit schema statement whose work commits separately, such as
  `CREATE INDEX` or `DROP TABLE`, can finish after the one-hour Serializable
  lifetime. The CTAS row load still obeys that limit.
- `statement_timeout_ms` covers the query load of CTAS. Commits and schema
  work, such as an index backfill, can run past it.

## Statement catalog

### Tables

```sql
CREATE TABLE IF NOT EXISTS robots (
  id OID PRIMARY KEY NOT NULL DEFAULT (gen_id()),
  name STRING NOT NULL
);
ALTER TABLE robots RENAME TO machines;
DROP TABLE robots;              -- recoverable orphan
DROP TABLE IF EXISTS robots;
DROP TABLE robots FORCE;        -- permanent, no orphan, purged in the background
```

A rename to an existing name fails with `CADB0013`. A rename of a missing
table fails with `CADB0011`.

### Columns

```sql
ALTER TABLE robots ADD COLUMN model STRING NULL;
ALTER TABLE robots ADD COLUMN notes STRING NULL COMMENT 'Operator notes';
ALTER TABLE robots DROP COLUMN model;
ALTER TABLE machines RENAME COLUMN name TO display_name;
ALTER TABLE employees ALTER COLUMN name SET NOT NULL;
ALTER TABLE employees ALTER COLUMN name DROP NOT NULL;
ALTER TABLE docs ALTER COLUMN image SET STORAGE PLAIN;
ALTER TABLE docs REWRITE STORAGE;
```

- `ADD COLUMN ... NOT NULL` on a table with rows needs a non-NULL default
  (constant, function, or sequence). Otherwise it fails with `CADB0301
  NotNullViolation`. The error text suggests the alternative: add the column
  without `NOT NULL`, fill it, then `SET NOT NULL`.
- `SET NOT NULL` scans existing rows first. The rule is enforced on new writes
  before the scan starts.
- `SET NOT NULL` names its constraint `{table}_{column}_not_null`. You cannot
  choose the name.
- You cannot `DROP NOT NULL` on a primary-key column.
- `SET STORAGE` affects future writes only. `REWRITE STORAGE` converts existing
  rows, in batches of `large_value_rewrite_batch_rows` (default `200`, at most
  half of `max_mutations_per_transaction`). It needs autocommit.
- A rename to an existing column name fails with `DuplicateColumn`
  (`CADB0403`). A rename of a missing column fails with `UnknownColumn`
  (`CADB0404`).
- `RENAME COLUMN` also rewrites each `CHECK` constraint that uses the column.
  The constraint keeps its name and uses the new column name.
- `DROP COLUMN` of a column that a `CHECK` constraint uses fails with
  `CADB0530`, and the error names the constraint. Drop the constraint first.
- `DROP COLUMN` and `RENAME COLUMN` fail with `CADB0530` when a trigger names
  the column in its C# body, or maps it as a typed row. The check also counts
  a local variable or a string with the column's name. Drop or rewrite the
  trigger first, then run the change.
- `INTERVAL` is not a column type. Store interval text in a `STRING` column.

### Defaults

```sql
ALTER TABLE events ADD COLUMN priority INT64 DEFAULT (1 + 2);
ALTER TABLE events ADD COLUMN event_id UUID NOT NULL DEFAULT (gen_uuid_v7());
ALTER TABLE events ADD COLUMN seen_at DATETIME DEFAULT CURRENT_TIMESTAMP;
```

- A default is an expression in parentheses. One function call, such as
  `DEFAULT now()` or `DEFAULT nextval('s')`, needs no outer parentheses. A constant
  does. `CREATE TABLE` and `ADD COLUMN`
  evaluate a deterministic expression once and store the value.
  `SHOW CREATE TABLE` shows the stored value, such as `DEFAULT(3)`.
- A zero-argument volatile function, such as `gen_id()` or `now()`, and
  `nextval('sequence_name')` are evaluated for each row.
- A volatile default must be one zero-argument call or one `nextval('name')`.
  `DEFAULT (random() * 10)` fails with `CADB0400`.
- A default cannot reference a column or a parameter, or contain a subquery,
  an aggregate, a window function, or a session function such as
  `current_user()`.
- The default must have the column's type or convert to it like an inserted
  value. Otherwise the column definition fails with `CADB0400`.

### Primary keys

```sql
ALTER TABLE robots ADD PRIMARY KEY (id);
ALTER TABLE robots DROP PRIMARY KEY;
```

Primary-key columns are always `NOT NULL`. `ADD PRIMARY KEY` on a table that
has one fails with `CADB0400`.

### Indexes

```sql
CREATE INDEX robots_year_idx ON robots (year DESC);
CREATE UNIQUE INDEX robots_name_idx ON robots (name);
CREATE INDEX robots_kind_idx ON robots (kind) INCLUDE (name, year);
ALTER TABLE robots ADD INDEX robots_kind_year_idx (kind, year DESC);
ALTER TABLE robots ADD UNIQUE INDEX robots_code_year_uq (code, year);
ALTER TABLE robots DROP INDEX IF EXISTS robots_kind_year_idx;
DROP INDEX robots_kind_idx ON robots;
DROP INDEX IF EXISTS robots.robots_year_idx;
CREATE INDEX events_payload_gin ON events USING GIN (payload);
ALTER TABLE robots RENAME INDEX robots_name_idx TO robots_display_name_idx;
```

- Descending order works for fixed-width types, such as `INT64`, `DATETIME`,
  and `UUID`. A descending `STRING` or `BYTES` column fails with `CADB0400`.
- An `ARRAY(T)` column cannot be an index key.
- Key column names ignore case. Naming the same column twice, as in
  `(year, YEAR)`, fails with `CADB0400`, also in `CREATE TABLE` keys. Use
  `INCLUDE` for non-key columns.
- A bare `DROP INDEX name` fails with `CADB0400`. Use `DROP INDEX name ON t`,
  `DROP INDEX t.name`, or `ALTER TABLE t DROP INDEX name`. If the table name
  has a dot, use the `ON` form. For a primary key, use `DROP PRIMARY KEY`.
- `IF EXISTS` hides a missing table or index only. It does not hide a refusal
  from a foreign key (`CADB0530`). A no-op changes no schema version.
- In autocommit, `DROP INDEX` waits for live nodes to remove the index, then
  purges its entries in the background. In a transaction, it follows the
  transactional DDL rules.
- `CREATE INDEX` and `DROP INDEX` need the `INDEX` privilege. A rename needs
  `ALTER`.
- A `JSONB` column takes a GIN index only. It has one column, no `INCLUDE`, and
  no `DESC`. An ordered index on `JSONB` fails with `CADB0400`.
- One index spans at most 32 columns (key plus `INCLUDE`). The `INCLUDE` payload
  is limited to 4 KiB per entry. Settings: `max_index_columns`,
  `max_index_include_tuple_bytes`.
- To change an `INCLUDE` list, drop the index and create it again.
- An index rename of a missing index, or to an existing name, fails with
  `CADB0400`.
- Before a `UNIQUE` index on existing data, look for duplicates:

  ```sql
  SELECT code, year, COUNT(*) FROM robots GROUP BY code, year HAVING COUNT(*) > 1;
  ```

### Expression indexes

```sql
CREATE UNIQUE INDEX users_lower_email ON users ((lower(email)));
CREATE INDEX users_lower_email_idx ON users (lower(email));
```

- Wrap each expression in parentheses. A function call can also be a key part
  directly. Expressions also work in `ALTER TABLE ... ADD INDEX` and in inline
  `KEY` or `UNIQUE KEY` definitions.
- The expression must read only the indexed row, return a type with an ordered
  key encoding, and call immutable built-ins only. A clock function, a
  subquery, or a time-zone argument fails with `CADB0423`.
- Primary keys, GIN keys, and `INCLUDE` lists take column names only.
- The query must use the same expression. `EXPLAIN` shows `expressions=[...]`.
- A unique expression index allows several `NULL` results.
- `SHOW INDEXES` returns the SQL key list in its `Key` column. Use it to rebuild
  an index, because expressions can contain commas.
- Drop an affected index before you drop a column that its expression reads.
- In a rolling upgrade, create an expression index only after every node
  supports it. An older node cannot write to it.

### Constraints

```sql
ALTER TABLE products ADD CONSTRAINT positive_price CHECK (price > 0);
ALTER TABLE products DROP CONSTRAINT positive_price;
ALTER TABLE weather ADD CONSTRAINT weather_city_fk
  FOREIGN KEY (city) REFERENCES cities (name);
ALTER TABLE weather DROP CONSTRAINT weather_city_fk;
```

- `ADD CONSTRAINT ... CHECK` scans existing rows and fails on a violation
  (`CADB0303`). The new check applies to concurrent writes during the scan.
- `ADD CONSTRAINT ... FOREIGN KEY` validates existing rows. It needs `SELECT` on
  the parent. While it runs, a branch of the database cannot be created.
  Quiesce child writers, or run an orphan check afterwards:

  ```sql
  SELECT id FROM weather
  WHERE city IS NOT NULL AND city NOT IN (SELECT name FROM cities);
  ```

  Use `NOT EXISTS` instead of `NOT IN` when the inner column can hold `NULL`.

### Table settings

```sql
ALTER TABLE application_logs SET (sql_stats_automatic_collection_enabled = false);
ALTER TABLE sessions SET (ttl_expiration_expression = 'expires_at', ttl_job_cron = '@hourly');
ALTER TABLE sessions RESET (ttl);
```

An unknown setting name fails with `CADB0400`.

## Changes blocked by dependent objects

All refused changes fail with `CADB0530 DependentObjectsExist`.

| Operation | Result |
| --- | --- |
| `DROP TABLE` of a referenced parent | Refused. Drop the child or the constraint first. |
| `DROP TABLE` of a child, or of a table that references only itself | Accepted. Its foreign keys go with it. |
| `TRUNCATE` of a referenced parent | Refused. |
| `TRUNCATE` of a child | Accepted. |
| `DROP COLUMN` of a referencing or referenced column | Refused. |
| `DROP COLUMN` of a column that a `CHECK` uses | Refused. The error names the constraint. |
| `DROP INDEX` of the referenced or backing index | Refused. |
| `RENAME` of a table, column, or index | Accepted. Constraints track ids. |
| `CREATE TABLE ... AS SELECT` | The new table gets no foreign keys. |
| `CREATE TABLE ... RELINK TO` of a child | Comes back without foreign keys. |

Dependent views also raise `CADB0530`. You also cannot drop a column that an
index uses as a key, `INCLUDE`, or expression column. A trigger that names a
column blocks both its drop and its rename.

## Patterns for common migrations

### Add a required column

```sql
-- Option A: one statement; backfill is internal and unlimited.
ALTER TABLE orders ADD COLUMN currency STRING NOT NULL DEFAULT ('USD');

-- Option B: computed values.
ALTER TABLE orders ADD COLUMN region STRING NULL;
UPDATE orders SET region = "eu" WHERE region IS NULL AND country = "ES" LIMIT 5000;
-- repeat each batch until 0 rows, for every value, then:
ALTER TABLE orders ALTER COLUMN region SET NOT NULL;
```

Write a constant default in parentheses. A typed literal default also needs them:
`DEFAULT (DATE '2026-03-15')`. Run Option B in autocommit batches, or in a
transaction that stays under the mutation limit.

### Fill a column from another table

Use `UPDATE ... FROM`. Only the target table changes.

```sql
ALTER TABLE orders ADD COLUMN region STRING NULL;

UPDATE orders AS o
SET region = c.region
FROM customers AS c
WHERE c.id = o.customer_id AND o.region IS NULL AND c.country = "ES";
-- repeat with the next slice until every slice affects 0 rows
```

- The joined form takes no `LIMIT`, and neither does an `UPDATE` or `DELETE`
  whose target has an alias. Slice it with a `WHERE` range so each run stays
  under the mutation limit. `o.region IS NULL` skips rows already done.
- The source can be a table, a view, a join, or an inline `VALUES` list, such
  as `FROM (VALUES (1, 'eu'), (2, 'us')) AS v (id, region)`.
- The target cannot be a view (`CADB0533`).
- `WHERE` is mandatory. A bare column that both tables share is ambiguous
  (`CADB0400`). Qualify it with the alias.
- A target row that matches several source rows fails the whole `UPDATE` with
  `CADB0400` before it writes. Aggregate the source first, for example in a
  derived table with `GROUP BY`.
- You cannot assign a primary-key column in this form.
- Under Serializable, the match takes exclusive range locks on the target and
  the source. The write takes exclusive row locks on the target.
- After the lock, CamusDB rechecks each `AND` term that reads a target column
  and has no subquery. A row that a concurrent write changed is skipped and
  not counted.
- `RETURNING` takes target columns and expressions only. A bare `RETURNING *`
  is refused.
- The statement needs `UPDATE` (or `DELETE`) on the target, and `SELECT` on
  every table it reads, the target included.

`DELETE ... USING` follows the same rules. A target row that matches several
source rows is deleted once.

```sql
DELETE FROM orders AS o
USING customers AS c
WHERE c.id = o.customer_id AND c.closed = true AND o.created_at < "2025-01-01";
```

### Change a column type

`ALTER COLUMN ... TYPE` works only in a schema edition, where the old and the new
application run at the same time. See
[editions-and-aliases.md](editions-and-aliases.md). Without an edition, use expand
and contract:

1. `ADD COLUMN new_col <type> NULL`.
2. Backfill in batches under the mutation limit.
3. Deploy readers and writers that use `new_col`.
4. Copy any values written since step 2.
5. Confirm with the user, then `DROP COLUMN old_col`. This is irreversible.
   Drop any `CHECK` or index on `old_col` first.
6. Optionally `RENAME COLUMN new_col TO old_col`.

### Replace an index

Create the new index first, verify the plan with `EXPLAIN`, then drop the old
index. Never drop first on a live table.

### Rebuild a float index after an upgrade

An index built before the current float rules holds old keys for `-0` and `NaN`.
If the float column holds either value, rebuild the index with `DROP INDEX` and
`CREATE INDEX`. An index on a column that holds neither needs no rebuild.

### Rename a column without downtime

A plain `RENAME COLUMN` breaks each application instance that still uses the old
name. To run the old and the new application at the same time, put the rename in a
schema edition. See [editions-and-aliases.md](editions-and-aliases.md).

## Copy locks

`INSERT ... SELECT` and the CTAS row load lock the key range that the source
scan read until the transaction ends. The effect depends on the isolation level
and the locking mode:

- Serializable holds an exclusive range lock on the scanned range until commit.
  Under key-range sharding, this lock applies at every isolation level.
- Read Committed with pessimistic locking takes no lock.
- Optimistic locking makes every visited row a commit dependency. A bulk copy
  from a table under sustained writes then does not commit (`CADB0502`).

A source with `AS OF SYSTEM TIME` takes no lock and no dependency. Otherwise run
the copy pessimistically, or copy small slices.

## Error codes for DDL

| Code | Name | Meaning and action |
| --- | --- | --- |
| `CADB0011` | `TableDoesntExist` | Table missing. In a cluster CamusDB reloads a stale schema before returning it. |
| `CADB0013` | `TableAlreadyExists` | Name taken by a table. |
| `CADB0099` | `InvalidInternalOperation` | A schema proposal timed out or failed, and the entry may still commit: read the schema before you rerun. Also an autocommit `ADD FOREIGN KEY` that waits for an earlier writer to settle: let its job resume. Also returned for function, trigger, or extension DDL on a node that is not the schema leader. |
| `CADB0301` | `NotNullViolation` | `NULL` in a `NOT NULL` column, including `ADD COLUMN ... NOT NULL` without default and `SET NOT NULL` over existing `NULL`s. |
| `CADB0303` | `CheckConstraintViolation` | A row violates a `CHECK`, including during `ADD CONSTRAINT`. |
| `CADB0400` | `InvalidInput` | Invalid DDL shape, invalid default, repeated index key column, invalid index rename, bare `DROP INDEX name`, invalid CTAS projection, branch precondition failure. |
| `CADB0403` | `DuplicateColumn` | Column name used twice, or a rename to an existing name. |
| `CADB0404` | `UnknownColumn` | Column not present or not visible yet. |
| `CADB0408` | `SchemaLimitExceeded` | Name too long, or too many columns, indexes, or tables. |
| `CADB0415` | `InvalidForeignKeyDefinition` | Bad foreign-key target. |
| `CADB0416` | `ForeignKeyCycle` | Foreign keys would form a cycle across tables. |
| `CADB0423` | `InvalidIndexExpression` | The expression cannot be an ordered index key. |
| `CADB0502` | `TransactionConflict` | Another session changed a table or a view that the transaction uses, another schema change committed during a DDL transaction, or the schema lease was not valid from the first write to the commit. Retry from `BEGIN`. |
| `CADB0503` | `SchemaCatchingUp` | This node lags the schema head or cannot renew its schema lease. Retry later or elsewhere. |
| `CADB0504` | `TransactionMustRetry` | The schema leader moved during the proposal, a wait for the DDL lock passed 30 seconds, or an earlier writer did not settle its commit. Nothing was committed. Rerun the statement or the transaction. |
| `CADB0509` | `TransactionFinalizeUnresolved` | `COMMIT` has no final answer yet. Send `COMMIT` again on the same transaction. Do not rerun the work. For an autocommit DDL statement, inspect the schema before you retry. |
| `CADB0530` | `DependentObjectsExist` | A view, foreign key, `CHECK` constraint, or trigger depends on the target. |
| `CADB0534` | `ConcurrentSchemaChange` | The definition changed underneath. Nothing applied. Retry against the current definition. |
| `CADB0538` | `StatementNotAllowedInTransaction` | A statement that needs autocommit ran in `BEGIN`, a schema change touched a second database, or a scanning change ran after other changes to its table. Also a row write or an unsupported change in an edition block. |
| `CADB0853` to `CADB0859` | Schema editions | See [editions-and-aliases.md](editions-and-aliases.md#error-codes). `CADB0856` `NodeBuildTooOld` also covers `GRANT EXECUTE` for `PUBLIC` and the DDL of inline procedures. |
