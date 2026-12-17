# DLL extensions reference

Read this file before you build, deploy, install, or upgrade a C# extension DLL.
DLL extensions are the only way to add table functions, aggregates, and
procedures, or code outside the inline allowlist.
Source docs: https://camusdb.github.io/docs/csharp-extensions, https://camusdb.github.io/docs/functions-set-returning#row-limit, and https://camusdb.github.io/docs/logical-dump-and-reimport#extensions-and-inline-code

## Project

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>netstandard2.0</TargetFramework>
    <LangVersion>latest</LangVersion>
    <Nullable>enable</Nullable>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="CamusDB.Extensions.Abstractions" Version="0.17.*" />
  </ItemGroup>
</Project>
```

- Target `netstandard2.0` or `net10.0`.
- Pin a minor version that is not newer than your servers. In `0.x`, a newer
  minor version counts as a newer contract. `0.17.*` works with 0.17, 0.18, and
  0.19 servers. The docs name 0.17.2 as the newest package on NuGet.
- A server loads an extension built against the same or an older contract. A
  DLL built against a newer contract fails with `CADB0803`, and the server does not start.
- Do not deploy the contract DLL. The server uses its own copy and ignores a
  bundled one.

## Manifest

```csharp
using CamusDB.Extensions;

[assembly: CamusExtension("text_utils", "1.0.0")]
```

- The name is not case-sensitive. It must match `[A-Za-z_][A-Za-z0-9_]*`.
- The version is SemVer `major.minor.patch`, with an optional `-prerelease`.
  No `+build` metadata.
- A missing or bad manifest stops startup with `CADB0827`.
- Declare dependencies with `Requires = new[] { "other_extension" }`.

## Scalar functions

```csharp
public static class TextFunctions
{
    [CamusFunction("slugify")]
    public static string Slugify(string value)
        => System.Text.RegularExpressions.Regex.Replace(
            value.Trim().ToLowerInvariant(), "[^a-z0-9]+", "-").Trim('-');

    [CamusFunction("greet", Aliases = new[] { "hello" })]
    public static string Greet(string? name, string greeting = "hello")
        => greeting + " " + (name ?? "stranger");

    [CamusFunction("random_token", IsVolatile = true)]
    public static string RandomToken() => System.Guid.NewGuid().ToString("N");
}
```

```sql
SELECT slugify(title) FROM posts WHERE slugify(title) = 'hello-world';
SELECT greet(NULL), hello('ann', 'hi');
SELECT text_utils.greet('ann');   -- qualified with the extension name
```

- Mark a public static method with `[CamusFunction]`.
- Before `CREATE EXTENSION` in the database, a call returns `CADB0407 Function not found`.
- Names and aliases are not case-sensitive. A collision with a built-in, or a
  duplicate inside one extension, stops startup (`CADB0805`).
- Two extensions with the same member name cannot both be installed in one
  database (`CADB0832`). Unqualified names resolve against the current
  database's installed extensions.
- A nullable parameter (`long?`, `string?`) receives NULL as `null`. A NULL
  for a non-nullable parameter gives NULL without a call.
- Optional C# parameters set the accepted argument count. A missing argument
  gets the default value.
- Functions are deterministic by default. Set `IsVolatile = true` when the same
  arguments can give a different result.
  - A volatile function skips the result cache and cannot appear in `CHECK`.
  - A deterministic `DEFAULT` is evaluated once, at table creation, and stored
    as a constant. A volatile default runs for each inserted row.
- A throw fails the statement with `CADB0809`.
- Calls can run at the same time. Make the code thread-safe.
- Calls run on the coordinating node. CamusDB does not push them to peers in a
  distributed scan.

## Table functions

```csharp
public static class TextTables
{
    [CamusTableFunction("split_words", Column = "word")]
    public static IEnumerable<string> SplitWords(string text)
    {
        foreach (string word in text.Split(
            new[] { ' ' }, StringSplitOptions.RemoveEmptyEntries))
            yield return word;
    }
}
```

```sql
SELECT word FROM split_words('inventory low stock');
SELECT w.word, d.weight
FROM split_words(@text) AS w JOIN dictionary d ON d.term = w.word;
SELECT p.id, w.word FROM posts AS p, split_words(p.title) AS w;  -- implicit LATERAL
```

- Return `IEnumerable<T>` of one supported scalar or array type. One output
  column only.
- An argument can read columns of a `FROM` source to its left. You do not
  write `LATERAL`; it is implicit. An argument with no column reference runs
  once.
- `Column` names the output. Otherwise the function name or the alias names it.
- A NULL for a non-nullable parameter, or a null sequence, gives zero rows. A
  null element gives a NULL row.
- The server reads the sequence lazily and disposes the enumerator on `LIMIT`,
  cancel, or error. It checks cancellation between yielded values only.
- One read returns at most `max_table_function_rows` rows (default 5,000,000,
  runtime cluster setting). The next row returns `CADB0561`. The count includes rows
  that `WHERE` removes later. A join that reads the function again starts a new count.
  A `LIMIT` that stops the read early prevents the error; a `LIMIT` after a sort
  or an aggregate does not. `0` or less turns the limit off.
- A join can read the function again. A non-volatile function must give the
  same rows again. A volatile function's rows are kept for the statement.
- `CountRowsMethod` names a cheap public static method with the same parameters
  that returns `long?`. The planner calls it for constant arguments. `EXPLAIN`
  shows the estimate on `function-scan`. Without it, the estimate is 10,000 rows.
- Table functions run on the coordinator. Failures give `CADB0809`.

## Aggregates

```csharp
[CamusAggregate("geomean")]
public sealed class GeoMean : ICamusAggregate<GeoMean.State>
{
    public sealed class State { public double LogSum; public long Count; }

    public State Create() => new State();

    public void Accumulate(State state, double price)
    {
        if (price > 0) { state.LogSum += Math.Log(price); state.Count++; }
    }

    public double? Finish(State state)
        => state.Count == 0 ? null : Math.Exp(state.LogSum / state.Count);
}
```

```sql
SELECT category, geomean(price) AS typical_price
FROM items GROUP BY category HAVING geomean(price) > 10;
```

- `Create` makes one state per group. `Accumulate` returns `void` and takes
  the state, then the SQL arguments.
- Write exactly one public `Accumulate` and one public `Finish`. An overload returns
  `CADB0808` when the server loads the DLL.
- `Finish` returns a supported type, arrays included.
- A global aggregate over zero rows still calls `Create` and `Finish`. A
  `GROUP BY` over zero rows has no groups.
- Non-nullable arguments skip NULL rows.
- One instance serves concurrent statements. Keep group data in the state.
- Set `StateSizeHint` when a state needs more than the 64-byte default.
- Use aggregates in the select list and `HAVING`, also in expressions. In other
  places, such as `WHERE` and `GROUP BY`, they return `CADB0400`.
- No window use, no `DISTINCT` arguments, no distributed partial aggregation.
  `Merge` is not called in this version.

## DLL triggers

```csharp
public sealed class AuditTrigger : ICamusTrigger
{
    public Task FireAsync(ITriggerContext context)
    {
        IRow? row = (IRow?)context.New ?? context.Old;
        return context.Sql.ExecuteAsync(
            "INSERT INTO audit_log (op, tbl, name) VALUES (@op, @tbl, @name)",
            new Dictionary<string, object?>
            {
                ["op"] = context.Operation.ToString(),
                ["tbl"] = context.TableName,
                ["name"] = row?.GetString("name"),
            });
    }
}
```

```sql
CREATE TRIGGER audit ON orders
AFTER INSERT, UPDATE, DELETE
EXTERNAL NAME 'MyCompany.Ext.AuditTrigger';
```

- A public class with a public parameterless constructor that implements
  `ICamusTrigger`. `EXTERNAL NAME` is the full CLR type name.
- Install the extension first. A loaded but uninstalled extension gives
  `CADB0830`.
- A DLL trigger runs its SQL with the writer's privileges. See "SQL from a DLL
  trigger or procedure".
- One instance serves concurrent statements. Do not keep per-statement state
  in instance or static fields.
- `context.Old` and `context.New` hold every column, large values included.
- An extension update switches triggers to the new build. You do not need to
  create them again.

### Typed trigger rows

```csharp
public sealed class OrderRow
{
    [CamusColumn("customer_name")]
    public string? CustomerName { get; set; }
}

public sealed class TrimCustomerName : ICamusTrigger<OrderRow>
{
    public Task FireAsync(ITriggerContext<OrderRow> context)
    {
        if (context.New is { } row)
            row.CustomerName = row.CustomerName?.Trim();
        return Task.CompletedTask;
    }
}
```

- Public get/set properties map by name (not case-sensitive) or by
  `[CamusColumn]`. Fields, indexers, and init-only properties do not map.
- Property types must match the column's CLR type exactly. A mismatch fails
  `CREATE TRIGGER` with `CADB0836` and a list of problems.
- Use nullable properties for NULL or for values not yet known, such as a row
  id in `BEFORE INSERT`. An unexpected NULL in a non-nullable property fails
  with `CADB0818`.
- `BEFORE` triggers write back only the changed `NEW` properties. Changes to
  `AFTER` objects are ignored. Cast to `ITriggerContext` for untyped rows.
- A mapped column cannot be dropped or renamed while the trigger exists
  (`CADB0530`). Drop the trigger first.
- If an extension update changes the row class so that it no longer fits the
  table, the first write that fires the trigger returns `CADB0836`.
- Typed rows allocate an object per row image. Use untyped triggers when that
  cost matters.

## Procedures

```csharp
[CamusProcedure("transfer", MinArguments = 3, MaxArguments = 3)]
public sealed class Transfer : ICamusProcedure
{
    public async Task ExecuteAsync(IProcedureContext context)
    {
        string from = (string)context.Arguments[0]!;
        string to = (string)context.Arguments[1]!;
        long amount = (long)context.Arguments[2]!;

        await context.Sql.ExecuteAsync(
            "UPDATE accounts SET balance = balance - @amount WHERE name = @name",
            new Dictionary<string, object?> { ["amount"] = amount, ["name"] = from });
        await context.Sql.ExecuteAsync(
            "UPDATE accounts SET balance = balance + @amount WHERE name = @name",
            new Dictionary<string, object?> { ["amount"] = amount, ["name"] = to });
    }
}
```

```sql
CALL transfer('alice', 'bob', 30);
CALL transfer(@from, @to, 10 * 3);
```

- Arguments are evaluated first. A count outside `MinArguments` to
  `MaxArguments` returns `CADB0400`.
- The procedure runs in the `CALL` transaction. A throw rolls back all of it
  with `CADB0822`.
- `CALL` returns the total changed rows and no result set. Send it with the
  non-query API of your client, such as `/execute-sql-non-query`. It cannot be prepared.
- A user who is not a superuser needs `EXECUTE` on the extension:
  `GRANT EXECUTE ON EXTENSION my_ext TO app_user;`. That grant covers all functions
  and procedures of the extension. Without it, `CALL` returns `CADB0517`.
- To write a procedure with no DLL, see "Inline procedures" in
  [inline-code.md](inline-code.md).

## SQL from a DLL trigger or procedure

- `context.Sql` runs in the same transaction, with the invoking user's
  privileges.
- So if a DLL trigger inserts audit rows, writers need `INSERT` on the audit
  table, or the write returns `CADB0517`. Do not grant them `UPDATE` or `DELETE` there when the audit history
  must stay protected. An inline trigger can hold that `INSERT` through its
  owner instead.
- `ExecuteAsync` runs `INSERT`, `UPDATE`, or `DELETE` and returns the changed
  row count. `QueryAsync` runs `SELECT` and returns row copies.
- DDL and `BEGIN`, `COMMIT`, `ROLLBACK` fail with `CADB0820`.
- Parameter keys work with or without the leading `@`.
- Nested writes count against `max_mutations_per_transaction` and fire the
  target table's triggers.

## Supported values

| CamusDB type | C# type |
| --- | --- |
| `INT64` | `long` |
| `FLOAT64` | `double` |
| `FLOAT32` | `float` |
| `BOOL` | `bool` |
| `STRING` | `string` |
| `OID` | `string` with the ObjectId text |
| `UUID` | `Guid` |
| `BYTES`, vectors included | `byte[]` |
| `DATE`, `DATETIME` | UTC `DateTime`. A returned `DateTime` is `DATETIME`. |
| `NUMERIC` | `decimal` |
| `ARRAY(E)` | `IReadOnlyList<T>` of the element's type |

- An `INT64` argument converts to `double` or `decimal`. A UUID-formatted
  `STRING` converts to `Guid`. JSON arrives as `STRING`.
- Use `IReadOnlyList<T>` in signatures. `long[]` is refused. A method that
  returns `IReadOnlyList<long>` can return an array.
- NULL elements need nullable value elements, such as `IReadOnlyList<long?>`.
  With `IReadOnlyList<long>`, `sum_list(ARRAY[1, NULL, 3])` returns `CADB0400`.
  Nested arrays and arrays of `byte[]` are not supported.
- A `NULL` array follows the nullability of the parameter.
- In procedure arguments and `IRow.GetValue`, an array is a list with nullable elements.
- A `NUMERIC` that does not fit `decimal` fails with `CADB0810`; it is not truncated.
  For example, `99999999999999999999999999999` (29 digits) does not fit.
- Returned decimals with more than nine fractional digits round half away from
  zero. A function that returns `2m / 3m` gives `0.666666667`.
- Byte arrays are copies. Changing one does not change stored data.
- Typed row access: `IRow.GetArray<T>` and `IWritableRow.SetArray<T>`.

## Deploy

```yaml
extension_assemblies:
  - /opt/camusdb/extensions/MyCompany.Ext.dll

unsafe_extension_assemblies:
  - /opt/camusdb/extensions/MyCompany.Reviewed.dll
```

- Paths are absolute. Flags: `--extension-assemblies` and
  `--unsafe-extension-assemblies`, with space-separated paths.
- Both settings need a restart. To load a new build, replace the file and
  restart.
- The DLL is not stored in the database or replicated. Copy the same files to
  every node.
- A bad path, a missing file, a missing manifest, or a duplicate name and
  version stops startup.
- At startup, the server logs each extension it loads, with its trust level,
  SHA-256, and members. It logs a warning for each unsafe extension.
- Only the operator account should be able to write to extension folders.

### Dependency hash

- An installed extension pins its DLL SHA-256 and a dependency hash.
- For an unsafe extension, the dependency hash covers every other file in its
  folder and subfolders. That includes native libraries, `.deps.json`, and
  unused files such as `.pdb` files. Give each unsafe extension its own folder.
  Deploy the folder as one unit on every node.
- A safe extension cannot load private dependencies. Its dependency set is
  empty.
- The server checks dependencies again at first load. It refuses files added
  or changed since startup. Restart the nodes after you change files.
- To pin the dependencies of an older installation, or to accept changed
  dependencies at the same version: deploy the folder everywhere, restart the
  nodes, then run `ALTER EXTENSION name UPDATE TO 'same version'`.
- `SHOW EXTENSIONS` reports the hash in `dependencies_sha256`.

### Safe and unsafe lists

- `extension_assemblies` (safe): CamusDB inspects the metadata. It refuses
  file, process, network, native, and dynamic-load APIs (`CADB0806`,
  `CADB0807`). A finding stops startup, and the error names it:

```text
Extension '/opt/camusdb/extensions/Bad.Ext.dll' failed the SAFE check (1 finding(s)): type System.IO.File. Review the code, then list it under unsafe_extension_assemblies if it must load.
```

- Dependencies that a safe extension loads at runtime must also be on the allowlist.
- `unsafe_extension_assemblies`: no checks. The code can load private
  dependencies from its own folder.
- Safe mode is not a sandbox. The code can use unbounded CPU or memory. A stack
  overflow can stop the server. The assembly lists are the security boundary.

### Install, update, and drop

```sql
CREATE EXTENSION text_utils;                  -- highest version on this node
CREATE EXTENSION text_utils VERSION '1.0.0';
ALTER EXTENSION text_utils UPDATE;            -- highest loaded version
ALTER EXTENSION text_utils UPDATE TO '2.0.0';
DROP EXTENSION text_utils;
```

- Superuser only. In a cluster, run these on the database's schema leader.
- Without `VERSION`, `CREATE EXTENSION` picks the highest version loaded on
  the executing node. Pin the version in deploy scripts, especially during a
  rolling upgrade.
- The database records the name, version, DLL SHA-256, and dependency hash.
  Different databases can use different versions on one node.
- Install each `Requires` extension first (`CADB0831`). You cannot drop an
  extension that another installed extension requires.
- A drop is refused while defaults, `CHECK` constraints, views, materialized
  views, or triggers depend on it. An update is refused if the target lacks a
  member in use. The error lists the dependents (`CADB0833`). There is no
  `CASCADE`.
- Before an install or update, the coordinator checks the name, version, DLL
  SHA-256, and dependency hash on the other nodes. A responding node without
  the build gives `CADB0835`. The check skips a node that does not answer in two
  seconds, and logs a warning that names it.

### Rolling upgrade

1. Copy the new DLL beside the old one on every node. List both paths. Restart
   the nodes one at a time.
2. Run `ALTER EXTENSION text_utils UPDATE TO '2.0.0'` in each database.
3. When no database uses the old version, remove its path and file. Restart the
   nodes again.

### Missing builds

- A node without the installed build, or with a different hash, still starts.
- Statements that use that extension fail with `CADB0834`. So do writes to
  tables with its triggers.
- `SHOW EXTENSIONS` shows the build as `missing`. Deploy the exact build and
  restart.
- The node logs the problem when it opens the database, for example: `Database shop has
  extension text_utils installed, but this node loads extension 'text_utils' versions 1.0.0,
  not the installed version 2.0.0; ...`

## SHOW EXTENSIONS

Superuser only. Node-local. Compare `sha256` across nodes to find a bad deploy.

| Status | Meaning in the current database |
| --- | --- |
| `available` | The node loaded the build. This database does not use it. |
| `installed` | This database uses the build, and the node loaded it. |
| `missing` | This database uses a build that the node did not load. The node has no DLL of that version, or its files have a different hash. `path` and `trust` are null. |

Columns: `name`, `version`, `status`, `path`, `sha256`, `trust`, `requires`,
`functions`, `triggers`, `procedures`, `aggregates`, `table_functions`, and
`signatures` (for example `split_words(STRING) -> SETOF STRING`). It also
reports `dependencies_sha256`.

## Dumps and the playground

- `camus-dump` 0.16.0 and later includes the extension installs. Version 0.18.0
  and later also includes inline functions and the triggers. With an older
  version, recreate them from your own scripts.
- Load order: extensions, inline functions, sequences, tables with their rows,
  then triggers. The load does not fire the triggers.
- The DLLs are not in the dump. Deploy the same builds and their dependencies on
  each target node, and restart, before the load. A missing version makes
  `CREATE EXTENSION` fail.
- Only a superuser can read the installed extensions. A dump by another user
  leaves them out, with a warning.
- The docs do not say if a dump includes inline procedures or `EXECUTE` grants. Check
  the dump file, and keep those statements in your own scripts.
- Inline code needs `inline_functions_enabled` and `inline_triggers_enabled` on
  the target. A trigger with no owner on the source is owned by the user who loads the dump.
- The browser playground cannot load extensions.

## Limits

- Triggers and procedures nest up to 16 levels (`CADB0819`).
- Rows kept for `AFTER` triggers count against `spill_threshold_bytes`
  (`CADB0826`).
- Cancellation is cooperative. A write cannot be cancelled after it starts.
- CamusDB cannot stop a DLL method that never returns.
