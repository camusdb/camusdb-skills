# Developer tools reference

Sources: https://camusdb.github.io/docs/web-console,
https://camusdb.github.io/docs/operator-dashboard,
https://camusdb.github.io/docs/camusdb-dba,
https://camusdb.github.io/docs/browser-playground,
https://camusdb.github.io/docs/workload-utility

## Web Console

A browser workspace: schema browser, Monaco SQL editor, result grid, row editing, CSV/JSON
export, `EXPLAIN` flow view, engine stats, variables, and backup controls.

Install it as a .NET tool (needs the .NET 10 runtime or later):

```bash
dotnet tool install -g CamusDB.WebConsole
camusdb-webconsole --endpoint http://localhost:5095 --database demo
dotnet tool update -g CamusDB.WebConsole
```

- It listens on `http://127.0.0.1:5164` and opens the browser. Run a statement with
  Ctrl/Cmd+Enter. **Run script** (Alt+X) runs the statements in order and stops at the first
  failure. **Stop** cancels the current statement and the rest of the script.
- Before it runs a statement that removes data, such as `DROP TABLE` or `TRUNCATE`, the console
  lists those statements and asks for confirmation. Confirm with the user too.
- Options: `--endpoint` (default `http://localhost:5095`), `--database`, `--protocol rest|grpc`,
  `--user`, `--port` (`0` for a free port), `--no-browser`.
- There is no password option. Use Configure or `CamusDB__Password`.
- It binds to loopback. `--urls` overrides the address and turns off the automatic browser.

Or run the Docker image:

```bash
docker run --rm -p 127.0.0.1:8080:8080 \
  -e CamusDB__Endpoint=http://host.docker.internal:5095 \
  -e CamusDB__Database=demo \
  camusdb/camusdb-webconsole:latest
```

Open `http://localhost:8080`. On Linux, add `--add-host=host.docker.internal:host-gateway`,
or use the host LAN IP. The `127.0.0.1` binding keeps the port reachable only from the Docker host.

- The console has no sign-in of its own. Anyone who can reach it can use its configured CamusDB
  connection. Keep it on loopback for local work.
- Before you expose it, put an authenticated reverse proxy or VPN in front, turn on CamusDB
  authentication, and set `CamusDB__LockEndpoint=true` or `ConsoleLaunch__AllowedEndpoints`.

| Setting | Env var | Notes |
| --- | --- | --- |
| `Endpoint` | `CamusDB__Endpoint` | REST port for `rest`, gRPC port for `grpc` |
| `Database` | `CamusDB__Database` | Session database; default `test` |
| `Protocol` | `CamusDB__Protocol` | `rest` (default) or `grpc` |
| `TimeoutSeconds` | `CamusDB__TimeoutSeconds` | Request timeout; default `30`, capped at `600` |
| `MaxRows` | `CamusDB__MaxRows` | Page size and grid and export row cap; default `1000`, capped at `100000` |
| `User` / `Password` | `CamusDB__User` / `CamusDB__Password` | Empty user means no auth |
| `AccessToken` | `CamusDB__AccessToken` | Token from elsewhere |
| `RequireAccessToken` | `CamusDB__RequireAccessToken` | Accept access tokens only; refuse user and password sign-in |
| `AllowInsecureCredentials` | `CamusDB__AllowInsecureCredentials` | Credentials to non-loopback `http://` |
| `LockEndpoint` | `CamusDB__LockEndpoint` | Stop sessions from repointing the endpoint |
| `BackupEndpoint` | `CamusDB__BackupEndpoint` | REST endpoint for backups when using gRPC or a pool |

- The Configure control in the app bar changes these for the current browser session. **Connect**
  in Configure rolls back an open transaction.
- A transaction belongs to the browser session, not to one tab. Row edits and schema dialogs run
  inside it too.
- Exports are capped by `MaxRows`. Use `camus-dump` for a full logical dump.
- Right-click actions include drop table and drop database. Each **Drop** asks for confirmation;
  confirm with the user too.
- Row edit and delete need a primary key.
- With auth on, the Administration panels need a superuser. The **Node** panel also accepts a user
  with `MONITOR` (`GRANT MONITOR ON *.* TO ops_user;`).

## Operator dashboard

Open the node HTTP port in a browser: `http://localhost:5095/`. It shows health and what is
executing. It runs no DML or DDL, but its **Activity** view can stop work.

- Views: Overview, Activity (open transactions, running statements, and connections), Slow queries,
  Top statements (by total time), Indexes (index counters, for this node or the cluster), Metrics,
  Cluster (members, their resources, and the Raft partitions), Databases, Backups, and Settings (node
  settings and the cluster settings overlay).
- **Activity** refreshes this node every 5 seconds. It shows the whole cluster on demand.
  Superusers and users with `MONITOR` see all activity; other users see their own rows.
- In the detail drawer, **Cancel query** stops a cancellable read and leaves an explicit
  transaction open. **Kill transaction** rolls back the transaction's writes and releases its
  locks. Confirm with the user before a kill. `CADB0568` means the rollback is still pending.
- The actions are `POST /v1/dashboard/queries/cancel` (`{"queryId": "..."}`) and
  `POST /v1/dashboard/transactions/kill` (`{"transactionId": "..."}`). These and
  `POST /v1/dashboard/login` need `application/json` and a same-origin `Origin` or
  `Sec-Fetch-Site: same-origin`. A reverse proxy must pass the original `Host` header. For scripts,
  use `CANCEL QUERY` and `KILL TRANSACTION` in SQL instead.
- `dashboard_enabled: false` removes it (404) after a restart. `dashboard_refresh_seconds`
  (default `2`, clamped to 1 to 300) sets the top bar refresh.
- With auth off, open it from the node with `localhost` or a loopback address. Remote callers and
  requests with another host name get HTTP 403.
- With auth on, `/` redirects to `/SignIn`. The session cookie is `Secure`, so use HTTPS or loopback.
- Metrics, Slow queries, Top statements, Indexes, Cluster, and the resource tiles of the Overview need
  a superuser or `MONITOR`. Settings needs a superuser. Databases applies your grants.
- Values are node-local. Turn on `slow_query_log_enabled` to fill the slow query view.

## CamusDB DBA

`camusdb-dba` samples each configured node, stores a local SQLite history, and flags changes to
review, such as an unused index or a slower statement. A person decides each production change. It
needs the .NET 10 SDK. Run it from the https://github.com/camusdb/camusdb-dba repository:

```bash
dotnet publish src/CamusDB.Dba -c Release -o .local/bin
cp examples/camusdb-dba.example.json camusdb-dba.json
export CAMUS_DBA_CONFIG="$PWD/camusdb-dba.json"
.local/bin/camusdb-dba collect --once
.local/bin/camusdb-dba findings
.local/bin/camusdb-dba report --out report.md
```

- For a local trial, keep the localhost entry of the example and remove the sample production cluster.
- Turn on statement statistics and the slow query log. A detector with no input is marked as skipped,
  so check the coverage before you read "no findings" as good news.
- The project tests against CamusDB 0.20.0 and documents a superuser account when auth is on.
- The history file can hold SQL with literal values. MCP tool results go to the model provider of the
  agent. Set `diagnostics.allow_select` to `false` to prevent live diagnostic `SELECT` statements.
- An index experiment creates a database branch and drops it at the end. Experiments are off by default.
- For the findings and the follow-up, use the `camusdb-troubleshooting` skill.

## Browser playground

URL: https://camusdb.github.io/playground/. The tutorial page also embeds a SQL editor.

- The real engine, compiled to WebAssembly, runs inside the browser tab. No SQL or data leaves the tab.
- It starts four engines, with eight partitions and replication factor three.
- **+** adds a node and **−** removes one gracefully. It supports four to nine nodes.
- **Simulate node failure** stops a server. You can stop several servers. A partition that keeps
  a majority of its replicas elects a new leader within seconds, and the playground retries
  statements during the election. A partition without a majority cannot serve reads or commit
  writes; a statement that needs it fails after about 15 seconds. Other partitions stay available.
- **Restart node** brings back an empty server that catches up from surviving peers. Use
  **Reset data center** if the cluster cannot recover.
- A stopped server cannot run queries. The console offers to switch to a running server or to
  restart the stopped one.
- Adding or removing servers, including automatic scaling, waits until all servers are running
  voters. Three replicas tolerate one unavailable replica per partition.
- Data lives in memory. Reload or **Reset data center** starts over.
- Queries use the `playground` database, with a sample library of books and authors.
- Each statement autocommits. A script stops at the first error.
- There is no `USE` statement.
- No backups, no spill to disk, and no other features that need files. No C# extensions and no
  inline C# compiler.

```sql
CREATE DATABASE lab;
CREATE DATABASE lab_copy BRANCH FROM lab;
SHOW BRANCHES FROM lab;
```

## Workload utility (CamusDB.Workload)

A measurement tool in the engine source tree. It seeds a deterministic dataset, drives reads
and writes, reconciles correctness, and writes artifacts. Run it from the engine repository.
Use `camus-cli workload` instead for a quick demo load.

```bash
dotnet run -c Release --project CamusDB.Workload -- init \
  --endpoint http://127.0.0.1:5096 --database workload --protocol grpc \
  --rows 100000 --payload-bytes 256 --batch 500

dotnet run -c Release --project CamusDB.Workload -- run \
  --endpoint http://127.0.0.1:5096 --database workload --protocol grpc \
  --output /tmp/camus-workload-run --mode open --target-ops 800 \
  --workers 64 --connections 8 --duration 5m --warmup 30s --drain 10s
```

Common options:

| Option | Default | Meaning |
| --- | --- | --- |
| `--endpoint` | required | gRPC port for `--protocol grpc`; comma-separated pool allowed |
| `--database` | required | Workload database |
| `--protocol` | `grpc` | `grpc` or `rest` |
| `--seed` | `1847` | Deterministic seed |
| `--rows` | `100000` | Rows over all workload tables |
| `--tables` | `1` | Spread over `workload_accounts_00`, `_01`, ...; same for `init` and `run` |
| `--payload-bytes` | `256` | Payload size per row |
| `--no-auto-prepare` | `false` | Adds `MaxAutoPrepare=0` |

`--request-timeout` sets the timeout of each request in seconds. For `run --workload tpch`, it defaults
to `600`.

Run options (selection):

| Option | Default | Meaning |
| --- | --- | --- |
| `--output` | required | Must not exist yet |
| `--mode` | `open` | `open` (target rate) or `closed` (saturation) |
| `--target-ops` | `800` | Open-loop ops per second |
| `--workers` | `64` | Concurrent workers |
| `--concurrency-sweep` | none | Closed-loop list, e.g. `1,8,16,32,64` |
| `--read-percent` / `--write-percent` | `60` / `40` | Must sum to 100 |
| `--duration` / `--warmup` / `--drain` | `5m` / `30s` / `10s` | Windows |
| `--stop-after-completed` | `0` | End the measured interval after this many successful operations; `0` uses the full duration |
| `--locking` | `optimistic` | or `pessimistic` |
| `--isolation` | `read_committed` | or `serializable`. Set on each write transaction, so it replaces the server default `serializable`. |
| `--workload` | `accounts` | `accounts`, `bank`, `fanout`, `tokens`, `append`, `rw`, `predicate`, `tpch`, `tpcc` |
| `--txn-mode` | `explicit` | For `append`, `rw`, and `predicate`: `explicit`, `autocommit`, or `pipeline` |
| `--init-if-missing` | `false` | Seed before the run if absent |

Choose a write shape by what you want to check:

- `accounts` gives each worker its own rows, so a conflict makes the run invalid. On a node with
  `--memory-profile dev`, a few `CADB0504` conflicts can occur when cached rows are evicted. Use
  the default memory profile for measurements.
- `bank` and `fanout` check a conserved `SUM(balance)`. `fanout` needs `--tables` of 2 or more.
- `tokens` deletes a row and inserts its successor in one transaction, with `--tokens` rows
  (default `2000`). It checks each slot after the run.
- `append`, `rw`, and `predicate` record `history.edn` and `elle.json`. Run the Elle checker separately.
  They also read the final state and judge it against the ledger of attempted writes.
- `rw` and `predicate` use Elle's `rw-register` checker. `append` uses `list-append`.

Two benchmark-shaped workloads load their own tables with `init --workload <kind>`. `init` and `run`
must use the same scale and seed.

| Workload | Run needs | Options | Output |
| --- | --- | --- | --- |
| `tpch`: the 22 TPC-H queries on eight tables, each answer checked against a reference | `--mode closed --read-percent 100 --write-percent 0` | `--tpch-scale` (`0.01`, about 86,000 rows), `--tpch-queries 1,3,6` or `1-6,14`, `--tpch-load-connections` (`8`) | `tpch.json`, `tpch-reference.json`, `tpch-mismatches.jsonl` |
| `tpcc`: the five TPC-C transaction types in the standard mix, with consistency checks | `--read-percent 0 --write-percent 100` (the full mix) | `--tpcc-warehouses` (`1`), `--tpcc-scale` (`1`, from `0.01` to `1`), `--tpcc-load-connections` (`8`) | `tpcc.json`, `tpcc-anomalies.jsonl` |

```bash
dotnet run -c Release --project CamusDB.Workload -- init \
  --endpoint http://127.0.0.1:5096 --database orders_bench \
  --workload tpcc --tpcc-warehouses 1 --tpcc-scale 0.01 --rows 1000
dotnet run -c Release --project CamusDB.Workload -- run \
  --endpoint http://127.0.0.1:5096 --database orders_bench \
  --workload tpcc --tpcc-warehouses 1 --tpcc-scale 0.01 --rows 1000 \
  --mode closed --read-percent 0 --write-percent 100 --workers 4 \
  --duration 5m --output /tmp/camus-tpcc
```

- `tpcc` fails the run on an anomaly, a failed final check, or a transaction type with no measured
  commit. Use at least as many workers as warehouses.
- These numbers are not TPC-H scores or a published tpmC. The workloads use different rules.

```bash
dotnet run -c Release --project CamusDB.Workload -- run \
  --endpoint http://localhost:5096 --protocol grpc --database workload \
  --workload rw --rw-access join --isolation serializable --duration 60s \
  --mode closed --workers 8 --output runs/rw-join
```

Other verbs:

```bash
dotnet run -c Release --project CamusDB.Workload -- compare \
  --baseline /tmp/base --candidate /tmp/cand --allow isolation \
  --require-ratio 1.10 --p99-budget-ms 250 --output /tmp/cmp
dotnet run -c Release --project CamusDB.Workload -- baseline --runs /tmp/r1,/tmp/r2,/tmp/r3 --output /tmp/base
dotnet run -c Release --project CamusDB.Workload -- report --output /tmp/run --metrics /tmp/server-metrics.txt
dotnet run -c Release --project CamusDB.Workload -- cleanup \
  --endpoint http://127.0.0.1:5096 --database workload --protocol grpc --confirm workload
```

- `compare` refuses a pair whose experiment fields differ, such as the isolation or the build.
  `--allow <field>` waives one field. Differences in `workers` and `connections` are shown but do
  not block the comparison. It exits `0` pass, `1` gate missed, `3` not comparable, and writes
  `comparison.md` with `--output`.
- `baseline` needs at least three usable runs with a throughput variation of 10% or less. It exits
  `0` established, `1` not established, `3` not comparable.
- `cleanup` drops the workload database. Confirm with the user first. A name that does not match
  `--confirm` exits with `2`.
- Artifacts: `manifest.json`, `summary.json`, `summary.md`, `intervals.csv`, `errors.json`,
  `reconciliation.json`, `run-meta.json`, `client-resources.json`. Some workloads add files, such
  as `transfer-ledger.csv`, `token-ledger.csv`, or the `tpch` and `tpcc` files above.
- The process exits above zero when the run is invalid or reconciliation fails. It also writes the
  artifacts when a check fails.
- Do not benchmark with `memory_profile: dev`. Compare only runs with matching settings.
