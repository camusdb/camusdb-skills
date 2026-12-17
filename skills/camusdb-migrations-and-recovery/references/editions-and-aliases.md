# Schema editions and database aliases

Sources: https://camusdb.github.io/docs/schema-editions,
https://camusdb.github.io/docs/database-aliases,
https://camusdb.github.io/docs/databases,
https://camusdb.github.io/docs/settings-reference,
https://camusdb.github.io/docs/error-codes

A **schema edition** gives each application version its own names and column types
over one database. Use it when a rename, a drop, or a type change would break
application instances that still run the old version.

A **database alias** keeps the old name of a renamed database in use. Use it while
clients move to the new name.

## Contents

- Choose a method
- Run an edition migration
- Connect to an edition
- Changes that an edition supports
- What the block refuses
- Complete or roll back
- Deadlines
- Privileges
- Database aliases
- Error codes

## Choose a method

| Situation | Method |
| --- | --- |
| Only new nullable columns, tables, or indexes | Ordinary online DDL. The old application does not see a break. |
| A rename, a drop, a type change, or a new `NOT NULL`, with old and new application versions at the same time | A schema edition |
| A rename of the database itself | `RENAME TO ... WITH (ALIAS = true)` |
| A test of the migration | A branch first. Then the edition on the real database. |

## Run an edition migration

Connect to `shop`. Put `BEGIN EDITION` before any other schema statement of the
transaction.

```sql
BEGIN;
BEGIN EDITION 'v2';
ALTER TABLE orders RENAME COLUMN note TO delivery_note;
COMMIT;
```

1. Check that `transactional_ddl_enabled` is on (the default).
2. In a cluster, check that every node is up and runs a build with editions. All
   nodes must answer at `BEGIN EDITION` and again at `COMMIT`. Otherwise the
   statement fails with `CADB0856`.
3. Run the block. The statements that fill a column do the backfill before they
   return. Put a backfill before a rename or a drop on the same table.
4. Deploy the new application with the database name `shop@v2`.
5. Watch the old clients with `SHOW EDITIONS`.
6. Stop the old application. Then complete the edition.

A database starts at the edition `base`. It can have one migration in progress.
Edition names ignore case. A name that was already used fails with `CADB0854`.

Over the HTTP API, start and commit the transaction through the transaction
endpoints. Send the edition statements to the DDL endpoint with the transaction ids.

## Connect to an edition

Write `database@edition` in each place where the client sends the database name.
This covers HTTP, gRPC, and typed row requests.

| Database name | What the client sees during the migration |
| --- | --- |
| `shop@base` | The previous edition: `orders.note`. |
| `shop@v2` | The new edition: `orders.delivery_note`. |
| `shop` | Names resolve in the previous edition first, then in the new edition. Writes follow the rules of the previous edition. |

- To write as the new application, use `shop@v2`. A request that sends only `shop`
  can find an object that exists only in the new edition, but its writes still
  follow the previous edition's rules.
- A transaction selects its edition on its first statement. A later switch fails
  with `CADB0400`.
- Schema statements always target the newest catalog.
- SQL in a trigger or a procedure uses the edition of the calling transaction.
- During the migration, requests for the previous edition, and requests with no
  edition, bypass the query result cache. Plan for more load.
- A query that crosses the commit of the block keeps its edition. An open cursor
  that returned a row keeps its edition until it ends.
- A statement can fail with `CADB0504` during the change. Retry it. For an explicit
  transaction, retry from `BEGIN`.

## Changes that an edition supports

| Change | During the migration |
| --- | --- |
| Create a table, a view, or a sequence | Visible in the new edition. |
| Rename a table, view, materialized view, sequence, column, or index | Each edition uses its own name. |
| Drop a table, view, materialized view, sequence, or column | Still visible in the previous edition until completion. |
| `ADD COLUMN c T USING (expr)` | `expr` fills existing rows. A write from the previous edition computes the new value. |
| `DROP COLUMN c DOWN USING (expr)` | A write from the new edition computes the value for the previous edition. |
| `ALTER COLUMN c TYPE T USING (up) DOWN USING (down)` | The two expressions convert writes in each direction. |
| `ALTER COLUMN c SET NOT NULL USING (up) [DOWN USING (down)]` | The new edition requires a value. |

```sql
BEGIN;
BEGIN EDITION 'v3' WITH (DEADLINE = '2 days');
ALTER TABLE orders ALTER COLUMN total TYPE NUMERIC
  USING (CAST(total AS NUMERIC)) DOWN USING (CAST(total AS FLOAT64));
COMMIT;
```

- An expression reads the same row only. It follows the rules of an expression
  index: immutable built-ins, no subquery, no clock function.
- A type change stores both values until completion or rollback. It can build a
  second copy of the affected indexes. Check the free disk space first.
- A type change is refused for some dependencies. Examples are a primary key, a
  foreign key, and a materialized view that reads the column.
- Rename an index with `ALTER TABLE t RENAME INDEX old TO new`.

## What the block refuses

- Reads are allowed in the block. Row writes fail with `CADB0538`.
- Other changes to a shared object, such as `CREATE INDEX` or `ADD CONSTRAINT`, fail
  with `CADB0538`. Run them before or after the migration.
- A concurrent write can store a row for which a `USING` expression has no value.
  The write succeeds, and the block's `COMMIT` fails with `CADB0857`. Correct the
  data, and run the block again.
- An open transaction that wrote a changed table can fail with `CADB0502`. Retry it
  from `BEGIN`.

## Complete or roll back

```sql
SHOW EDITIONS;
SHOW EDITION 'v2';
ALTER DATABASE shop COMPLETE EDITION 'v2';
```

`SHOW EDITIONS` shows the state of each edition and the request counts of all nodes.
`SHOW EDITION` lists the changes of the live migration.

Before you complete, read two columns:

- `requests` on the previous edition. These clients still use `shop@base`.
- `unnamed_requests` on the new edition. These clients send only `shop`.

Completion makes `v2` the current edition. It removes the columns and objects that
only the previous edition used, so it is destructive. **Ask the user first.** After
it, clients can send `shop` or `shop@v2`. The retired edition fails with `CADB0853`.

- Completion fails with `CADB0859` when a client used the previous edition, or sent
  no edition, in the last 60 seconds (`edition_recent_use_ms`). An unreachable node
  also blocks it.
- `ALTER DATABASE shop COMPLETE EDITION 'v2' FORCE` skips the recent-use checks. Use
  it only when the user agrees that the old clients can fail.

To withdraw the new application, roll back before completion starts:

```sql
ALTER DATABASE shop ROLLBACK EDITION 'v2';
```

- Rollback restores the previous schema. Writes to shared tables stay, also the
  values that `DOWN USING` converted.
- Rollback drops the columns and the tables that the migration added. **Their data
  is lost. Ask the user first.**
- If completion or rollback is interrupted, run the same statement again. Read
  `last_error` in `SHOW EDITIONS` for the cause.

## Deadlines

```sql
BEGIN EDITION 'v2' WITH (DEADLINE = '2 days');
ALTER DATABASE shop ALTER EDITION 'v2' SET (DEADLINE = '6 hours');
ALTER DATABASE shop ALTER EDITION 'v2' SET (DEADLINE = 'none');
```

- The duration counts from `BEGIN EDITION`. By default it is 1 minute to 30 days.
- After the deadline, the previous edition and requests with no edition fail with
  `CADB0858`. The new edition works. The migration stays active: you must still
  complete it or roll it back.
- `ALTER EDITION ... SET (DEADLINE = ...)` opens the previous edition again and
  starts a new countdown. `'none'` removes the deadline.
- The schema leader checks only the databases that it opened. Enforcement can be
  late.

## Privileges

With authentication on, grant these on `shop.*` or `*.*`. Each schema statement in
the block also needs its usual privilege.

| Statement | Privilege |
| --- | --- |
| `BEGIN EDITION`, `ALTER EDITION ... SET` | `ALTER` |
| `COMPLETE EDITION`, `ROLLBACK EDITION` | `ALTER` and `DROP` |
| `SHOW EDITIONS`, `SHOW EDITION` | `SELECT` |

## Database aliases

```sql
ALTER DATABASE app RENAME TO app_prod WITH (ALIAS = true, DEADLINE = '7 days');
RENAME DATABASE app TO app_prod WITH (ALIAS = true);
SHOW DATABASE ALIASES;
ALTER DATABASE app_prod DROP ALIAS app;
```

1. Rename the database with `ALIAS = true`, as a superuser.
2. Change the connection string of each service to the new name.
3. Remove the alias with `DROP ALIAS`, or let the deadline remove it.

- Reads and writes work through the alias. Both names use the same grants. An alias
  also takes an edition: `app@v2`.
- Without `DEADLINE`, the alias stays until you remove it. `DEADLINE` needs
  `ALIAS = true`.
- `SHOW DATABASE ALIASES` has the columns `alias`, `database`, `created_at` (UTC), and
  `deadline` (or `never`). It lists only the databases that you can access.
- Use the current name, not the alias, to rename or drop the database and in
  `DROP ALIAS`. `DROP ALIAS` needs a superuser. A drop of the database removes its
  aliases.
- An alias reserves its name. A create, a branch, a relink, or a rename to that name
  fails with `CADB0012`. `CREATE DATABASE IF NOT EXISTS app` finds the renamed
  database and creates nothing.
- A database has at most eight aliases. A rename that adds a ninth fails with
  `CADB0408`.
- A rename back to an alias removes that alias. A rename that changes only the case
  creates no alias.
- A background pass removes expired aliases, every 10 seconds by default
  (`database_alias_check_interval_ms`). `0` turns the pass off. For an exact time,
  use `DROP ALIAS`.

## Error codes

| Code | Name | Meaning and action |
| --- | --- | --- |
| `CADB0012` | `DatabaseAlreadyExists` | An alias holds the name. Drop the alias or use another name. |
| `CADB0400` | `InvalidInput` | A transaction tried to change its edition. Use one edition for each transaction. |
| `CADB0408` | `SchemaLimitExceeded` | The rename would give the database more than eight aliases. |
| `CADB0538` | `StatementNotAllowedInTransaction` | A row write or an unsupported change in the edition block. |
| `CADB0853` | `EditionNotSelectable` | The request names a retired edition. Use the current edition. |
| `CADB0854` | `EditionAlreadyExists` | The edition name was already used. Choose a new name. |
| `CADB0856` | `NodeBuildTooOld` | A node does not answer, or its build has no support. Upgrade or start the node. |
| `CADB0857` | `ComputedColumnValueInvalid` | A `USING` value could not be computed. Correct the data and run the block again. |
| `CADB0858` | `EditionPreviousRefused` | The deadline closed the previous edition. Connect to the new edition, or set a new deadline. |
| `CADB0859` | `EditionInUse` | Recent requests used old names, or a node is unreachable. Stop the old clients first. |
