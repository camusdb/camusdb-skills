# Server installation reference

Sources: https://camusdb.github.io/docs/server-installation,
https://camusdb.github.io/docs/testcontainers

Each method starts a standalone node with REST on port `5095` and gRPC on `5096`. Stop an
existing node before you start another on the same ports.

| Method | Requirements | Choose it when |
| --- | --- | --- |
| NuGet tool | .NET 10 or 11 SDK to install the tool | You already use .NET and want a global `camusdb` command. |
| Homebrew | Homebrew on macOS or Linux | You want a native command or background service with its runtime included. |
| Windows archive | Windows with x64 support | You want to run the server from a terminal with the runtime included. |
| Docker | A running Docker engine | You want a container with data kept in a named volume. |

## NuGet tool

```bash
dotnet tool install --global CamusDB.Server
camusdb
```

- With no configuration file, the node uses built-in defaults and stores data in the user data
  directory. The first lines of the output name the configuration and the data directory.
- `camusdb init` creates a starter configuration and the default data directory. Edit the file,
  then restart `camusdb`.
- `init` returns an error when the file exists. `camusdb init --force` (or `-f`) overwrites it.
  Confirm with the user first.
- `camusdb init --help` shows the options and the resolved paths, and creates nothing. An unknown
  argument exits with status `1` and changes nothing.
- The tool uses .NET 10 when it is available. It can start on .NET 11.
- Stop a foreground node with Ctrl+C.

Update: stop the node, update the tool, and start it again.

```bash
dotnet tool update --global CamusDB.Server
camusdb
```

## Homebrew

The package includes the .NET runtime. The server needs no separate .NET installation.

```bash
brew install camusdb/tap/camusdb
camusdb                          # foreground, with your user configuration; Ctrl+C stops it
```

Run a background service instead:

```bash
brew services start camusdb
brew services stop camusdb
brew services restart camusdb
```

- The service uses its own configuration and data directory under `$(brew --prefix)/var/camusdb`.
  It does not use the foreground command's user configuration.
- Homebrew creates the service configuration at install. It keeps your edits on upgrade.

Update the package, then restart the service to load the new version:

```bash
brew upgrade camusdb
brew services restart camusdb
```

If you run the foreground command, stop it before the upgrade and run `camusdb` again after it.

## Windows archive

Download an archive whose name ends in `-win-x64.zip` from
https://github.com/camusdb/camusdb/releases and extract it. The archive includes the .NET
runtime. On Windows on Arm, the server runs under x64 emulation. Start it in PowerShell from the
extracted directory:

```powershell
.\CamusDB.exe
```

- The command runs in the foreground.
- Update: stop the server, extract the new release to a separate directory, and start the new
  executable. It uses the same user configuration and data directories.

## Docker

```bash
docker run --rm \
  -p 5095:5095 \
  -p 5096:5096 \
  -v camus-data:/data \
  --name camusdb camusdb/camusdb:latest
```

- The image includes the runtime.
- The `camus-data` volume keeps database files under `/data`. `--rm` removes the stopped
  container; the named volume stays for the next run.
- Stop the node with Ctrl+C, or `docker stop camusdb` from another terminal.
- Update: stop the container, run `docker pull camusdb/camusdb:latest`, then start it again with
  the same volume.
- Use a version tag, such as `0.18.5`, in place of `latest` for a fixed server version.

## Check the node

```bash
curl --fail http://localhost:5095/health
```

`/health` answers when the HTTP listener starts. The storage can need a few more seconds before
the node runs statements. A script should retry its first statement, not trust `/health` alone.

To run SQL, install `camus-cli` or the Web Console. Both are separate installations and need
.NET 10, also when the server runs through Homebrew, the Windows archive, or Docker. A database
must be created explicitly before use.

## Configuration and data locations

Defaults. Explicit configuration and environment settings can override them.

| Installation | Configuration | Data |
| --- | --- | --- |
| Foreground command on macOS/Linux | `~/.camusdb/config.yml`, created by `camusdb init` | `$XDG_DATA_HOME/camusdb`, or `~/.local/share/camusdb` when unset |
| Foreground command on Windows (NuGet tool or archive) | `%APPDATA%\camusdb\config.yml`, created by `camusdb init` | `%LOCALAPPDATA%\camusdb` |
| Homebrew service | `$(brew --prefix)/var/camusdb/config.yml` | `$(brew --prefix)/var/camusdb/data` |
| Docker command above | Built-in or image settings unless overridden | `/data`, backed by the `camus-data` volume |

- The Homebrew service writes its log to `$(brew --prefix)/var/log/camusdb.log`.
- A foreground process or a Docker container writes to its console. Use `docker logs camusdb`
  while the container exists.
- For installed commands, `CAMUS_HOME` moves the user configuration to `$CAMUS_HOME/config.yml`
  and the default data directory to `$CAMUS_HOME/data`. The Homebrew service uses `CAMUS_HOME`
  for its paths.
- A `camusdb.yml` file in the working directory comes before the user configuration.
- `--config <path>` selects a configuration file explicitly. See `configuration.md` for the
  discovery order and precedence.

## Run a node from test code (Testcontainers)

Source: https://camusdb.github.io/docs/testcontainers

`CamusDB.Testcontainers` starts a standalone server in Docker for any test framework
(`CamusDbBuilder`, `CamusDbContainer`). `CamusDB.Testcontainers.Xunit` (xUnit v2) and
`CamusDB.Testcontainers.XunitV3` add a shared fixture. They support .NET 8 and later and need a
Docker host. Version 0.18.0 starts the image `camusdb/camusdb:0.19.0` by default.

```csharp
await using CamusDbContainer db = new CamusDbBuilder()   // or new CamusDbBuilder("camusdb/camusdb:<tag>")
    .WithMemoryProfile("dev")
    .Build();
await db.StartAsync();
await db.CreateDatabaseAsync("shop");
string connectionString = db.GetConnectionString("shop");
```

- `StartAsync` returns when the server can run statements: a `SHOW DATABASES` succeeds, or a login
  when auth is on. A custom wait strategy replaces that check. Do not wait on `/health` alone.
- Host ports are random. Read `GetConnectionString("shop")`, `GetGrpcConnectionString("shop")`,
  `GetHttpAddress()`, and `GetGrpcAddress()` after `StartAsync`. Never hard-code ports. The
  database argument is optional.
- HTTP helpers: `CreateDatabaseAsync`, `ExecuteDdlAsync` (schema changes), `ExecuteNonQueryAsync`
  (data changes), `ExecuteQueryAsync`, and `GetAccessTokenAsync`. Use the helper that matches the
  statement: an `INSERT` sent with `ExecuteDdlAsync` returns `CADB0407`. An error status throws
  `InvalidOperationException` with the response body.
- `WithSetting(key, value)` writes a raw YAML value to the container's `config.yml`. Dotted keys
  nest. A misspelled key stops the server with `Unknown config option`. The HTTP port, the data
  directory, and the partition count come from the image command line; use `WithPartitions(n)`.
- `WithAuthentication(user, password)` turns on auth with a random token key. The connection strings
  carry the credentials and `AllowInsecureCredentials=true`, and the module turns off
  `require_tls_when_auth_enabled`.
- Tests that share a fixture share its data. Reset the data or use a database per test class.
- Choose an image version that has the features under test.

## Run a cluster

The commands above run one standalone node. For a local cluster, use the Aspire example or the
manual setup in `local-cluster.md`. For Kubernetes, use the Kubernetes Operator.
