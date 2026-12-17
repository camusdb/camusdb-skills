# Configuration reference for development

Sources:
https://camusdb.github.io/docs/configuration,
https://camusdb.github.io/docs/settings-reference,
https://camusdb.github.io/docs/key-range-sharding,
https://camusdb.github.io/docs/runtime-cluster-settings,
https://camusdb.github.io/docs/sql-authentication,
https://camusdb.github.io/docs/show-variables,
https://camusdb.github.io/docs/spill-to-disk

## Files

- `camusdb init` writes `~/.camusdb/config.yml` (Windows: `%APPDATA%\camusdb\config.yml`).
- `camusdb init` returns an error when the file exists. `camusdb init --force` (or `-f`) overwrites
  it. Confirm with the user first; it replaces their settings.
- `camusdb init --help` shows the options and the resolved paths, and creates nothing.
- `CAMUS_HOME` moves the user config to `$CAMUS_HOME/config.yml` and data to `$CAMUS_HOME/data`.

Discovery order, first match wins:

1. `--config <path>`
2. `CAMUS_CONFIG_PATH`
3. `./camusdb.yml`
4. `./Config/config.yml`
5. `~/.camusdb/config.yml` (Windows: `%APPDATA%\camusdb\config.yml`)
6. Built-in defaults

A missing file named by `--config` or `CAMUS_CONFIG_PATH` fails startup.

## Default data directory

When nothing sets `data_dir`, the engine uses, in order:

1. `$CAMUS_HOME/data`
2. `$XDG_DATA_HOME/camusdb`
3. `~/.local/share/camusdb` (Windows: `%LOCALAPPDATA%\camusdb`)

`camusdb init` writes that resolved path into `data_dir`. The Docker image uses `/data`.
The first lines of the server output name the configuration file and the data directory.

## Precedence

Highest first:

1. Cluster setting overlay (`SET CLUSTER SETTING`, `runtime` keys only)
2. CLI flag (only when passed explicitly)
3. Environment variable
4. `config.yml`
5. Built-in default

## Keys and flags a developer touches

| YAML key | CLI flag | Default |
| --- | --- | --- |
| `data_dir` | `--data-dir` | see above |
| `mode` | `--mode` | `standalone` |
| `memory_profile` | `--memory-profile` | `prod` |
| `node_name` | `--raft-nodename` | `""` (machine name in cluster mode) |
| `raft_node_id` | `--raft-nodeid` | `1` |
| `raft_host` | `--raft-host` | `localhost` |
| `raft_port` | `--raft-port` | `7070` |
| `initial_partitions` | `--initial-cluster-partitions` | `1` standalone, `3` cluster |
| `peers` | `--initial-cluster` | `[]` |
| `http_peers` | `--http-peers` | `[]` |
| `join_existing` | `--join-existing` | `false` |
| `http_port` | `--http-port` | `5095` |
| `https_port` | `--https-port` | `7141` |
| `https_certificate` | `--https-certificate` | `""` |
| `raft_certificate` | `--raft-certificate` | `""` |
| `raft_mutual_tls_enabled` | (none) | `false` |
| `raft_peer_ca` | (none) | `""` |
| `grpc_enabled` | (none) | `true` |
| `grpc_port` | `--grpc-port` | `5096` |
| `grpc_certificate` | (none) | `""`, falls back to `raft_certificate` |
| `grpc_tls_enabled` | (none) | `true` |
| `require_tls_when_auth_enabled` | `--require-tls-when-auth-enabled` | `true` |
| `dashboard_enabled` | (none) | `true` |
| `dashboard_refresh_seconds` | (none) | `2` |
| `default_isolation_level` | (none) | `serializable` |
| `default_transaction_locking` | (none) | `pessimistic` |
| `transactional_ddl_enabled` | (none) | `true`; schema changes in `BEGIN` ... `COMMIT` commit and roll back with the transaction |
| `replication_wait_deadline_ms` | (none) | `5000` |
| `statement_timeout_ms` | (none) | `0` (no timeout) |
| `key_range_sharding` | (none; env `CAMUS_KEY_RANGE_SHARDING`) | `false`; fixed when the cluster is created |
| `slow_query_log_enabled` | (none) | `false` |
| `slow_query_log_threshold_ms` | (none) | `1000` |
| `statement_stats_enabled` | (none) | `false` |
| `index_usage_enabled` | (none) | `true` |
| `engine_metrics_enabled` | (none) | `true` |
| `query_result_cache_enabled` | (none) | `true` |
| `spill_enabled` | (none) | `true` |
| `kahuna.*` | (none) | baseline for the mode; unknown keys fail startup |

The full table, with every tuning key, is at https://camusdb.github.io/docs/configuration.

## Notes on specific keys

- `memory_profile: dev` fixes caches at about 96 MiB on any machine. `prod` sizes them from
  memory: the block cache is 10% of machine memory (up to 2 GiB), and the actor caches come from
  6.25% of the managed heap. From a 2 GiB heap, one actor can cache up to four even shares, so the
  actor caches together can reach four times that budget. `dev` is slower once the working set
  exceeds the cache. Explicit `kahuna.max_bytes_per_actor` and `kahuna.max_entries_per_actor` win.
- The docs and the engine disagree on the GC under `dev`. The configuration docs say
  `memory_profile` changes only the four cache sizes, and the server GC stays the default until you
  set `DOTNET_gcServer=0`. The engine source also switches a `dev` node to workstation GC: the
  server starts itself again as a child process with `DOTNET_gcServer=0`, unless you set
  `DOTNET_gcServer` yourself. Check the startup banner line `Memory profile: ...`, which names
  the GC.
- The shipped server turns off .NET dynamic GC adaptation. With `DOTNET_GCDynamicAdaptationMode=1`,
  server GC, and short write batching cycles, the server logs a startup warning. To run with
  adaptation, set `kahuna.key_value_write_precise_wake: false` and keep
  `kahuna.key_value_write_post_completion_hold_ms` at `1` or higher.
- A standalone node sends write batches with no hold and no linger:
  `kahuna.key_value_write_post_completion_hold_ms` and `kahuna.key_value_write_linger_ms` default
  to `0` standalone and `1` in cluster mode. A one-node cluster keeps the cluster defaults. A node
  short of CPU at high concurrency can set both to `1`. Explicit values win in either mode.
- `key_range_sharding` selects the routing mode. Hash routing is the default. `CAMUS_KEY_RANGE_SHARDING`
  accepts `1`, `true`, `0`, or `false`. Choose the mode before you create data:
  - The cluster records its mode the first time a node of a new cluster starts.
  - A node with no value follows the record. `SHOW VARIABLES` shows the source `cluster`.
  - A node set to the other mode does not start. It logs `Startup failed` and exits with code `1`.
  - To change mode, dump the data and reimport it into a new cluster.
- `peers` lists the Raft addresses of the other nodes. Never list the node's own
  `raft_host:raft_port`; startup fails with `InvalidConfig`.
- `replication_wait_deadline_ms` caps a wait on a value still replicating or a predecessor still
  settling. It is separate from the lock-conflict cap, and it is a runtime setting.
- With no gRPC or Raft certificate, gRPC is plaintext HTTP/2. That suits local development.
- `grpc_tls_enabled: false` forces plaintext gRPC even when a certificate is set.
- On a standalone node with `https_certificate` set, the HTTP port and a plaintext gRPC port
  answer each request with a `307` redirect to the HTTPS port, also from loopback and with auth
  off. gRPC clients do not follow it. To use gRPC there, set `grpc_certificate` and connect to the
  gRPC port with `https://`.
- `http3_enabled: true` needs `https_certificate` and a QUIC library. It is off by default.
- Other environment variables the server reads: `CAMUS_THREADPOOL_MIN_THREADS`,
  `CAMUS_LOG_LEVEL`, `CAMUS_LOG_LEVEL_KAHUNA`, `CAMUS_LOG_LEVEL_KOMMANDER`,
  `CAMUS_LOG_LEVEL_GRPC`, `CAMUS_LOG_FILTERS`. `DOTNET_gcServer` is a .NET runtime setting.
- The server logs each transaction commit and rollback at `Debug` under
  `CamusDB.Core.Transactions.KvTransactionsManager`. The development settings hide these lines. To
  see them, start the server with
  `CAMUS_LOG_FILTERS=CamusDB.Core.Transactions.KvTransactionsManager=Debug`.

## Storage backends

The `kahuna` section selects the storage engine. Both keys need a restart. Choose them before you
create data.

```yaml
kahuna:
  storage: solarium                # key-value store: memory, sqlite, rocksdb, or solarium
  wal_storage: solarium            # Raft log: memory, sqlite, rocksdb, or solarium
  solarium_environment: default    # default, or io_uring on Linux only
```

- The default for both keys is `rocksdb`.
- A node on Solarium needs no native RocksDB library. No extension assembly is necessary.
- Solarium does not read RocksDB files, and RocksDB does not read Solarium files. To change engine
  on a node with data, dump the data and reimport it.
- Every node of a cluster must use the same `storage` and `wal_storage`.
- The `rocksdb_*` and `wal_shard_*` keys do not apply to Solarium. The exceptions are
  `rocksdb_shared_memory_budget_mb` and `rocksdb_shared_memtable_budget_mb`, which size its shared
  cache and memtable budget.
- A backup bootstrap (`pitr_bootstrap_from`) still needs RocksDB for the store and the Raft log.
- `io_uring` stops the node from starting where the kernel cannot create a ring.

### Storage damage and lost log entries

- With RocksDB or Solarium, a store that detects damage stops serving data. The node gives up
  leadership and does not run for leader. It does not rewrite the damaged files.
- A read that reports `CADB0837 StorageCorrupted` failed. It did not find zero rows. Do not retry
  it as a transaction conflict. Monitor with `GET /v1/cluster/health` (see `local-cluster.md`).
- SQLite has no page checksums, and its WAL replay can stop at a damaged frame. Its Raft metadata
  uses `synchronous=NORMAL` whatever `kahuna.wal_sync_writes` says.
- A healthy endpoint alone does not prove that every stored byte is intact.

`kahuna.raft_lost_acknowledged_entries_policy` (restart only) controls a replica that finds,
after a restart, that it lost log entries it had acknowledged:

| Value | Behavior |
| --- | --- |
| `quarantine` (default) | The replica does not vote or campaign until its leader repairs it. With one replica there is no peer to repair from: the partition stays leaderless and logs a Critical message. |
| `accept_and_log` | Accepts and logs the loss, and turns off this safety fence. It does not restore entries. With one replica the loss is permanent. |

The policy is separate from repairing damaged storage or restoring a backup.

## Inline C# functions, procedures, and triggers

The three creation features are off by default. Turn each on separately:

```yaml
inline_functions_enabled: true
inline_procedures_enabled: true
inline_triggers_enabled: true
```

- Restart after a change. Use the same value on every node (cluster scope).
- A feature that you turn off blocks new definitions only. Existing functions and procedures still
  run, and existing triggers still fire.
- Budget keys (restart only): `inline_function_call_timeout_ms` (`1000`),
  `inline_function_allocation_limit_bytes` (16 MiB), `inline_function_array_limit` (`1048576`),
  `inline_function_source_limit_bytes` (`65536`), `inline_function_compile_timeout_ms` (`10000`,
  node), `inline_function_compile_concurrency` (`2`, node), `max_inline_functions_per_database`
  (`256`).
- `max_inline_definitions_per_user_per_minute` (`60`) is a runtime setting. It limits the inline
  `CREATE [OR REPLACE] FUNCTION` and `CREATE TRIGGER ... LANGUAGE csharp` statements of one user who
  is not a superuser, per minute on a node. The next one returns `CADB0848`.
- Inline bodies run inside the server process. Configure a process heap hard limit as the memory
  backstop.
- Use the `camusdb-csharp-extensions` skill for the SQL and the C# rules.

## Request resource limits

These limits bound what one client request can cost a node. A value of `0` or less disables a limit.
All are runtime settings, and a change applies to the next request.

| Setting | Default | Bounds | Refusal |
| --- | --- | --- | --- |
| `statement_timeout_ms` | `0` (off) | Execution time of one SQL statement, cluster-wide | `CADB0562` |
| `max_buffered_result_rows` | `1000000` | Rows in one buffered response | `CADB0556` |
| `max_buffered_result_bytes` | `268435456` (256 MiB) | Estimated memory of one buffered response | `CADB0556` |
| `max_statement_bytes` | `8388608` (8 MiB) | Inline SQL text sent to the parser | `CADB0557` |
| `max_open_explicit_transactions` | `10000` | Explicit transactions open on this node | `CADB0558` |
| `max_client_connections` | `10000` | HTTP, HTTPS, and gRPC client connections on this node | Connection closed |
| `max_databases` | `10000` | Databases in the registry | `CADB0408` |
| `cluster_activity_max_concurrent_fan_outs` | `8` | `SHOW CLUSTER QUERIES` and `CONNECTIONS` running at one time | `CADB0558` |

- `CADB0556` rolls back the statement, including a write with `RETURNING`. Use a streaming transport
  (`/execute-sql-query-stream` or the gRPC query stream), or page with `LIMIT` and `OFFSET`.
- Bound parameter values do not count toward `max_statement_bytes`. Bind the values of a large `INSERT`.
- Retry `CADB0558` after a back-off. Autocommit statements do not count as explicit transactions.
- `statement_timeout_ms` applies from the next statement. A timed-out autocommit statement rolls
  back. In an explicit transaction, roll back before you retry. A commit and schema DDL, such as an
  index backfill, can run past the deadline. Each automatic retry of a Serializable autocommit
  statement gets a new deadline.
- `max_tables_per_statement` (`64`, runtime) limits the tables one statement reads, including
  subqueries and view bodies. Over it, the statement returns `CADB0564`.
- These limits are node resource bounds. There is no per-client rate limit.

## Spill to disk

Spill is on by default on the server (`spill_enabled: true`). A large sort, join, grouping, or
`DISTINCT` works in memory until it passes `spill_threshold_rows` (`500000`) or
`spill_threshold_bytes` (256 MiB). Then it writes temporary files under
`{data_dir}/tmp/spill/`.

- `spill_max_total_bytes` (8 GiB) caps the spill files of one node. A statement that would exceed
  it fails. Keep that much free space next to the data of a dev node.
- All spill keys are runtime settings with `node` scope.
- To measure the in-memory path, set `spill_enabled: false`. With spill off, a hash-join build
  above `hash_join_max_build_rows` or `hash_join_max_build_bytes` uses a nested-loop join.
- The browser playground has no spill to disk.

## Inspect the resolved configuration

```sql
SHOW VARIABLES;
SHOW VARIABLES LIKE 'slow_query_%';
```

Columns: `variable`, `value`, `type`, `default`, `source`, `mutability`, `scope`.
`source` is `default`, `config`, `env`, `cli`, or `cluster`.
The `LIKE` match is case-sensitive; names are lowercase. It uses the query wildcards and escapes:
`_` matches one character, so write `SHOW VARIABLES LIKE 'ttl\_%'` for a literal underscore.

- The output shows effective values, not the text of `config.yml`. A key you commented out can take
  its value from another layer or from the node's default. A key that an environment variable or a
  flag overrode shows the override.
- The `default` column is the value this node uses when no layer sets the key. It can depend on the
  mode: `initial_partitions` shows `1` on a standalone node and `3` in cluster mode.
- The `kahuna.*` rows show the values the embedded storage engine uses. Their defaults can depend on
  other settings, such as `memory_profile` and the machine memory. A field that the engine resolves
  at startup, or an optional field with no default, can still show `NULL`.
- SQL `NULL` in `value` means an unset field. It is not an empty string.
- Secrets are masked: `bootstrap_superuser_password`, `access_token_server_key`, and `node_secret`
  render as `********` when set, and as empty when not. `kahuna.backup_mac_key_file` shows its path.
- It omits deployment and topology keys, such as `mode`, `node_name`, the ports, and `peers`. It
  also omits the certificate paths, such as `https_certificate`, and the `diagnostics:` section.
  Read the configuration file or the startup banner.
- It does not list computed values, such as the effective spill threshold. It lists the settings
  that produce them.
- It is node-local. Run it against each node to compare a cluster.
- With auth on, it needs a superuser or `MONITOR`. Other users get `CADB0517`. With auth off, anyone
  may run it.
- It is read-only. There is no `SET GLOBAL` and no session variable. Use `SET CLUSTER SETTING`.

## Runtime cluster settings

```sql
SET CLUSTER SETTING default_isolation_level = read_committed;
SET CLUSTER SETTING query_tracing_enabled = true;
SHOW CLUSTER SETTINGS;
SHOW CLUSTER SETTINGS LIKE 'ttl_%';
RESET CLUSTER SETTING default_isolation_level;
```

- A `runtime` key applies at the next statement, transaction start, or background pass. No restart.
- A `restart` key fails with `CADB0400`. Edit the file and restart.
- `transaction_idle_timeout_ms`, `transaction_reaper_interval_ms`, and the
  `query_result_cache_*` tuning keys are runtime keys. `query_result_cache_enabled` is a `restart`
  key.
- A few runtime keys do not take effect at once. For example, `ttl_span_lease_ms` and
  `ttl_span_lease_renew_interval_ms` need a restart, and a `SET CLUSTER SETTING` value does not
  reach the REST prepared-statement keys (`rest_*`, `prepared_statement_*`,
  `max_prepared_statement_bytes`). Set those in `config.yml`.
- `scope = node` keys may differ through each node's `config.yml`. A cluster setting still applies
  to every node and overrides the file.
- Values use `config.yml` spelling: lowercase booleans, plain numbers, enum tokens with
  underscores and no quotes. A duration is a whole number of milliseconds, or of seconds when the key
  name ends in `_seconds`.
- Any node accepts the statement. It commits through Raft and applies everywhere.
- Superuser only while auth is on (`CADB0517` otherwise). Anyone may run it while auth is off.

| Mistake | Error |
| --- | --- |
| Unknown key | `CADB0400` unknown cluster setting |
| `restart` key, e.g. `data_dir` or `kahuna.*` | `CADB0400` restart-bound |
| Value of the wrong type | `CADB0400`, names the key |
| Cross-field invariant broken | `CADB0600` `InvalidConfig` |

## Authentication environment

| Variable | Required | Meaning |
| --- | --- | --- |
| `CAMUSDB_AUTH_ENABLED` | yes | `true` enables auth. Any other value keeps it off. |
| `CAMUSDB_AUTH_TOKEN_KEY` | with auth | At least 32 bytes. Same on every node. |
| `CAMUSDB_BOOTSTRAP_USER` | first start | First superuser, used only while no user exists. |
| `CAMUSDB_BOOTSTRAP_PASSWORD` | first start | Its initial password. |
| `CAMUSDB_NODE_SECRET` | cluster with auth | At least 32 bytes when set. Same on every node. |

- There is no default user and no default password.
- Auth secrets are read from the environment only. Do not put them in YAML.
- `require_tls_when_auth_enabled` is not a secret. It belongs in YAML or on the CLI.
- The startup fails when `CAMUSDB_AUTH_TOKEN_KEY`, or a set `CAMUSDB_NODE_SECRET`, is shorter than
  32 bytes. On a single node, the node secret is optional.
- Do not create users while auth is off. They count as existing users, so the first start with auth
  skips the bootstrap. Then no user is a superuser, and no warning is logged. To recover, restart
  with auth off, drop those users, and start again with the bootstrap values. Create the other
  users as the bootstrap superuser.
- With auth on, a plaintext request from another host returns `CADB0519` (HTTP 400), also when it
  carries no credential. Loopback requests are allowed.
- A user name has a maximum of 255 characters.

### Auth on a multi-node cluster

A node with auth on and at least one entry in `peers` also needs mutual TLS between nodes. Without
it, the node refuses to start. A one-node setup does not need it. Set this on every node:

```yaml
mode: cluster
raft_certificate: /etc/camusdb/tls/node.pfx
raft_mutual_tls_enabled: true
raft_peer_ca: /etc/camusdb/tls/ca.crt
```

- The certificate must allow both server and client authentication: the `clientAuth` extended key
  usage, or no extended key usage. The PKCS#12 file has no password.
- Use a CA that signs only this cluster's nodes. The node accepts every certificate it signed.
  Revocation is not checked.
- A new certificate takes a restart.
- With mutual TLS on, the node-to-node gRPC services answer only a verified peer on the Raft port.

### Auth with the Docker image

The server exempts only loopback callers from the TLS rule. It checks the client IP that it
sees. A request through a Docker-published port usually arrives from a bridge address, not
loopback. Expect `CADB0519` over plain `http://` to a container with auth on.

Options, best first:

1. Run the node with the dotnet tool for auth tests. `localhost` is then real loopback.
2. Serve HTTPS with a certificate (`https_certificate`, port `7141`).
3. For a local-only container, disable the TLS check through a mounted config file. Bind the
   port to `127.0.0.1`. Never do this for a node that other clients can reach.

```bash
cat > ./camus-auth.yml <<'YAML'
require_tls_when_auth_enabled: false
YAML

docker run --rm \
  -p 127.0.0.1:5095:5095 -p 127.0.0.1:5096:5096 \
  -v camus-data:/data \
  -v "$PWD/camus-auth.yml:/etc/camusdb/config.yml:ro" \
  -e CAMUS_CONFIG_PATH=/etc/camusdb/config.yml \
  -e CAMUSDB_AUTH_ENABLED=true \
  -e CAMUSDB_AUTH_TOKEN_KEY="$CAMUSDB_AUTH_TOKEN_KEY" \
  -e CAMUSDB_BOOTSTRAP_USER=admin \
  -e CAMUSDB_BOOTSTRAP_PASSWORD="$CAMUSDB_BOOTSTRAP_PASSWORD" \
  camusdb/camusdb:latest
```

Keep `CAMUSDB_AUTH_TOKEN_KEY` stable across restarts of the same data volume.

### Login over HTTP

```http
POST /login
Content-Type: application/json

{ "user": "admin", "password": "secret" }
```

The response holds `token`, `expiresAtUnixMs`, and `expiresInSeconds`. Send
`Authorization: Bearer <token>` on later requests. `POST /logout` revokes it. gRPC clients
use the `CamusAuth` service and the `authorization` metadata key.

A refused login returns `CADB0518`. A rate-limit refusal gives the time until the window resets:
`Retry-After` in seconds over HTTP, `camus-retry-after-ms` over gRPC. A refusal because the password
checks are busy does not change the rate counters. Retry it after a short random delay.

### Privileges

`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `CREATE TABLE`, `DROP`, `ALTER`, `INDEX`, `CREATE`,
`MONITOR`, `ALL PRIVILEGES`. Scopes: `*.*`, `db.*`, `db.table`. `EXECUTE` is separate: you grant it
on a named routine or extension.

- `CREATE TABLE` also covers views, materialized views, and sequences. `CREATE` covers inline C#
  functions and procedures. `DROP` covers tables. Creating or dropping a database needs a superuser.
- `MONITOR` is valid on `*.*` only. It reads the server diagnostics and the catalog metadata, and no
  rows: `SHOW ENGINE STATS`, `SHOW VARIABLES`, `SHOW SLOW QUERIES`, `SHOW STATEMENT STATS`, index
  usage, `SHOW PARTITIONS`, and the activity of all users. It shows literals of other users as `?`.
  `ALL PRIVILEGES` does not include it.
- `EXECUTE`: `GRANT EXECUTE ON PROCEDURE app.restock TO app;`, also `ON FUNCTION` and
  `ON EXTENSION`. A superuser or the owner of an inline routine grants it. `PUBLIC` can call
  functions by default, but not procedures. See the `camusdb-csharp-extensions` skill.
- A read needs `SELECT` on every table it touches, including joins and subqueries.
- `SELECT ... FOR UPDATE` also needs `UPDATE` on its table.
- A write with `RETURNING` also needs `SELECT`.
- `INSERT ... ON CONFLICT DO UPDATE` and `UPSERT` also need `UPDATE`. `ON CONFLICT DO NOTHING` needs `INSERT` only.
- `CREATE TRIGGER` and `DROP TRIGGER` need `ALTER`. `CALL` needs `EXECUTE` on the procedure. The
  `EXTENSION` statements need a superuser.
- `TRUNCATE` needs `DELETE` and `DROP`.
- Database lifecycle DDL and user management need a superuser. So do the HTTP routes `/create-db`,
  `/drop-db`, and `/close-db`.
- `GRANT` cannot create a superuser. Only the bootstrap does.
- `REVOKE` removes a privilege at the matching scope only. A `REVOKE` that removes nothing succeeds
  with a warning that names the broader grant that still gives the privilege. Check the result with
  `SHOW GRANTS FOR`.
- The cluster setting statements need a superuser. `MONITOR` is not sufficient for them.
- Grant changes apply within the 1-second authorization cache TTL. `FLUSH PRIVILEGES` is rarely needed.
- `SHOW TABLES` and `SHOW TABLES FROM db` list only the tables the caller can reach. A database the
  caller cannot see reports `DatabaseDoesntExist`.

## Validation errors

Startup fails with `InvalidConfig` for: unknown `mode`, unknown `memory_profile`, a port
outside 1 to 65535, `http_peers` count different from `peers` count, a `peers` entry equal to
the node's own `raft_host:raft_port`, an unknown `kahuna` key, an invalid
`kahuna.solarium_environment`, an invalid `kahuna.raft_lost_acknowledged_entries_policy`
(expected `quarantine` or `accept_and_log`), and other invariant breaks listed in the configuration docs.

Two more checks refuse the start with the same code (`CADB0600`): a `key_range_sharding` value that
disagrees with the recorded mode, and auth on with peers and no mutual TLS.
