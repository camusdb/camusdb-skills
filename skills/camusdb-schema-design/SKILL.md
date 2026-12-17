---
name: camusdb-schema-design
description: Designs and reviews CamusDB schemas. Covers CREATE TABLE, primary keys, CREATE INDEX with INCLUDE, expression indexes such as ((lower(email))), GIN indexes, DROP INDEX, column types (OID, UUID, INT64, INT, SMALLINT, NUMERIC, STRING(N), BYTES, DATETIME, ARRAY, JSONB; INTERVAL is expression-only), DEFAULT expressions such as gen_id() and gen_uuid_v7(), CHECK and FOREIGN KEY constraints, sequences and identity columns, views and WITH CHECK OPTION, transactional DDL, STORAGE strategies, row-level TTL, and COMMENT ON. Applies the CamusDB best practices for hotspots under hash routing and key_range_sharding. Use when writing or changing CamusDB DDL or a migration, choosing a primary key, index, or column type, auditing a schema or migration file (review mode), or when DDL fails with CADB0400, CADB0302, CADB0414, CADB0415, CADB0416, CADB0423, CADB0530, CADB0533 or CADB0538, or writes hit CADB0418, CADB0420, CADB0421, CADB0502 on a hot row or CADB0506 from too many index mutations.
---

# CamusDB schema design

Use this skill to design a new CamusDB schema, or to review an existing one.
CamusDB is a distributed NewSQL database. Its placement model differs from
PostgreSQL and MySQL: a key that is fine there can create a hotspot here.
Every rule below comes from the CamusDB docs. Add no undocumented feature.

The skill has two modes:

- **Design mode.** The user wants new tables, indexes, or a migration.
- **Review mode.** The user gives a schema, a `SHOW CREATE TABLE` output, or a
  migration file. Audit it and report findings with fixes.

## Workflow: design mode

1. Find the routing mode. Hash routing is the default. A cluster records its
   mode once, when it is created. On a running cluster, check
   `key_range_sharding` in `SHOW VARIABLES`. For a new cluster, read it in
   `config.yml` and `CAMUS_KEY_RANGE_SHARDING`. If you cannot tell, ask. If no
   answer comes, design for key-range sharding; it also works under hash routing.
2. List the queries and the write rate of each table. Name the filter columns
   and the `ORDER BY` of each hot query.
3. Choose the primary key. Use the table in [Primary keys](#primary-keys).
4. Choose each column type. Read [references/data-types.md](references/data-types.md)
   for aliases, limits, defaults, and literal formats.
5. Add a secondary index only for a real query. Put a column with a good spread
   first. Add `INCLUDE (...)` for a hot read path. Use an expression index for a
   computed filter, such as `lower(email)`.
6. Add constraints: `NOT NULL`, `CHECK`, unique keys, and foreign keys. Weigh
   the write cost of each foreign key.
7. Check the row layout: large values, columns that change often, hot rows.
   Use row-level TTL for data that expires. Add `COMMENT` clauses.
8. Write the DDL. Check the syntax in [references/ddl-syntax.md](references/ddl-syntax.md).
9. Tell the user how to verify: `SHOW CREATE TABLE`, `SHOW INDEXES FROM t`,
   `EXPLAIN (ANALYZE)` on the hot queries, and `SHOW RANGES FROM TABLE t`.

## Workflow: review mode

1. Read the whole schema or migration first. Note the statement order.
2. Find the routing mode, as in design step 1. Mark each finding that applies
   only under key-range sharding.
3. Walk every item of [references/review-checklist.md](references/review-checklist.md).
4. Check each statement against [references/ddl-syntax.md](references/ddl-syntax.md).
   Syntax from another database often fails in CamusDB.
5. Report the findings in a table: ID, severity, location, problem, fix.
   Give the fix as CamusDB SQL. Use the severities and the report format in
   the checklist file.
6. Order the findings by severity, rejected statements first. End with the
   checks that passed, so the user sees coverage.

## How CamusDB places data

- **Hash routing** is the default. All rows of a table, and all of its
  secondary indexes, live on one Raft partition. The key choice does not spread
  one table across partitions.
- **Key-range sharding** routes each key space by key order. The rows, the
  large values, and each secondary index are separate key spaces. Each starts
  as one range and can split into ranges on different partitions.
- CamusDB stores a row under an internal row id (an ObjectId with a timestamp
  prefix). The primary key is a unique index that maps each key to that id.
- With key-range sharding, new rows always go to the newest range of the row
  space. The primary key choice spreads the primary index and the secondary
  indexes only.
- With key-range sharding, a new table stays on one partition until its first
  split. Indexes of every column type can split, `STRING` included.
- The routing mode cannot change on existing data. A node set to the other mode
  refuses to start (`CADB0600`). To move, dump and reimport into a new cluster.
- More nodes do not help one busy table under hash routing. With full
  replication (the default), a new node is one more copy. For capacity, set
  `kahuna.replication_factor` below the node count. See
  [Cluster mode](https://camusdb.github.io/docs/cluster#choose-the-number-of-nodes).

See [Best practices](https://camusdb.github.io/docs/best-practices) and [Key-range sharding](https://camusdb.github.io/docs/key-range-sharding).

## Primary keys

Every table needs a primary key. CamusDB adds no hidden key. A table without
one fails with `CADB0400: A primary key column is mandatory in the table`.

Choose the key generator by routing mode and insert rate:

| Case | Key |
| --- | --- |
| Key-range sharding, high insert rate | `UUID DEFAULT (gen_uuid_v4())` |
| Hash routing | `OID DEFAULT (gen_id())` or `UUID DEFAULT (gen_uuid_v7())` |
| Low insert rate, recent rows read together | `gen_id()` or `gen_uuid_v7()` |
| Rows always read per entity | Composite key: entity column first, order column second |
| Human-facing number (invoice, ticket) | Keep an `OID`/`UUID` key. Add an identity column. |

These keys always increase. Avoid them as the first key column under
key-range sharding:

- A sequence, an identity column, `SERIAL`, and `BIGSERIAL`.
- A `DATETIME` or `DATE` column.
- An `OID` from `gen_id()`. It starts with a timestamp in seconds.
- A `UUID` from `gen_uuid_v7()`. It starts with a timestamp in milliseconds.

A sequence is one logical counter, so it costs coordination under any routing.

```sql
CREATE TABLE players (
  id UUID PRIMARY KEY NOT NULL DEFAULT (gen_uuid_v4()),
  name STRING(64) NOT NULL,
  created_at DATETIME NOT NULL DEFAULT (now())
);
```

Match a composite key to the access pattern. Put the spread column first:

```sql
CREATE TABLE match_events (
  player_id UUID NOT NULL,
  created_at DATETIME NOT NULL DEFAULT (now()),
  kind STRING(32) NOT NULL,
  score INT64 NOT NULL
) PRIMARY KEY (player_id, created_at DESC);
```

Key rules:

- Primary key columns are always `NOT NULL`, even when the DDL omits it.
- A primary key does not support `INCLUDE`.
- An `UPDATE` cannot change a primary key column (`CADB0400`). Delete the row
  and insert it again. Pick keys whose values never change.
- `DESC` works only on fixed-width types. A `DESC` `STRING` or `BYTES` key
  column fails with `InvalidInput`.

## Secondary indexes

The hotspot rule applies to each index under key-range sharding. An index that
starts with a time column sends every insert to its last range:

```sql
-- Hotspot: every insert writes the last range of this index.
CREATE INDEX match_events_created_idx ON match_events (created_at);

-- Better: a spread or always-filtered column first.
CREATE INDEX match_events_kind_idx ON match_events (kind, created_at);
```

A low-cardinality column such as `kind` spreads writes only across its values.
`player_id` or `tenant_id` is better. There is no hash-sharded index.

Use a covering index on a hot read path. The keyword is `INCLUDE`, not
`STORING`: `CREATE INDEX i ON match_events (kind, created_at) INCLUDE (score)`.
`EXPLAIN` shows `index-only=true`, and `EXPLAIN (ANALYZE)` shows `rows_read = 0`.

Index rules (see [Indexes](https://camusdb.github.io/docs/sql-indexes)):

- Add an index only for a real query. Each index adds one mutation per insert
  and per delete. An update of an indexed column also writes the index.
- One index spans at most 32 columns, key and included together. The included
  payload is at most 4 KiB per index entry.
- An included column cannot also be a key column. It takes no `ASC`/`DESC`.
- A predicate on an included column is a filter, not an index bound.
- `ORDER BY` must match a left prefix of the index, with the same directions.
  CamusDB scans an index forward only.
- An `ARRAY(T)` column cannot be a primary key or index key column
  (`CADB0400`, even on an empty table). It can be an `INCLUDE` column.
- A `JSONB` column cannot be an ordered index key. Use a GIN index,
  `CREATE INDEX i ON t USING GIN (doc)`, or index one field.
- An expression index stores a computed key: `CREATE UNIQUE INDEX u_email ON
  users ((lower(email)))`. Queries must repeat the expression. A clock function
  or a subquery fails with `CADB0423`. See [ddl-syntax.md](references/ddl-syntax.md#expression-indexes).
- Drop an index with `DROP INDEX name ON t`, `DROP INDEX t.name`, or
  `ALTER TABLE t DROP INDEX name`. Each form takes `IF EXISTS`. A bare
  `DROP INDEX name` is refused. To change `INCLUDE`, drop the index and create
  it again.

## Column types

Read [references/data-types.md](references/data-types.md) for the full table.
The rules that matter most:

- `UUID` for UUIDs, `OID` for ObjectIds. Both are compact and indexable.
- `NUMERIC` for money. It has fixed precision 38 and scale 9.
  `NUMERIC(10, 2)` fails with `CADB0533`.
- `STRING(N)` and `BYTES(N)` are maximums. A longer write fails with
  `CADB0302 ValueTooLong`. Only an explicit `CAST(x AS STRING(N))` cuts a value.
  `STRING(N)`, `CHAR(N)`, and `VARCHAR(N)` count code points. `CHAR(N)` does not pad.
- A bare `STRING` allows 2,621,440 code points. A bare `BYTES` allows
  10,485,760 bytes.
- Text sorts in binary UTF-16 order. There is no `COLLATE`.
- `SMALLINT` (16-bit) and `INT`/`INTEGER` (32-bit) store `INT64` but refuse values
  outside their range with `CADB0420`. Use `BIGINT` or `INT64` for ids, counters,
  and epoch milliseconds. Columns made before this rule keep the full range.
- `DATETIME` is an instant in UTC. `TIMESTAMP` is an alias.
- `INTERVAL` is expression-only. No column, CTAS, or materialized view stores it.
- `ARRAY(T)` holds scalars only. No nested arrays, no `ARRAY(NUMERIC)`, and no
  `ARRAY(JSONB)`. An array of documents is one `JSONB` document.
- `INT64` overflow fails with `CADB0420`. `FLOAT64` and `FLOAT32` overflow
  fails with `CADB0421`. Neither wraps or becomes infinity.
- A `DEFAULT` can be a deterministic expression, evaluated once by the DDL. A
  volatile default must be one zero-argument call or one `nextval('name')`. One call
  needs no parentheses: `DEFAULT now()`. A constant does: `DEFAULT (0)`.

Choose `JSONB` (alias `JSON`) to query inside a document, and `STRING` to keep
the exact input text. `JSONB` sorts keys and rejects invalid JSON (`CADB0418`).
It cannot be a key, `UNIQUE`, or foreign-key column. To sort on a field or keep
it unique, index `((doc ->> 'k'))`. A foreign key needs a typed column. See
[JSON](https://camusdb.github.io/docs/json).

## Rows, large values, and hot rows

A row is the unit of storage and of versions. An update of one column writes a
new version of the whole row.

- The default `EXTENDED` strategy moves a `STRING`, `BYTES`, `JSONB`, or `ARRAY`
  value of 2048 bytes or more (`large_value_threshold_bytes`) under its own key. Do not
  create a side table only to hold a large value.
- A smaller value stays in the row. Move it to a separate table when it sits
  beside a column that changes often. Example: a 1 KiB JSON profile next to a
  per-match counter.
- Use `STORAGE PLAIN` for values that every query reads, such as embeddings for
  exact vector search. Use `STORAGE EXTERNAL` for incompressible blobs that
  most queries skip.
- Each out-of-line value adds one mutation on insert and on delete.
- `SELECT *` fetches every out-of-line value. Name the columns you need.

Avoid a single hot row. A global counter makes all writers conflict, and they
abort with `CADB0502 TransactionConflict`. Shard the counter with
`PRIMARY KEY (name, shard)`. Each writer updates one shard. Readers
`SUM(value)`. See [Large values](https://camusdb.github.io/docs/storage-layout).

## Constraints

- **NOT NULL.** Declare it on every required column. `CHECK` alone accepts
  `NULL`, because an unknown result passes.
- **CHECK.** One-row deterministic predicates only. No subquery, aggregate, or
  volatile function (`now()`, `gen_id()`, `nextval`). Name a check at table
  level: `CONSTRAINT name CHECK (...)`. A named column-level check is not
  supported. A new check must be boolean with valid functions and types, or the
  DDL fails before any scan. `RENAME COLUMN` updates the checks. `DROP COLUMN`
  of a checked column fails with `CADB0530`.
- **UNIQUE.** Use a column-level `UNIQUE`, an inline `UNIQUE KEY name (cols)`,
  or `CREATE UNIQUE INDEX`. Uniqueness applies to key columns only. A `NULL`
  key never conflicts. `INSERT ... ON CONFLICT (a, b)` needs a unique index on
  exactly those columns, and `UPSERT` uses the primary key.
- **FOREIGN KEY.** Only `NO ACTION` (default) and `RESTRICT`. `CASCADE`,
  `SET NULL`, `SET DEFAULT`, `MATCH FULL`, and `DEFERRABLE` fail with
  `CADB0533`. A cycle across two or more tables fails with `CADB0416`.

Foreign-key cost on writes:

- A child write takes a shared lock on each distinct parent key until commit.
  A parent that many children reference, and that changes often, becomes a
  contention point.
- The child needs an index on the referencing columns. CamusDB creates an
  owned `~fk_` index when none fits. That is one more write per child insert.
- A table with row-level TTL cannot be a foreign-key parent.

See [Check constraints](https://camusdb.github.io/docs/check-constraints) and [Foreign keys](https://camusdb.github.io/docs/foreign-keys).

## Sequences and identity columns

Use a sequence for a number people see: an invoice, an order, a ticket. Do not
use one as the primary key of a high-write table. Keep an `OID` or `UUID` key,
and add `invoice_no INT64 GENERATED BY DEFAULT AS IDENTITY`.

- `SERIAL` and `BIGSERIAL` are both `INT64` identity shorthand, not storage types.
- Sequence values have gaps and are not a perfect insert order. `CYCLE` is not
  supported. `nextval` elsewhere than `INSERT ... VALUES`, a column default, or
  a top-level `SELECT` without `FROM` fails with `CADB0547`. A narrow column
  (`SMALLINT`, `INT`) fails the write with `CADB0420` past its range.

See [Sequences](https://camusdb.github.io/docs/sequences).

## Row-level TTL

Use TTL instead of large batch deletes. Name a `DATETIME`, `DATE`, or `INT64`
(Unix epoch milliseconds) column:

```sql
CREATE TABLE sessions (
  id UUID PRIMARY KEY NOT NULL DEFAULT (gen_uuid_v4()),
  player_id UUID NOT NULL,
  expires_at DATETIME NOT NULL
) WITH (ttl_expiration_expression = 'expires_at');
```

- An expired row stays readable until the sweep deletes it. Filter with
  `WHERE expires_at > NOW()` when the expiry must be exact.
- A `NULL` expiry never expires. The setting takes a bare column name only.
- Each deleted row costs one mutation, plus one per index entry.

See [Row-level TTL](https://camusdb.github.io/docs/row-level-ttl).

## Comments

Add a `COMMENT '...'` to each table, column, and inline index, and `COMMENT ON
SEQUENCE | VIEW | MATERIALIZED VIEW` for the others. MCP agents read them. Maximum
65,535 UTF-16 code units (`CADB0511`). See [Schema comments](https://camusdb.github.io/docs/comment-on).

## Schema changes

- Schema DDL inside `BEGIN ... COMMIT` commits and rolls back with the
  transaction (`transactional_ddl_enabled`, on by default). Run `TRUNCATE`,
  `REWRITE STORAGE`, and `ALTER SEQUENCE ... RESTART` in autocommit (`CADB0538`).
- `ADD COLUMN c T NOT NULL` needs a `DEFAULT` on a table with rows (`CADB0301`).
- An index, a view, a `CHECK`, or a foreign key that uses a column blocks its
  drop. A trigger that names a column blocks its drop and rename (`CADB0530`).
- A view keeps working after renames. Writes through a view need a one-table
  body; add `WITH CHECK OPTION` to keep rows inside the view.
- Add a foreign key while child writers are quiet, or check orphans after.
- CTAS copies no index, constraint, default, comment, or setting.
- Old and new application versions can share one database during a migration, with
  `BEGIN EDITION`. See `camusdb-migrations-and-recovery`.
- Read [references/ddl-syntax.md](references/ddl-syntax.md) for other `ALTER TABLE` rules.

## Common mistakes from other databases

| Habit | Source | CamusDB rule |
| --- | --- | --- |
| Table without a primary key | MySQL, PostgreSQL | Rejected with `CADB0400`. |
| `id SERIAL PRIMARY KEY` / `AUTO_INCREMENT` key | PostgreSQL, MySQL | Use `OID`/`UUID`. Keep sequences for human numbers. |
| Hash-sharded index, bit-reversed sequence | CockroachDB, Spanner | Not available. Use `gen_uuid_v4()` or a spread leading column. |
| `NUMERIC(10, 2)` | All | `CADB0533`. `NUMERIC` is fixed at precision 38, scale 9. |
| UUID in `VARCHAR(36)` | MySQL | Use a native `UUID` column. |
| `JSON` to keep the input text | PostgreSQL | `JSON` is an alias of `JSONB`. Keys are sorted. Use `STRING` for exact text. |
| `ON DELETE CASCADE` / `SET NULL` / `DEFERRABLE` | All | Refused with `CADB0533`. Delete children in the application. |
| `UPDATE t SET id = ...` on a key | All | Refused with `CADB0400`. Delete and insert the row. |
| `"identifier"` in double quotes | PostgreSQL | Double quotes make a string literal. Quote identifiers with backticks. |
| Bare `DROP INDEX name` | PostgreSQL | Refused with `CADB0400`. Use `DROP INDEX name ON t` or `DROP INDEX t.name`. |
| `CONSTRAINT u UNIQUE (a, b)` | PostgreSQL | Use `UNIQUE KEY u (a, b)` or `CREATE UNIQUE INDEX`. |
| `ttl_expire_after = '30 days'` | CockroachDB | Not supported. Use `ttl_expiration_expression` with your own column. |
| One big `DELETE` for cleanup | All | Hits `CADB0506` at 20,000 mutations. Use TTL or batches. |
| Long `TEXT` column truncated silently | MySQL | A write fails with `CADB0302`. Cast to `STRING(N)` to cut on purpose. |
| `INT` for ids, counters, or epoch milliseconds | All | `INT` is range-checked to 32 bits (`CADB0420`). Use `BIGINT` or `INT64`. |
| `INTERVAL` column | PostgreSQL | Rejected. `INTERVAL` is expression-only. Store `CAST(i AS STRING)`; cast back on read. |

## References

- [references/data-types.md](references/data-types.md): read to choose a type or
  a default, write a literal, store an interval, or check a length limit.
- [references/ddl-syntax.md](references/ddl-syntax.md): read before you write or
  review any DDL, view, or transactional migration.
- [references/review-checklist.md](references/review-checklist.md): read in review mode.
- [references/limits-and-errors.md](references/limits-and-errors.md): read when a
  statement fails, or to size a transaction, an index, or a schema.

Public docs, under `https://camusdb.github.io/docs/`: `best-practices`, `data-types`,
`json`, `sql-schema`, `sql-indexes`, `sql-writes`, `sequences`, `foreign-keys`,
`check-constraints`, `row-level-ttl`, `storage-layout`, `storage`, `key-range-sharding`,
`functions-uuid`, `functions-object-id`, `comment-on`, `transaction-limits`, `databases`,
`views`, `materialized-views`, `sql-transactions#transactional-schema-changes`,
`settings-reference#schema-limits`, `recover-dropped-objects`, `distributed-schema`,
`schema-editions`, `database-aliases`,
`joins-and-subqueries` (reserved `LATERAL`), and `csharp-extensions` (triggers).
