# CamusDB MCP server reference

Sources: https://camusdb.github.io/docs/mcp-server and the `camusdb-mcp` repository
documentation (https://github.com/camusdb/camusdb-mcp).

The MCP server exposes a CamusDB node or cluster to an AI agent through typed MCP tools. It
speaks MCP over stdio. The MCP client starts the process; you do not run it by hand. It talks
to CamusDB through the `CamusDB.Client` package. With no `Protocol=` key, that client uses REST.

## Prerequisites

- A running CamusDB server that the client machine can reach.
- The .NET 10 SDK.
- A clone of `https://github.com/camusdb/camusdb-mcp`.

## Build

```bash
git clone https://github.com/camusdb/camusdb-mcp
cd camusdb-mcp
dotnet build camusdb-mcp.sln
```

Binary: `CamusDB.Mcp/bin/Debug/net10.0/CamusDB.Mcp`. The repository documentation also shows
`dotnet run --project /path/to/camusdb-mcp/CamusDB.Mcp` as the command. It builds the server at
each start.

## Environment variables

| Variable | Default | Meaning |
| --- | --- | --- |
| `CAMUS_MCP_CONNECTION_STRING` | none | Full connection string, e.g. `Endpoint=http://localhost:5095;Database=mydb;Timeout=30`. When set, `CAMUS_MCP_ENDPOINT` is ignored. |
| `CAMUS_MCP_ENDPOINT` | `http://localhost:5095` | Endpoint, or a comma-separated list of nodes. |
| `CAMUS_MCP_DEFAULT_DATABASE` | none | Database for a tool call that omits `database` or leaves it empty. Also read from `Database=`. |
| `CAMUS_MCP_TIMEOUT_SECONDS` | `10` | Timeout of one statement. Applies only with `CAMUS_MCP_ENDPOINT`. |
| `CAMUS_MCP_MAX_ROWS` | `1000` | Maximum rows a tool returns. |
| `CAMUS_MCP_USER` | none | CamusDB user. |
| `CAMUS_MCP_PASSWORD` | none | Its password. Exchanged once for a bearer token. |
| `CAMUS_MCP_ACCESS_TOKEN` | none | A bearer token from elsewhere. Used verbatim; never renewed. |
| `CAMUS_MCP_TOKEN_LIFETIME_SECONDS` | `600` | Fallback token lifetime when the server reports none. |

Pair the scheme with the port: `http://host:5095`, or `https://host:7141`. A node has no HTTPS
listener without `https_certificate`.

Credential precedence: a `CAMUS_MCP_*` credential variable replaces the matching connection-string
key (`User`, `Password`, `AccessToken`, `TokenLifetime`) and its aliases, such as `Uid` and `Pwd`.

The `database` argument of a tool wins over `CAMUS_MCP_DEFAULT_DATABASE`. Without either, a tool
that needs a database returns `CADB0400`. `select_query` also runs with no database, for a
statement such as `SHOW DATABASES`. The default database does not limit the agent: a call can name
any database the MCP user can reach. Limit access with grants.

## Client configuration

All clients need the same two things: the `command` (the built binary) and the `env` block.

Generic `mcpServers` JSON. Claude Code reads it from `.mcp.json` in the project root
(shown in the camusdb-mcp documentation). Claude Desktop uses the same shape in
`claude_desktop_config.json`.

```json
{
  "mcpServers": {
    "camusdb": {
      "command": "/path/to/camusdb-mcp/CamusDB.Mcp/bin/Debug/net10.0/CamusDB.Mcp",
      "env": {
        "CAMUS_MCP_ENDPOINT": "http://localhost:5095",
        "CAMUS_MCP_DEFAULT_DATABASE": "app_agent"
      }
    }
  }
}
```

Without a prebuild (from the camusdb-mcp documentation):

```json
{
  "mcpServers": {
    "camusdb": {
      "command": "dotnet",
      "args": ["run", "--project", "/path/to/camusdb-mcp/CamusDB.Mcp"],
      "env": {
        "CAMUS_MCP_ENDPOINT": "http://localhost:5095",
        "CAMUS_MCP_DEFAULT_DATABASE": "app_agent"
      }
    }
  }
}
```

The CamusDB docs do not show Codex or Cursor files. These are those clients' own formats.
Check the client's MCP documentation if a field is rejected.

- Cursor: the same `mcpServers` JSON, in `.cursor/mcp.json` (project) or `~/.cursor/mcp.json`.
- Codex: a TOML table in `~/.codex/config.toml`:

```toml
[mcp_servers.camusdb]
command = "/path/to/camusdb-mcp/CamusDB.Mcp/bin/Debug/net10.0/CamusDB.Mcp"

[mcp_servers.camusdb.env]
CAMUS_MCP_ENDPOINT = "http://localhost:5095"
CAMUS_MCP_DEFAULT_DATABASE = "app_agent"
```

## Authenticated server

```json
{
  "mcpServers": {
    "camusdb": {
      "command": "/path/to/camusdb-mcp/CamusDB.Mcp/bin/Debug/net10.0/CamusDB.Mcp",
      "env": {
        "CAMUS_MCP_ENDPOINT": "https://camus.internal:7141",
        "CAMUS_MCP_DEFAULT_DATABASE": "analytics",
        "CAMUS_MCP_USER": "mcp",
        "CAMUS_MCP_PASSWORD": "app-secret"
      }
    }
  }
}
```

Create the user from a superuser session. User and grant management is not an MCP tool.

```sql
CREATE USER mcp IDENTIFIED BY 'app-secret';
GRANT SELECT ON analytics.* TO mcp;
```

- Over `http://localhost`, loopback is exempt from the TLS rule. Elsewhere, use `https://`.
- Prefer user and password for a long session; the client renews the token.
- An access token fails with `CADB0516` after it expires or is revoked.
- Treat the client config file as a secret when it holds a password or token.

| Code | Meaning |
| --- | --- |
| `CADB0516` | Credentials absent, wrong, expired, or revoked. Fix the env and restart the client. |
| `CADB0517` | Missing privilege. Grant access to the database or table. |
| `CADB0518` | Login rate limit, or the limit on concurrent password verifications. Wait. |
| `CADB0519` | Plaintext endpoint on another host. Use `https://`, or a trusted proxy that ends TLS. |

A failed tool call returns `isError: true` with the code and message, for example
`An error occurred invoking 'select_query': CADB0517: ...`. For the codes above, the message ends
with `Hint:` and what to do. The server also logs each failed call on stderr.

## Tools

The docs list 25 tools. Each call uses a new connection in autocommit mode, so a transaction never
continues from one call to the next.

| Tool | Kind | Notes |
| --- | --- | --- |
| `list_databases` | schema | |
| `list_tables` | schema | |
| `list_views` | schema | Views and materialized views, with populated state and last refresh |
| `list_sequences` | schema | `SHOW SEQUENCES` |
| `list_branches` | schema | Branches of a database |
| `list_ancestors` | schema | Parents of a branch, nearest first |
| `list_indexes` | schema | Omits indexes still being built |
| `get_table_schema` | schema | `SHOW COLUMNS` |
| `list_functions` | schema | Inline C# functions, from `SHOW FUNCTIONS` |
| `list_triggers` | schema | Triggers of a database, or of one table with `table` |
| `show_create` | schema | `kind`: `table` (default), `view`, `materialized_view`, `sequence`, `function`, or `trigger` (also needs `table`). `withoutIndexes: true` omits secondary indexes. |
| `get_table_statistics` | schema | `SHOW STATISTICS FOR TABLE` |
| `get_statement_stats` | diagnostic | Statement statistics. Collection is off by default. |
| `get_slow_queries` | diagnostic | The slow query log, newest first. The log is off by default. |
| `get_index_usage` | diagnostic | Index usage of a database, or of one table |
| `list_running_queries` | diagnostic | A superuser or a user with `MONITOR` sees all. Other users see only their own. `cluster: true` shows all nodes. |
| `list_connections` | diagnostic | `cluster: true` shows all nodes. |
| `get_engine_stats` | diagnostic | Engine metrics of the node |
| `get_settings` | diagnostic | `SHOW VARIABLES` and the cluster settings. Reads only. |
| `list_extensions` | diagnostic | C# extensions the node loaded |
| `select_query` | query | `SELECT`, `SHOW`, `DESCRIBE`, set operations, `WITH`, and `WITH RECURSIVE`. `@name` parameters. `maxRows` lowers the cap; `truncated: true` means more rows exist. |
| `explain_query` | query | `EXPLAIN`; adds the keyword when missing. `mode`: `plan` (default), `logical`, `physical`, `analyze`. `analyze` executes the query. |
| `create_database` | write | `ifNotExists: true` |
| `create_table` | write | Typed columns with optional `primary`, `notNull`, `index`, `unique`, `default` |
| `insert_rows` | write | Parameterized; chunks of 500 rows, each committed on its own |

Schema and diagnostic tools are read-only. Most diagnostic tools need a superuser or `MONITOR` with
auth on, report only the node that answers, and take an optional `like` pattern. Any other `SHOW` statement,
such as `SHOW GRANTS`, runs through `select_query`.

`select_query` binds a JSON string as `STRING`, a boolean as `BOOL`, a 64-bit integer as `INT64`,
another number with up to 15 significant digits as `FLOAT64`, a longer number as `NUMERIC`,
`null` as `NULL`, and an array of one JSON type as an array (for `WHERE id = ANY(@ids)`).

`insert_rows` takes three optional inputs:

- `onConflict`: `error` (default) fails the chunk. `do_nothing` skips the row. `upsert` updates the
  stored row and also needs the `UPDATE` privilege.
- `conflictColumns`: the unique key that `upsert` compares. The default is the primary key.
- `returning`: the columns to read back from each written row, or `["*"]`. Use it for generated
  values such as IDs. It needs the `SELECT` privilege.

If one chunk fails, the chunks before it stay committed. The write tools accept only names that
match `^[a-zA-Z_][a-zA-Z0-9_]*$` and send every value as a parameter.

In `create_table`, `int` and `smallint` are `int64` values with a smaller range. They are not aliases
of `int64`.

The guard checks the SQL of `select_query` and `explain_query` before it reaches CamusDB. These
fail with `CADB0400` and are not sent:

- A first keyword outside the allowed list, after skipping comments and opening parentheses.
  `select_query` allows `SELECT`, `SHOW`, `DESCRIBE`, and `DESC`; `explain_query` allows
  `EXPLAIN` and `SELECT`.
- A write after a `WITH` clause, as in `WITH s AS (...) DELETE ...`. After `WITH`, only `SELECT`
  is allowed. A `WITH` clause the guard cannot read is refused.
- `nextval` and `setval` calls, because they move a sequence counter.
- Row-locking reads, such as `SELECT ... FOR UPDATE`, in `select_query`. `explain_query` accepts
  them in every mode except `analyze`.

## Rules for an agent workflow

1. Point the server at a branch the agent may change: `CREATE DATABASE app_agent BRANCH FROM app;`.
2. Set `CAMUS_MCP_DEFAULT_DATABASE` to that branch.
3. Give the MCP user the narrowest grants. Server grants are the durable boundary.
4. With auth off, anyone who can start the binary has full access to the endpoint.
5. Drop the branch when the session ends. Confirm with the user first.
