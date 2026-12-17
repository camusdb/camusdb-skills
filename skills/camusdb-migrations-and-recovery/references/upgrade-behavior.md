# Behavior changes after a server upgrade

Sources: https://camusdb.github.io/docs/data-types,
https://camusdb.github.io/docs/sql-expression-syntax,
https://camusdb.github.io/docs/check-constraints,
https://camusdb.github.io/docs/sequences,
https://camusdb.github.io/docs/views,
https://camusdb.github.io/docs/insert-select-and-ctas,
https://camusdb.github.io/docs/sql-writes,
https://camusdb.github.io/docs/sql-transactions#transactional-schema-changes,
https://camusdb.github.io/docs/sql-indexes#expression-indexes,
https://camusdb.github.io/docs/joins-and-subqueries,
https://camusdb.github.io/docs/csharp-extensions,
https://camusdb.github.io/docs/functions-datetime,
https://camusdb.github.io/docs/sql-authentication,
https://camusdb.github.io/docs/schema-editions,
https://camusdb.github.io/docs/time-travel-reads

Read this file before you upgrade a server that holds data, and when a stored
view, `CHECK`, or column acts differently after an upgrade. Rehearse the
upgrade on a branch or a restored copy, and inspect the objects below.

## Contents

- Rolling upgrades
- Schema statements in a transaction
- Integer columns
- LIKE patterns in stored objects
- Operator precedence in stored objects
- Float-to-integer casts in CHECK constraints
- Sized casts in stored objects
- New CHECK validation
- Statement checks that now fail
- Time travel past retention
- Views as copy sources and write targets
- CTE bodies in views
- Column types of correlated aggregates in views
- Expression indexes
- Date patterns
- New reserved words
- Access to routines and diagnostics

## Rolling upgrades

Keep every node on the same version when results must agree. During a rolling
upgrade, nodes with mixed versions can disagree on `LIKE` matches and on
float-to-integer rounding. A materialized view keeps its stored rows until
`REFRESH`, so it keeps old results after the upgrade. Create an expression
index only after every node supports expression indexes. An older node cannot
write to one.

Some statements need a new build on every node. Upgrade all nodes before you run
them. Otherwise they fail with `CADB0856 NodeBuildTooOld`, which names the nodes:

- `BEGIN EDITION`. It also needs an answer from every node.
- The DDL of an inline C# procedure.
- `GRANT EXECUTE` or `REVOKE EXECUTE` for `PUBLIC`.

## Schema statements in a transaction

With `transactional_ddl_enabled` on, the default, DDL inside `BEGIN ... COMMIT`
commits and rolls back with the transaction. Check the effective value with
`SHOW VARIABLES LIKE 'transactional_ddl_enabled';` after an upgrade. A
migration script that runs DDL in an explicit transaction then behaves this
way:

- A `ROLLBACK` also undoes the schema changes.
- `CREATE MATERIALIZED VIEW`, `REFRESH MATERIALIZED VIEW`,
  `CREATE TABLE ... RELINK`, `TRUNCATE`, `REWRITE STORAGE`, and
  `ALTER SEQUENCE ... RESTART` fail with `CADB0538`. Move them out of the
  transaction.
- An index build or column fill on an existing table fails with `CADB0538`
  after other changes or writes to that table in the same transaction. Put it
  first.
- The transaction holds the database's DDL lock until it ends. Other DDL waits
  and fails with `CADB0504` after 30 seconds.

If the application expects DDL in a transaction to commit on its own, set
`transactional_ddl_enabled` to `false`. Its changes then survive a later
`ROLLBACK`. Ask the user first: the setting is cluster-wide.

## Integer columns

New declarations now enforce their width:

| Declaration | Accepted range | Schema output |
| --- | --- | --- |
| `SMALLINT` | -32768 to 32767 | `SMALLINT` |
| `INT`, `INTEGER` | -2147483648 to 2147483647 | `INT` |
| `INT64`, `BIGINT` | The full signed 64-bit range | `INT64` |

- A write or cast out of the declared range fails with `CADB0420` (HTTP 400,
  gRPC `OUT_OF_RANGE`). This covers inserts, updates, upserts, row APIs,
  defaults, added-column fills, and `ARRAY(SMALLINT)` or `ARRAY(INT)` elements.
- **Existing columns keep their old range.** Before this change, `INT` and
  `SMALLINT` were unbounded `INT64` aliases. Those columns still accept any
  `INT64` value and render as `INT64`.
- Old stored views and `CHECK` bodies keep their normalized `INT64` casts.
- `CREATE TABLE ... AS SELECT` gives `INT64` integer columns, even from a
  narrower source.
- `SERIAL` and `BIGSERIAL` stay `INT64`. A sequence on a narrow column keeps its
  own bounds. A generated value out of the column range fails the write with
  `CADB0420`.

Use `BIGINT` or `INT64` in a migration when values can exceed the 32-bit range.

## LIKE patterns in stored objects

`LIKE` now follows the PostgreSQL rule: `_` matches one character, and a
backslash escapes the next pattern character. `ESCAPE` selects another escape
character. Older builds treated `_` and backslash as literals.

**Existing stored patterns take the new rules on their next evaluation.**

- A `CHECK` can now reject a value that it accepted before.
- A view can return different rows.
- A materialized view keeps its rows until `REFRESH`.

Find stored patterns with `SHOW CREATE TABLE` and `SHOW CREATE VIEW`. Escape
literal underscores and backslashes where needed:

```sql
SELECT 'a_' LIKE 'a\_';               -- true: the underscore is literal
SELECT 'a_' LIKE 'a#_' ESCAPE '#';     -- true
```

## Operator precedence in stored objects

Operators now follow the PostgreSQL precedence table. The JSONB operators share
the level of `||`, and `IS` binds less tightly than comparisons.

Stored views and `CHECK` constraints keep their earlier grouping, because their
saved SQL contains parentheses. For example, an old `a = b IS NULL` can stay
`a = (b IS NULL)`. Inspect `SHOW CREATE VIEW` and `SHOW CREATE TABLE`. Recreate
a definition if you want the new grouping.

## Float-to-integer casts in CHECK constraints

`CAST`, `::`, and `to_int64` now round a `FLOAT64` or `FLOAT32` halfway value away
from zero: `CAST(2.5 AS INT64)` is 3. Stored `CHECK` expressions use the new
rounding for later writes. Materialized views keep their values until refreshed.

## Sized casts in stored objects

A cast to `STRING(N)` returns the first `N` code points, and a cast to
`BYTES(N)` the first `N` bytes. A view or `CHECK` created by a build that
dropped the length when it saved the cast does not apply it. Recreate such a
view or constraint to apply the length.

## New CHECK validation

`CREATE TABLE` and `ADD CONSTRAINT` now refuse a non-boolean condition, an
unknown function, a wrong argument count, or a known operand-type mismatch,
before they scan rows. Loading an existing stored check does not validate it
again. A type error reached while a write evaluates an existing check still
fails with `CADB0303`.

## Statement checks that now fail

A migration script that ran on an older build can now fail before it reads a
row, even on an empty table:

- A `WHERE`, `HAVING`, or `JOIN ON` condition that is not boolean, such as
  `WHERE 1`. Use `WHERE TRUE`.
- A constant division by zero, such as `SELECT 1 / 0 WHERE FALSE`.
- A negative `LIMIT` or `OFFSET`.
- A bare `ORDER BY` name that two different output columns share.
- An unknown character outside a literal, such as a non-breaking space copied
  into the script (`CADB0406`, with line and column).
- A second statement after a semicolon in one request. Split the script into
  separate requests.
- An unquoted table or column named `using` or `lateral`. `USING` is now
  reserved, and so is `LATERAL`. Quote the name with backticks: `` `using` ``.
- A `DROP COLUMN` or `RENAME COLUMN` of a column that an inline trigger names
  in its C# body. It fails with `CADB0530`. Drop or rewrite the trigger first.
- A `DROP COLUMN` of a column that a `CHECK` constraint uses. It fails with
  `CADB0530` and names the constraint. Drop the constraint first. A
  `RENAME COLUMN` now rewrites the constraint to the new name.
- An index key that names the same column twice, as in `(year, YEAR)`. It
  fails with `CADB0400`, also in `CREATE TABLE`.
- `AS OF SYSTEM TIME` in a subquery, a CTE body, or one operand of a `UNION`.
  It fails with `CADB0409`. Put the clause once on the outer query, or wrap a
  set operation in a derived table.

Fix the script. These errors are not retryable.

## Time travel past retention

A time-travel read that needs history that retention already pruned fails with
`CADB0847 SnapshotTooOld` (HTTP 409). It does not return an empty or partial
result. Update recovery scripts that treat an empty result as "history gone".
A retry at the same timestamp fails again.

## Views as copy sources and write targets

A plain view can now be the source of `CREATE TABLE ... AS SELECT` (also with
`WITH NO DATA`), `INSERT ... SELECT`, or a materialized view body.

`INSERT`, `UPDATE`, and `DELETE` can now write through a simple view whose body
reads one table, with no grouping, `DISTINCT`, `LIMIT`, set operation, or
subquery in `WHERE`. An `UPDATE` or `DELETE` changes only the rows the view
shows. Other views, materialized views, upserts, and joined writes still refuse
the write (`CADB0525`, or `CADB0533` for upserts and joined writes).

```sql
CREATE TABLE open_copy AS SELECT id, customer FROM open_orders;
INSERT INTO archived_orders (id, customer) SELECT id, customer FROM open_orders;
```

A scalar subquery column keeps its declared type in CTAS, even when the
subquery has no row. Give it an alias:

```sql
CREATE TABLE payment_summary AS
SELECT (SELECT MAX(amount) FROM payments) AS largest_payment;
```

A plain untyped `SELECT NULL AS x` is still refused.

## CTE bodies in views

A view or a materialized view body can now hold a `WITH` query.

- The stored body expands each ordinary CTE reference into a derived table.
  `SHOW CREATE VIEW` shows those derived tables, not your `WITH` clause.
- A CTE that the body reads twice runs twice each time the view runs.
- A recursive CTE keeps `WITH RECURSIVE` inside a derived table.
  `SHOW CREATE` output parses again. `CREATE RECURSIVE VIEW` is not supported.
- A plain view can return an `INTERVAL`. A materialized view cannot store one.

Compare `SHOW CREATE VIEW` by meaning, not by text, after you rehearse such a
migration.

## Column types of correlated aggregates in views

A correlated scalar subquery with an aggregate now has the type of its result,
such as `DATETIME` for `MAX(created_at)`. A view created on an earlier release
can keep the old `STRING` type. If `CREATE OR REPLACE VIEW` then fails with
`CADB0529`, drop the view and create it again. Ask the user first, and check
for dependent views.

## Expression indexes

`CREATE INDEX ... ((lower(email)))` is new. Create one only after every node
runs a version that supports it.

An expression index created by an earlier build can hold wrong keys when its
expression mixes columns of different types under a common result type, such
as `COALESCE(i, f) / 4` with an integer `i` and a float `f`. Rebuild it with
`DROP INDEX` and `CREATE INDEX`. Use the `Key` column of `SHOW INDEXES` to get
the definition. Dump such tables with a `camus-dump` that reads that column.

## Date patterns

The PostgreSQL patterns of `to_char`, `to_timestamp`, and `to_date` have more fields
now, such as `CC`, `J`, `RM`, `W`, `SSSS`, `AD`, `TZH`, `FX`, and `TM`. An unquoted
word in a stored pattern can now print a field. Put literal words in double quotes
inside the pattern: `'"Week" IW'`. Rebuild an expression index that uses an affected
pattern. The suffixes `TH`, `th`, and `SP` fail with `CADB0400`.

## New reserved words

`CURRENT_DATE`, `CURRENT_TIME`, `CURRENT_TIMESTAMP`, `LOCALTIME`, and
`LOCALTIMESTAMP` are reserved. A bare `current_date` in an expression calls the clock
function, also when a column has that name. Use backticks, or qualify the column:
`events.current_date`.

## Access to routines and diagnostics

With authentication on:

- `MONITOR` reads all node diagnostics. It masks the literals of the SQL of other
  users. Before you upgrade, check who has `MONITOR`.
- A caller needs `EXECUTE` on a procedure that the caller does not own. Every user can
  call a function until you revoke `EXECUTE` from `PUBLIC`.
- `require_tls_when_auth_enabled` refuses every plaintext request from another host
  with `CADB0519`, also one with no credentials.
