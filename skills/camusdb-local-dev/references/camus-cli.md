# camus-cli reference

Source: https://camusdb.github.io/docs/camus-cli

`camus-cli` is the SQL shell for CamusDB. Install or update it:

```bash
dotnet tool install --global CamusDB.SqlSh
dotnet tool update --global CamusDB.SqlSh
dotnet tool update --global CamusDB.SqlSh --no-http-cache   # an update misses a new version
```

NuGet caches feed responses for up to 30 minutes. `--no-http-cache` reads the feed again. Check
the installed version with `camus-cli -v`.

## Syntax

```text
camus-cli [database] [options]
camus-cli workload <init|run> <bank|northwind|factory|tpcc|tpcb> [options]
```

## Connection

Without `-c`, the shell tries these in order. The banner shows the endpoint and the transport.

```text
Endpoint=http://localhost:5096;Database=<database>;Protocol=grpc
Endpoint=http://localhost:5095;Database=<database>;Protocol=rest
```

- `-c` takes the connection string keys of the .NET driver. `Endpoint` is required.
- No `Protocol=` in `-c`: the shell tries gRPC, then REST, against the given endpoint.
- `Protocol=grpc` or `Protocol=rest`: the shell uses only that protocol. No fallback.
- No `Database=`: the shell starts with no selected database.
- The shell connects at startup. If it cannot reach any endpoint, it fails at once.
- `Endpoint` can be a comma-separated list of the nodes of a cluster. See "Connect to a cluster".

```bash
camus-cli -c "Endpoint=http://localhost:5095;Database=mydb;Protocol=rest"
camus-cli -c "Endpoint=http://localhost:5096;Database=mydb;Protocol=grpc"
camus-cli -c "Endpoint=https://node1:5096,https://node2:5096,https://node3:5096;Database=mydb;Protocol=grpc"
```

### Connect to a cluster

Give the shell several nodes, and it continues to work when one stops.

- At startup, it connects to the first node that answers. Then it sends the statements to the nodes
  in turn.
- If it cannot reach a node, it prints a warning, sends the statement to the next node, and skips
  the stopped node for 30 seconds.
- On a cluster with a Raft certificate, the gRPC port uses TLS. Write its address with `https://`.

| Situation | Result |
| --- | --- |
| The node stops during an open transaction on it | The transaction is rolled back. Run it again from `BEGIN`. |
| The node stops while it runs a statement | The shell does not send the statement again. The node may have run it, so check the data before you repeat a write. |
| The other nodes elect a new leader | A statement can return `CADB0504`. Run it again. |

Extra connection-string keys shown in the docs:

| Key | Meaning |
| --- | --- |
| `User`, `Password` | Credentials. A flag overrides the same key. |
| `MaxAutoPrepare` | Number of auto-prepared statements kept. `0` turns auto-prepare off. |
| `AutoPrepareMinUsages` | Executions before a statement is prepared. |
| `BackupEndpoint` | HTTP endpoint for `backup` commands. Needed when `-c` sets `Protocol=grpc`. With a node pool, point `backup coordinated` at the coordinator. |
| `BackupTimeout` | Backup request timeout in seconds. Default `300`. |

## Options

| Option | Description |
| --- | --- |
| `[database]` | Optional database name. |
| `-c`, `--connection-source` | Full connection string. |
| `-e`, `--execute` | Run SQL, one statement or several separated by `;`, then exit. |
| `-f`, `--file` | Run a `.sql` file and exit. Stops at the first error, exit status `1`. `-f -` reads stdin. |
| `--format` | `table` (default), `json`, or `yaml`, for `-e` and `-f`. |
| `-u`, `--user` | User to authenticate as. |
| `-p`, `--password` | Password. Bare `-p`, or `-u` without `-p`, prompts without echo. |
| `--token` | Use an existing bearer token. The shell does not renew it. |
| `--allow-insecure-credentials` | Allow credentials to a non-local `http://` endpoint. Prints a warning. |
| `--read-only` | Refuse statements that can change data or the server (see below). |
| `--no-history` | Do not load or save history. |
| `--tui` | Full-screen mode: catalog, editor, and results panes. |
| `--force-rich` | Force the rich editor on an unrecognized terminal. |
| `--diagnose-terminal` | Print terminal detection details and exit. |
| `-h`, `--help` / `-v`, `--version` | Help and version. |

| Environment variable | Default for |
| --- | --- |
| `CAMUS_USER` | `-u` |
| `CAMUS_PASSWORD` | `-p`. Keeps the password off the process command line. |
| `CAMUS_ACCESS_TOKEN` | `--token` |
| `CAMUS_FORCE_RICH` | `1`, `true`, or `yes` forces the rich editor. |

`camus-dump` reads other names: `CAMUSDB_PASSWORD` and `CAMUSDB_ACCESS_TOKEN`.

## Shell commands (not server SQL)

The prompt is `camus>`. A continued statement shows `   ->`. All other text goes to the server.

| Command | Description |
| --- | --- |
| `use <database>` | Switch database. The database must exist. Blocked inside a transaction. |
| `\d [name]`, `\d+ [name]` | List relations, or describe one. `\d+` adds comments, `WITH` options, view definitions, and trigger bodies. |
| `\dt`, `\dv`, `\dm`, `\ds`, `\di [pattern]` | List tables, views, materialized views, sequences, or indexes. Letters combine: `\dtv`. |
| `\df [pattern]`, `\df+ [pattern]` | List inline functions. `\df+` adds the compile state on this node and the `CREATE FUNCTION`. |
| `\l` | List databases. |
| `source <file> [--force]` | Stream a SQL file. Stops at the first error unless `--force`. |
| `\export csv\|json\|yaml [to <file>] <query>` | Write query rows to a file. |
| `\plan [flow\|table]` | Draw `EXPLAIN` as a flow diagram (default) or print the raw plan rows. |
| `show prepared [sql]`, `\prepared` | Show auto-prepared statements. |
| `backup ...` | Backup administration (see below). |
| `clear` | Clear the screen. |
| `help`, `\h`, `\?`, `?`, `/help` | List the shell commands. |
| `exit`, `quit`, `\q`, `/quit`, `/exit` | Exit. Blocked inside a transaction. |

- A `/` prefix works like `\` for `\d`, `\df`, `\l`, `\plan`, and `\export`.
- `\d` patterns accept `*` and `?` and ignore case. A name in backticks matches exactly. The `\d`
  commands need a current database and print tables only. A program should read the `SHOW`
  statements instead.
- `\export` without `to <file>` names the file after the first table plus a timestamp. An existing
  file is replaced. A failed query does not change the target file.
- `use` and `source` also work inside `-e`, `-f`, and script files. In a script, end a shell
  command such as `\plan table` with `;`. Without it, the shell reads the next statement as part
  of the command.

## Scripts and output

```bash
camus-cli app -f schema.sql
cat schema.sql | camus-cli app -f -
camus-cli app -f seed.sql -e "select count(*) from users"     # file runs first
camus-cli app -e "SELECT * FROM users\G"                       # vertical output
camus-cli app -e "select id, name from users" --format json | jq '.[].name'
```

- With the table format, stdout starts with the version line, such as `CamusDB SQL Shell 0.19.1`.
  Use `--format json` or `yaml` for output that holds only rows. A failed statement exits with `1`.
- The shell splits statements at `;`. It ignores `;` inside quotes, backticks, dollar-quoted
  bodies (`$$ ... $$`, `$tag$ ... $tag$`), and `--` or `/* */` comments.
- `#` starts a comment only before the first token of a statement. After it, `#` is an operator,
  so `SELECT 1 # note` returns `CADB0406`. Use `--` for a trailing comment.
- Files stream. A dump larger than RAM works. At the first failed statement, `-f` prints the file and
  the line where that statement starts, such as `schema.sql:42`. Then it prints the error.
- JSON: one array of objects per result set; no rows writes `[]`. YAML: one sequence per result
  set, separated by `---`. DDL writes no document. Status lines and errors go to stderr.
- JSON types: `NUMERIC` is a string, `BYTES` is base64, `INTERVAL` is ISO-8601, `NULL` is null,
  and `NaN` and infinities are strings. In the table format, `BYTES` prints as an `x'...'` literal.
- An error shows its code and message, with a `^` under the position when the message gives one.
  `CADB0560` and `CADB0561` add the `SET CLUSTER SETTING` statement that raises the limit.
- A failure inside an open transaction stops a `source` file even with `--force`. The server ends
  that transaction.

## Read-only mode

`camus-cli app --read-only` sends only reads: `SELECT`, `WITH` queries, set operations,
`EXPLAIN`, `SHOW`, `DESC`, `DESCRIBE`, the transaction statements, the shell commands, and
`backup list`, `backup chain`, and `backup gc preview`.

- It refuses a write hidden after `WITH`, a locking read (`FOR UPDATE`, `FOR SHARE`), `nextval`
  and `setval`, and `ANALYZE <table>`. It also refuses statements it does not recognize.
- A refused statement does not reach the server, and an open transaction continues. With `-e` or
  `-f`, the script stops with exit status `1`.
- The check runs in the shell. It does not read C# function bodies. It prevents mistakes, but it
  is not a security boundary. Use a server account with read privileges only for that.

## Transactions

```sql
begin;            -- or: start transaction;
commit;
rollback;
```

- Only one transaction at a time.
- If a statement in the transaction fails, the transaction ends. This also applies to a failed
  `commit` or `rollback`.

## Full-screen mode (`--tui`)

| Key | Action |
| --- | --- |
| `Tab` / `Shift+Tab` | Move between panes |
| `Ctrl+R` / `F5` / `Shift+Enter` | Run the statement at the cursor |
| `Ctrl+G` / `F6` | Run every statement in the editor |
| `Esc` | Cancel the running query, or close the help |
| `Ctrl+C` | Cancel the running query. When idle, quit. |
| `F1` | Show all keys |
| `F2` | Toggle the 500-row display cap (not a SQL `LIMIT`) |
| `F4` | Reload the catalog |
| `Ctrl+T` / `Ctrl+D` | Open or close a tab (up to 9 tabs) |
| `Ctrl+O`, `F8` / `F7` | Next or previous tab. `Alt+1` to `Alt+9` go to a tab. |
| `Ctrl+S` | Save the text of all tabs |
| `Ctrl+Q` | Quit |

- All tabs share one connection, so the current database and an open transaction apply to all
  tabs. With a transaction open, `Ctrl+Q` and `Ctrl+C` ask before they roll back and quit.
- The catalog reloads after DDL in this session. Press `F4` to see other sessions' changes.
- `backup` commands do not run inside `--tui`. The mode needs an ANSI terminal.

## Authentication

```bash
camus-cli app -u app                         # prompt for password
CAMUS_USER=app CAMUS_PASSWORD=... camus-cli app
camus-cli app --token "$CAMUS_ACCESS_TOKEN"
```

- The shell refuses credentials to a non-local `http://` endpoint. It returns `CADB0519` before
  the password leaves the machine. Use `https://`.
- A statement with a password, such as `CREATE USER ... IDENTIFIED BY` or `ALTER USER`, is kept
  out of the on-disk history.

## Backup commands

```text
backup full | incremental <parent-id> | coordinated | list | chain <leaf-id> | gc preview | gc
backup restore <leaf-backup-id> to '<folder>' [at '<UTC time>']
```

- Backups are node-wide and need `kahuna.backup_dir`. Otherwise `CADB0700`.
- They need a superuser with auth on. With auth off, only a loopback caller may run them.
- `backup restore` writes a backup chain to a new directory on the server. The running server does
  not change. For the full procedure, use the `camusdb-migrations-and-recovery` skill or
  https://camusdb.github.io/docs/backup-and-restore.

## History

The shell saves the last 2,000 statements at exit and on `Ctrl+C`. Only your user can read the file.

| Platform | Path |
| --- | --- |
| `XDG_STATE_HOME` set | `$XDG_STATE_HOME/camusdb/history.json` |
| Linux and macOS | `~/.config/camusdb/history.json` |
| Windows | `%LOCALAPPDATA%\camusdb\history.json` |

The TUI saves the text of its tabs to `tui-tabs.json` in the same directory.

## Terminal detection

The rich editor and `--tui` need an interactive ANSI terminal. On a terminal with an unknown
`TERM`, the shell uses a simple prompt. Run `camus-cli --diagnose-terminal`, then use
`--force-rich`, `CAMUS_FORCE_RICH=1`, or a known `TERM` such as `TERM=xterm-256color`.

## Workload subcommand

| Option | Default |
| --- | --- |
| `-c`, `--connection-source` | gRPC `localhost:5096`, then REST `localhost:5095` |
| `--database` | `demo` |
| `--rows` | `1000` (accounts for `bank`/`tpcb`, warehouses for `tpcc`) |
| `--concurrency` | `64` (workers for `run`, writers for `init`) |
| `--duration` | `60` seconds |
| `--locking` | `optimistic` (or `pessimistic`) |
| `--isolation` | `serializable` (or `read-committed`) |
| `--no-prepare` | off |
| `-u`, `-p`, `--allow-insecure-credentials` | as above |

```bash
camus-cli workload init tpcc --database tpcc --rows 1
camus-cli workload run tpcc --database tpcc --concurrency 4 --duration 120
```
