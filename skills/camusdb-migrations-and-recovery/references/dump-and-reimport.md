# camus-dump and logical reimport

Sources: https://camusdb.github.io/docs/camus-dump,
https://camusdb.github.io/docs/logical-dump-and-reimport,
https://camusdb.github.io/docs/camus-cli

## When to use it

Use `camus-dump` when you need readable SQL you can carry elsewhere, and the
data is small enough to replay quickly:

- moving a database or table to another machine or cluster
- crossing a CamusDB storage revision
- changing the storage engine or the routing mode
- moving a standalone node into a cluster
- exporting one table, or a filtered subset
- a reviewable SQL snapshot

Do not use it for disaster recovery of tens of gigabytes or more. Every row goes
through SQL as text, and the replay re-checks constraints and rebuilds indexes.
Use a physical backup for that.

## Install

```bash
dotnet tool install --global CamusDB.Dump
```

Requires the .NET 10 SDK. The executable is `camus-dump`.

## Connection

Defaults: gRPC on `http://localhost:5096`, database `test`.

| Option | Meaning |
| --- | --- |
| `-c`, `--connection-source` | Full connection string. |
| `-e`, `--endpoint` | Endpoint or comma-separated pool. Default `http://localhost:5096`. |
| `-d`, `--database` | Database to dump. Default `test`. |
| `-A`, `--all-databases` | Dump every database. |
| `-X`, `--exclude-database` | With `-A`, skip these databases. |
| `--protocol` | `grpc` (default) or `rest`. The port must match the protocol. |
| `--timeout` | Per-statement timeout in seconds. Default `10`. |
| `-u`, `--user` / `-W`, `--ask-password` | Log in. Prefer `CAMUSDB_PASSWORD` or `-W` over `-p`. |
| `--access-token` | Use an existing bearer token. |

`camus-dump` reads the password from `CAMUSDB_PASSWORD` and a token from
`CAMUSDB_ACCESS_TOKEN`. `camus-cli` reads other names: `CAMUS_PASSWORD` and
`CAMUS_ACCESS_TOKEN`.

Pointing `--protocol rest` at the gRPC port fails with "an HTTP/1.x request was
sent to an HTTP/2 only endpoint". With authentication on outside loopback, use
`https://`. The dump user needs the relevant `SHOW` and `SELECT` privileges.

Two checks refuse credentials over `http://` to another host with `CADB0519`: the
driver and the server. If a VPN protects the link, pass
`-c "AllowInsecureCredentials=true"`, and turn off `require_tls_when_auth_enabled` on
the server. Ask the user first.

## Selecting and shaping output

| Option | Meaning |
| --- | --- |
| `-t`, `--table` / `-x`, `--exclude-table` | Include or skip tables. |
| `-w`, `--where` | Only rows matching this condition. Raw SQL: never build it from untrusted input. |
| `--as-of` | Read every table at this instant (`-5m`, absolute UTC, or epoch ms). |
| `--no-as-of` | Read latest data, no cross-table consistency. |
| `--single-transaction` | One serializable snapshot at the present. Cannot combine with `--as-of`. |
| `-b`, `--batch` | Rows per `INSERT`. Default `100`. |
| `-o`, `--output` | Output file. `.gz` selects gzip. |
| `--output-directory` | One `<database>.sql` per database. Not with `-o`. |
| `-z`, `--compress` | `gzip` or `none`. |
| `--if-not-exists` | `CREATE TABLE IF NOT EXISTS`, for an existing schema. |
| `--add-drop-table` | `DROP TABLE IF EXISTS` and `DROP SEQUENCE IF EXISTS` before the first `CREATE`. Destructive on replay. |
| `--create-database` | `CREATE DATABASE IF NOT EXISTS` + `USE`. Implied by `-A`. |
| `--defer-indexes` | Secondary indexes after data. |
| `--no-create-table`, `--no-data`, `--no-indexes` | Skip parts. |
| `--all-users`, `--users` | Also export accounts and grants. |
| `--strict` | Fail when a value has no exact rendering. |
| `--no-header`, `--no-progress` | Quieter output. |

By default the dump fixes one instant (one second behind the wall clock) and
reads every table `AS OF SYSTEM TIME` that instant. The header records it.
Only rows are time-traveled. Schema, indexes, and sequence positions are
current.

Read the end of the dump output on standard error. `camus-dump` reports every
value it could not render exactly.

A non-finite float is written as a cast, such as `CAST('NaN' AS float64)`.
`camus-dump` 0.18.0 and later keep these values over both protocols. An older
version can write `NULL` instead. An older server does not accept the casts.

Over gRPC, a `camus-dump` built before a column type existed reads that column
as `NULL`, with no warning. For example, 0.9.5 writes `JSONB` and `NUMERIC`
values as `NULL`. Check `camus-dump --version`, and update the tool when you
update the server.

For expression indexes, use a `camus-dump` that reads the `Key` column of
`SHOW INDEXES`. Older versions stop with an error at an expression key.

Output files are owner-only. An output path that is a symbolic link fails.

## What a dump contains

A dump can have these statements, in this order:

1. Header comments, with the point in time of the rows.
2. `CREATE USER IF NOT EXISTS` for exported accounts.
3. `CREATE DATABASE IF NOT EXISTS` and `USE`.
4. `CREATE EXTENSION` for installed extensions, and `CREATE FUNCTION` for
   inline C# functions.
5. `DROP TABLE IF EXISTS` and `DROP SEQUENCE IF EXISTS`, with
   `--add-drop-table`.
6. `CREATE SEQUENCE`, each followed by `SELECT setval(...)` for its position.
7. Tables: `CREATE TABLE`, `CREATE INDEX IF NOT EXISTS`, then rows. With
   `--defer-indexes`, the indexes come after the rows. Parents come first.
8. `CREATE TRIGGER`, after all the rows, so the load fires no trigger.
9. `GRANT` for exported accounts.
10. `-- Dump completed`.

- Views and materialized views are not in the dump. Record them with
  `SHOW CREATE VIEW` and `SHOW CREATE MATERIALIZED VIEW` and create them again.
- Identity and `SERIAL` sequences get their `setval` after the table's rows.
  Sequence positions are current, not historical, even with `--as-of`. Each
  `setval` takes about five seconds on load.
- A `GENERATED ALWAYS AS IDENTITY` table loads with `OVERRIDING SYSTEM VALUE`,
  so rows keep their identity values.
- Extensions need a superuser to read. A dump by another user leaves them out
  and warns. The extension DLLs are never in the dump.
- `camus-dump` includes extensions from 0.16.0, and inline functions and
  triggers from 0.18.0. With an older version, recreate them from your own
  scripts.

## Moving data between machines

```bash
# 1. Dump the source.
camus-dump -e http://src.internal:5096 -d shop -b 100 -o shop.sql

# 2. Count rows on the source for later comparison.
camus-cli -c "Endpoint=http://src.internal:5095;Database=shop" \
  -e "SELECT COUNT(*) FROM orders"

# 3. Create the target database, then replay.
camus-cli -c "Endpoint=http://dst.internal:5095" -e "CREATE DATABASE IF NOT EXISTS shop"
camus-cli -c "Endpoint=http://dst.internal:5095;Database=shop" -f shop.sql
```

- `-f` stops at the first failing statement. `INSERT`s are not idempotent. If
  a load fails partway, fix the cause, ask the user, drop the partly loaded
  database, and run the file again.
- A dump made with `--create-database` or `-A` contains `USE`. Only
  `camus-cli` understands `USE`; the server parser rejects it. For other
  clients, dump with `--output-directory` and name the target with `-d`.
- Compressed: `gunzip -c shop.sql.gz | camus-cli shop -f -`.
- A complete dump ends each section with `-- Dump completed` (unless
  `--no-header`). Check for it after streaming.

## Crossing a storage revision

A newer server opens its own revision directory under `data_dir`. It leaves the
old revision untouched and does not convert it. The user catalog lives in the
same revision, so users and grants start empty on the new revision.

1. **Record before the move** (as a superuser): `SHOW USERS`,
   `SHOW GRANTS FOR *`, `SHOW VIEWS` + `SHOW CREATE VIEW`,
   `SHOW MATERIALIZED VIEWS` + `SHOW CREATE MATERIALIZED VIEW`, and
   `SHOW CLUSTER SETTINGS`.
2. **Dump with the old version:**

   ```bash
   CAMUSDB_PASSWORD=secret camus-dump -e https://db1.internal:5096 \
     --all-databases -u admin -b 100 --all-users \
     --output-directory /backup/camusdb-old/
   ```

3. **Start the new version** on the target `data_dir`. If authentication is on,
   bootstrap a superuser first. If the dump installs C# extensions, deploy the
   same extension files, list them in `extension_assemblies`, and restart first.
   If the dump has inline functions or triggers, set
   `inline_functions_enabled: true` and `inline_triggers_enabled: true` and
   restart. Both are off by default.
4. **Load in this order:**
   1. Users (`users.sql`).
   2. Each database file: extensions, functions, sequences, tables, indexes,
      rows, and triggers.
   3. Views and materialized views. Refresh materialized views.
   4. Grants (`grants.sql`). A grant needs its object.
   5. Cluster settings with `SET CLUSTER SETTING`.
   6. `ANALYZE` for each table.

   ```bash
   camus-cli -c "Endpoint=http://db1.internal:5095;Database=test" -f /backup/camusdb-old/users.sql
   camus-cli -c "Endpoint=http://db1.internal:5095;Database=test" -f /backup/camusdb-old/shop.sql
   camus-cli -c "Endpoint=http://db1.internal:5095;Database=test" -f /backup/camusdb-old/grants.sql
   ```

5. **Set passwords.** Passwords are never exported. Run
   `ALTER USER name IDENTIFIED BY '...'` for each account. Superuser status is
   not exported either.
6. **Verify:** `SHOW DATABASES`, `SHOW TABLES`, `SHOW INDEXES FROM <table>`,
   `SELECT COUNT(*)` against the recorded counts, and key queries. Check
   descending indexes if the dump came from an older server.
7. **Take a fresh full physical backup.** Only then, with user approval, remove
   old revision directories from every node.

Do not set `kahuna.storage_revision` to an older value to reach old data.

A trigger with no owner on the source, such as one created with
authentication off, is owned by the user who loads the dump.

## Changing the engine, the routing mode, or the deployment

Each of these needs the same procedure as a storage revision change.

| Change | Why a dump is required | Target |
| --- | --- | --- |
| `kahuna.storage` or `kahuna.wal_storage` | Solarium and RocksDB do not read each other's files. Every node must use the same values. | A server on the new engine |
| `key_range_sharding` | The mode is fixed when the cluster is created. A node set to the other mode refuses to start (`CADB0600`). | A new cluster |
| Standalone to cluster | A standalone node refuses every join and every join seed. | A cluster-mode node |

Decide these before the first boot of a new cluster. Each is fixed then:

- `key_range_sharding`. Unset, a node follows the cluster's record.
  `SHOW VARIABLES` then reports the source `cluster`.
- `initial_partitions`. A later value is ignored, and the node logs a warning.

A cluster created before the mode record has its mode inferred once, on the
first start of the new version. Start an existing node first after that upgrade.
A node that joins earlier with an empty data directory would record hash routing.

To start small and grow, run one node in cluster mode, not standalone. Add nodes
one at a time with `join_existing: true`, and wait for each to become a voter. A
node with authentication on and at least one entry in `peers` needs
`raft_mutual_tls_enabled`. See
https://camusdb.github.io/docs/growing-a-one-node-cluster.

## Batch size and limits

- Start with `-b 100`. One row per `INSERT` is the slowest shape.
- Each row costs at least two mutations, plus one per secondary index and one
  per out-of-line large value. Large batches can hit the 20,000-mutation limit.
- gRPC messages are much smaller than HTTP bodies. Use a smaller `--batch` for
  tables with large `STRING`, `BYTES`, or `ARRAY` values.
- `--defer-indexes` helps a table with one secondary index. With several
  indexes, each deferred build scans the table again. Keep the target out of
  service until all indexes exist.

## Foreign keys

The dump orders tables and rows so parents load first. Filters (`-t`, `-x`,
`-w`) can leave out a parent; the tool warns. Alternative for hard cases: load
tables without `FOREIGN KEY` clauses, load rows, then
`ALTER TABLE ... ADD CONSTRAINT` to validate.

A dumped branch becomes an independent database on reimport.
