# CamusDB.Dapper adapter

Read this file when you use Dapper with CamusDB.
Package: `CamusDB.Dapper` (depends on `CamusDB.Client` and Dapper). Namespace: `CamusDB.Dapper`.
Source docs: https://camusdb.github.io/docs/dapper

## Setup

```csharp
using CamusDB.Client;
using CamusDB.Dapper;
using Dapper;

CamusDapper.Register(); // safe to call more than once

await using CamusConnection connection = new(
    new CamusConnectionStringBuilder("Endpoint=http://localhost:5095;Database=app"));
await connection.OpenAsync();
```

`Register()` adds these type handlers:

| .NET type | Column type |
| --- | --- |
| `CamusObjectIdValue` | `OID` |
| `TimeSpan`, `CamusInterval` | `INTERVAL` |
| `JsonDocument`, `JsonElement`, `JsonNode`, `JsonObject`, `JsonArray` | `JSONB` |

## Queries and writes

Use the usual Dapper calls: `QueryAsync`, `QuerySingleAsync`, `QuerySingleOrDefaultAsync`, `ExecuteAsync`, `ExecuteScalarAsync`.

```csharp
int inserted = await connection.ExecuteAsync(
    "INSERT INTO robots (id, name, year) VALUES (GEN_ID(), @Name, @Year)",
    new[] { new { Name = "R2-D2", Year = 1977 }, new { Name = "T-800", Year = 1984 } });

long count = await connection.ExecuteScalarAsync<long>("SELECT COUNT(*) FROM robots");
```

## CamusValue helpers

| Helper | Use |
| --- | --- |
| `CamusValue.Id(string?)` / `CamusValue.Id(CamusObjectIdValue?)` | Bind an `OID`. |
| `CamusValue.Uuid(Guid?)` | Bind a native `UUID`. |
| `CamusValue.Numeric(decimal?)` / `CamusValue.Numeric(string?)` | Bind `NUMERIC`, including text wider than `decimal`. |
| `CamusValue.Jsonb(string?)`, or a `JsonDocument`, `JsonElement`, or `JsonNode` argument | Bind `JSONB` from JSON text or a document. |
| `CamusValue.Array<T>(IEnumerable<T>?)` / `CamusValue.Array<T>(values, ColumnType elementType)` | Bind one native `ARRAY(T)`. Keeps the element type for empty arrays. |
| `CamusValue.Vector(ReadOnlySpan<float>)` | Pack a vector for a `BYTES` column. |

Dapper types a plain parameter by its .NET type. A `string` object id, a `Guid` for a `UUID` column, and a `decimal`
for a `NUMERIC` column work. Use a `CamusValue` helper to choose the column type.

`new CamusValue(ColumnType.X, value)` binds any column type.
`DynamicParameters` accepts `CamusValue` too: `parameters.Add("id", CamusValue.Id(robotId));`.

## Arrays

- Default Dapper behavior expands `IN @names` from a list. That still works.
- For one native array value, write `= ANY(@years)` and pass `CamusValue.Array(new long[] { 1977, 1984 })`.
- `CamusDapper.RegisterArrayTypeHandler<long>()` makes `long[]` bind as one `ARRAY(INT64)` and read back into `long[]`.
- `CamusDapper.RegisterArrayTypeHandlers()` registers `long`, `int`, `double`, `bool`, `string`, and `Guid` arrays.
- After you register a handler for a type, `IN @values` no longer expands that type, and it fails with the syntax error `CADB0406`. Use `= ANY(@values)`.
- `RegisterArrayTypeHandlers()` includes `string`. So `IN @names` with a `string[]` fails after it.
- Register the handlers at startup, before the first query. Dapper caches the binding of each SQL text, so a statement that ran before still expands.

## Object ids

```csharp
using CamusDB.Core.Util.ObjectIds;

CamusObjectIdValue id = CamusObjectIdGenerator.Generate();
await connection.ExecuteAsync("INSERT INTO events (id, name) VALUES (@id, @name)", new { id, name = "opened" });
```

A model can also store the id as a `string`. The server converts a `string` parameter when it compares it with an
`OID` column or writes it to one. Text that does not parse matches no row. Use `CamusValue.Id(...)` to state the type.

## Intervals

```csharp
TimeSpan duration = await connection.ExecuteScalarAsync<TimeSpan>(
    "SELECT CAST(@duration AS INTERVAL)",
    new { duration = TimeSpan.FromHours(2) });
```

- After `Register()`, a `TimeSpan` or `CamusInterval` parameter is sent as ISO-8601 interval text.
- The parameter arrives as a string. Cast it to `INTERVAL` in SQL. Otherwise `created_at + @duration` fails.
- An interval result reads into either type. A `TimeSpan` cannot hold months, so a result with months throws `DataException`.
  Use `CamusInterval` for calendar intervals.

## Transactions

```csharp
await using CamusTransaction tx = await connection.BeginTransactionAsync();
try
{
    await connection.ExecuteAsync(
        "INSERT INTO robots (id, name) VALUES (GEN_ID(), @name)",
        new { name = "R2-D2" }, transaction: tx);
    await tx.CommitAsync();
}
catch
{
    await tx.RollbackAsync();
    throw;
}
```

Wrap the whole block in `SerializableRetryHelper.ExecuteAutocommitAsync(...)` or your own loop. Replay from `BEGIN` on `CADB0502`, `CADB0504`, `CADB0505`.
A failed statement aborts the transaction. Do not catch it inside the block and run more statements.

## Limits

- Dapper reads through `ExecuteReaderAsync`, which buffers the whole result.
- For a very large result, use `CamusCommand.ExecuteStreamReaderAsync` and `reader.GetRowParser<T>()`.
- `commandType: CommandType.StoredProcedure` sends `CALL name(@a, @b, ...)` in property order.
