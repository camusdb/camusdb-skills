# CamusDB EF Core provider

Read this file when you configure a `DbContext`, map entities, use JSONB or vectors, write migrations, or check LINQ support.
Package: `CamusDB.EntityFrameworkCore`. The docs describe version 0.19.3.
Namespace: `CamusDB.EntityFrameworkCore`.
Source docs: https://camusdb.github.io/docs/ef-core

## Register the provider

```csharp
using CamusDB.Client;
using CamusDB.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore;

var options = new DbContextOptionsBuilder<AppDbContext>()
    .UseCamusDB("Endpoint=http://localhost:5095;Database=app;Timeout=30", camus =>
    {
        camus.UseOptimisticLocking();
        camus.EnableRetryOnFailure();
    })
    .Options;
```

Overloads:

- `UseCamusDB(string connectionString, Action<CamusDBDbContextOptionsBuilder>? camusOptionsAction = null)`.
- `UseCamusDB(DbConnection connection, Action<CamusDBDbContextOptionsBuilder>? camusOptionsAction = null)`. The context does not own or dispose that connection.
- Both have generic `DbContextOptionsBuilder<TContext>` versions. You can also call them in `OnConfiguring`.

The connection string accepts every driver key. See [driver-api.md](driver-api.md).

## Supported versions

| Target framework | EF Core major |
| --- | --- |
| `net10.0` | 10 |
| `net11.0` or later | 11 |

- NuGet picks the build for the target framework.
- On .NET 11, update the direct EF Core references to 11.x too. A 10.x reference can cause `NU1605` at restore.
- `UseCamusDB` checks the loaded EF Core major version. A mismatch throws `InvalidOperationException` with both versions and paths.
  Clean the publish output and deploy the matching provider build. The AppContext switch
  `CamusDB.EntityFrameworkCore.DisableEfCoreVersionCheck` turns the check off. Use it for diagnosis only.

## Provider options (`CamusDBDbContextOptionsBuilder`)

| Method | Effect |
| --- | --- |
| `UseTransactionDefaults(CamusTransactionOptions)` | Default isolation, mode, and locking for the context. |
| `UseOptimisticLocking()` | Shortcut for `Locking = Optimistic`. |
| `UsePessimisticLocking()` | Shortcut for `Locking = Pessimistic`. |
| `EnableRetryOnFailure(maxRetryCount: 15, maxRetryDelay: 1 s, retryDeadline: 5 s, medianFirstRetryDelay: 30 ms)` | Execution strategy for `CADB0502`, `CADB0504`, `CADB0505`, and transient errors that the message marks. |
| `UseForeignKeyConstraints(bool enabled = true)` | `false` keeps EF relationships but emits no database foreign keys. |

Unset options fall back to the connection string, then to the server default.

`EnableRetryOnFailure()` replays one EF operation, such as one `SaveChangesAsync()`.
It uses the driver's retry rules: the conflict codes `CADB0502`, `CADB0504`, `CADB0505`, and transient errors that the message marks.
It derives from EF Core's `ExecutionStrategy`. Run a user-started transaction inside `ctx.Database.CreateExecutionStrategy().ExecuteAsync(...)`.
A transaction begun outside the strategy makes its first query or `SaveChangesAsync()` throw `InvalidOperationException`.

```csharp
var strategy = ctx.Database.CreateExecutionStrategy();
await strategy.ExecuteAsync(async () =>
{
    ctx.ChangeTracker.Clear(); // drop the entities of a failed attempt
    await using var tx = await ctx.Database.BeginTransactionAsync();
    // all reads and writes of the unit
    await ctx.SaveChangesAsync();
    await tx.CommitAsync();
});
```

`CADB0509` is not replayed. The commit is re-issued on the same transaction.

Any failed statement aborts an explicit transaction, and the server rolls it back at once. In the current release, a parse failure (`CADB0406`) is the exception. Roll back after any error anyway.
Do not catch `DbUpdateException` inside the body and call `SaveChangesAsync()` again.
The next statement or commit fails with `CADB0400` ("Unknown transaction"), which the strategy does not retry. Let the exception leave the body.

## Map entities

```csharp
modelBuilder.Entity<Robot>(b =>
{
    b.ToTable("robots", t => t.HasCheckConstraint("ck_robots_price", "price >= 0"));
    b.HasKey(e => e.Id);
    b.Property(e => e.Id).HasColumnType("id").ValueGeneratedOnAdd();
    b.Property(e => e.Name).HasColumnType("string");
    b.Property(e => e.Year).HasColumnType("int64");
    b.Property(e => e.Price).HasColumnType("numeric");
});
```

- A `string` key with `HasColumnType("id")` or `"oid"` gets a 24-character ObjectId generated on the client.
- That ObjectId is time-ordered. Under key-range sharding with high insert rates, use a `Guid` key instead.
- A `Guid` key maps to native `UUID`. Assign `Guid.NewGuid()` (random v4) in code for an even spread.
- A check-constraint failure surfaces as `DbUpdateException` with an inner `CamusException` code `CADB0303`.
- See [type-mapping.md](type-mapping.md) for every CLR type.

## Create and drop

- `await ctx.Database.EnsureCreatedAsync();` checks the database and sends `CREATE DATABASE IF NOT EXISTS` only when it is missing. Then it creates tables. It is idempotent.
  An account with DDL grants on an existing database can run it, or migrations. It does not need a superuser.
- `await ctx.Database.EnsureDeletedAsync();` drops the connection-string database.

## LINQ translation

Supported:

- `Where`, `OrderBy`, `ThenBy`, `Skip`, `Take`, `Distinct`. A `Skip` with no `Take` emits `OFFSET` alone.
- Aggregates `Count`, `Sum`, `Average`, `Min`, `Max`, `Any`, and `GroupBy` with aggregates.
- Correlated subqueries such as `o.Items.Any(...)`.
- `ids.Contains(e.Id)` expands to `IN (@p0, @p1, ...)`.
- Set operators: `Union`, `Concat`, `Intersect`, and `Except` translate to `UNION`, `UNION ALL`, `INTERSECT`, and `EXCEPT`.
- `string.Compare(...)` and `CompareTo` against zero, for keyset pagination.
- Regex: `Regex.IsMatch`, `Regex.Replace`, and the `EF.Functions.Regexp*` helpers, such as `RegexpLike`, `RegexpCount`, and `RegexpSubstr`.
- Vectors: `EF.Functions.L2Distance`, `CosineDistance`, `InnerProduct`, `VectorDims`, `OctetLength`. Pair `OrderBy(distance)` with `Take(k)`.
- JSON: `EF.Functions.JsonContains`, `JsonExists`, and the other `EF.Functions.Json*` helpers, such as `JsonExistAny` and `JsonTypeof`.

Joins:

| LINQ shape | SQL |
| --- | --- |
| `join ... on ... equals ...`, `Join(...)`, required navigation | `INNER JOIN` |
| `GroupJoin(...).SelectMany(...DefaultIfEmpty())`, `LeftJoin(...)`, optional navigation, collection `Include(...)` | `LEFT JOIN` |
| `RightJoin(...)` | `RIGHT JOIN` |
| Uncorrelated `from a in A from b in B` | `CROSS JOIN` |
| Correlated `SelectMany` | `CROSS JOIN LATERAL`, or `LEFT JOIN LATERAL` with `DefaultIfEmpty` |

- `LATERAL` needs CamusDB 0.18.4 or later.
- A limit for each parent, such as `c.Orders.OrderByDescending(...).Take(2)`, can use `ROW_NUMBER()` in a derived table. Filtered includes work too.
- Without a key or an explicit order on the inner source, its first row is not defined.

Inline and parameter collections:

- An inline or parameter array used other than with `Contains` becomes a `VALUES` source. It needs CamusDB 0.18.4 or later.
- An empty parameter array gives no source rows.
- `Max` or `Min` of an unfiltered inline array becomes `GREATEST` or `LEAST`.

Array columns (`ARRAY(T)` properties):

| LINQ | SQL |
| --- | --- |
| `a.Length`, `a.Count()` | `cardinality(a)` |
| `a.Any()` | `cardinality(a) > 0` |
| `a.Contains(x)` | `array_contains(a, x)` |

Other queries over array elements are not supported.

String members and conversions:

| LINQ | SQL |
| --- | --- |
| `StartsWith`, `EndsWith`, `Contains` | `starts_with`, `ends_with`, `contains` |
| `ToUpper`, `ToLower`, `Trim`, `TrimStart`, `TrimEnd`, `Replace`, `Length` | `upper`, `lower`, `trim`, `ltrim`, `rtrim`, `replace`, `length` |
| `s.Substring(i, n)`, `s[i]` | `substring(s, i + 1, n)`, or one character |
| `s.IndexOf(x)` | `strpos(s, x) - 1` |
| `string.IsNullOrWhiteSpace(s)` | A `NULL` test or a whitespace regex |
| `int.Parse`, `long.Parse`, `double.Parse`, `decimal.Parse`, `bool.Parse`, `Guid.Parse` | `CAST` to the SQL type |
| `Guid.NewGuid()` | `gen_uuid_v4()` |
| `ToString()`, `Convert.ToString()` on `short`, `int`, `long`, `double`, `Guid`, `char` | `CAST(x AS STRING)` |
| `ToString()` on `bool` | `True` or `False`, as in .NET |

- `ToString()` on `decimal`, `float`, and date and time types is not translated. The server text differs from .NET.
- A substring past the end of the text returns the available text, or an empty string. .NET throws for the same call.
- `a + b`, `string.Concat(...)`, and simple interpolation `$"{a} {b}"` translate to `||`. A `NULL` operand counts as an empty string, as in C#.

Math and dates:

| .NET | SQL |
| --- | --- |
| `Math.Abs`, `Math.Sign` | `abs`, `sign`. `Sign` of a `decimal` is not translated. |
| `Math.Ceiling`, `Math.Floor`, `Math.Truncate` | `ceil`, `floor`, `trunc` |
| `Math.Sqrt`, `Math.Exp`, `Math.Pow` | `sqrt`, `exp`, `pow` |
| `Math.Log(x)`, `Math.Log10(x)`, `Math.Log(x, b)` | `ln(x)`, `log10(x)`, `log(b, x)` |
| `Math.Sin`, `Cos`, `Tan`, `Asin`, `Acos`, `Atan`, `Atan2` | `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `atan2` |
| `Math.Max`, `Math.Min` | `GREATEST`, `LEAST` (CamusDB 0.18.4 or later) |
| `Math.Round(x, MidpointRounding.AwayFromZero)` | `round`. The default banker's rounding is not supported. |

- `MathF` methods are not supported.
- `DateTime` parts `Year`, `Month`, `Day`, `DayOfWeek`, `DayOfYear`, `Hour`, `Minute`, `Second`, `Millisecond` run on the server.
  `DateOnly` has `Year`, `Month`, `Day`, `DayOfWeek`, `DayOfYear`. `DateTimeOffset` parts are not supported.
- `Date` and `TimeOfDay` translate to truncation and subtraction. All temporal values are UTC.
- Date and `TimeSpan` arithmetic translate to interval expressions. A `TimeSpan` parameter is cast to `INTERVAL`,
  and a timestamp difference reads as `TimeSpan`.
- `AddYears` and `AddMonths` use calendar arithmetic. `DateOnly.AddDays` uses date arithmetic. `TimeSpan.FromDays` and related methods accept columns.
- `DateTime.UtcNow` and `DateTimeOffset.UtcNow` use the transaction's `now()`. `DateTime.Now` and `DateTime.Today` are not supported.
- The component and `Total*` members of `TimeSpan` are not supported.

Not supported:

- Window functions in LINQ. The server has them. Use raw SQL.
- Member access on a document, such as `e.Payload.RootElement.GetProperty("kind")`, and the `->` and `->>` operators. Use `FromSql`.
- `ToJson()` mapping of owned and complex types.

The provider has no LINQ API for these statements. Send them as raw SQL:

- `INSERT ... ON CONFLICT` and `UPSERT INTO`.
- `SELECT ... FOR UPDATE`, with `NOWAIT` or `SKIP LOCKED`.

Interpolation limits:

- It needs plain `{0}` placeholders, literal text, and arguments that are strings or integers.
- A format, an alignment, or another argument type is not translated.
- In the final `Select`, EF Core then builds the text on the client. In `Where`, `OrderBy`, or a join, the query throws `InvalidOperationException`.

## JSONB

A `JsonDocument`, `JsonElement`, `JsonNode`, `JsonObject`, or `JsonArray` property maps to `JSONB`.
A `string` property needs `HasColumnType("jsonb")`.

```csharp
modelBuilder.Entity<Event>(b =>
{
    b.Property(e => e.Payload);                  // JsonDocument -> JSONB
    b.HasIndex(e => e.Payload).HasMethod("gin"); // CREATE INDEX ... USING GIN (Payload)
});

var logins = await ctx.Events
    .Where(e => EF.Functions.JsonContains(e.Payload, """{"kind": "login"}"""))
    .ToListAsync();
```

- A value reads back with canonical spacing and key order.
- A change inside a `JsonNode` is saved. Replace a whole `JsonDocument` or `JsonElement` value to change it.
- A GIN index has one column and cannot be unique. `EnsureCreated` creates no model index.

## Vectors

`IsVector(dimensions)` declares a `float[]` or `byte[]` property as a float32 vector.

```csharp
b.Property(c => c.Embedding).IsRequired().IsVector(1536, loadWithEntity: false);
```

- It sets `BYTES(dimensions x 4)`, `STORAGE PLAIN`, and a dimension `CHECK` named `CK_{table}_{column}_dims`.
- A `NULL` value passes the dimension check. Add `IsRequired()` to refuse `NULL`.
- With `loadWithEntity: false`, an entity query reads `NULL` for the vector, and `SaveChanges` never writes that `null` back,
  also for a detached entity passed to `Update`.
- `loadWithEntity: false` needs a required property. A query that names the vector still reads it. Collection includes and split queries load it.
- See the `camusdb-vector-search` skill for search design.

## Bulk update and delete

- `ExecuteUpdateAsync()` and `ExecuteDeleteAsync()` run one server-side statement.
- An unfiltered bulk statement is sent as `WHERE TRUE`. CamusDB requires a `WHERE` on `UPDATE` and `DELETE`.
- Another filter, such as a join or `Take`, selects the target keys in `WHERE <pk> IN (SELECT ...)`. A target row that the join matches twice changes once.
- A `SetProperty` value can read a joined table or a correlated subquery. The provider then writes `UPDATE ... FROM` or
  `DELETE ... USING`. It also uses these forms for a filter on a table without a single-column primary key.
  - These forms need CamusDB 0.18.3 or later.
  - A target row that matches more than one source row fails with `CADB0400` before any write. Aggregate the source to one row per target.
  - An outer join, or an ordered, limited, or grouped query, throws `InvalidOperationException`.
- Bulk operations bypass the change tracker and do not advance row-version tokens.

## Concurrency tokens

- `[Timestamp]` or `IsRowVersion()` on `byte[]`: the provider writes a fresh token on each insert and update.
- `[ConcurrencyCheck]` on `short`, `int`, or `long`: increment the value in code before `SaveChangesAsync()`.
- A stale write raises `DbUpdateConcurrencyException`.
- A conflict can surface at `CommitTransactionAsync()` after `SaveChangesAsync()` succeeded.

## Query result cache

```csharp
List<Order> recent = await ctx.Orders
    .Where(o => o.Status == 1)
    .OrderByDescending(o => o.Total)
    .Take(20)
    .WithCache("recent_orders", ttl: TimeSpan.FromSeconds(30), strict: true)
    .ToListAsync();
```

The cache serves single-table autocommit reads only. Joins, views, and explicit transactions read live storage.

## Migrations

`dotnet ef migrations add <Name>` and `dotnet ef database update` work. Supported operations:

| Operation | SQL shape |
| --- | --- |
| Create / drop / rename table | `CREATE TABLE IF NOT EXISTS`, `DROP TABLE`, `ALTER TABLE ... RENAME TO` |
| Add / drop / rename column | `ALTER TABLE ... ADD COLUMN`, `DROP COLUMN`, `RENAME COLUMN ... TO` |
| Alter nullability | `ALTER TABLE ... ALTER COLUMN ... SET NOT NULL` or `DROP NOT NULL` |
| Add / drop check constraint | `ADD CONSTRAINT ... CHECK (...)`, `DROP CONSTRAINT` |
| Add / drop foreign key | `ADD CONSTRAINT ... FOREIGN KEY ... REFERENCES`, `DROP CONSTRAINT` |
| Unique constraint / alternate key | `CREATE UNIQUE INDEX`, `ALTER TABLE ... DROP INDEX` |
| Create / drop / rename index | `CREATE [UNIQUE] INDEX IF NOT EXISTS`, `ALTER TABLE ... DROP INDEX`, `RENAME INDEX ... TO` |
| Column storage | Inline `STORAGE X`, `ALTER COLUMN ... SET STORAGE X` (`HasStorage(...)`) |
| Rewrite stored rows | `migrationBuilder.RewriteStorage(...)` runs `ALTER TABLE ... REWRITE STORAGE [INLINE]` |
| Comments | `COMMENT ON TABLE / COLUMN / INDEX ... IS ...` |
| Views | `migrationBuilder.CreateView(...)`, `DropView(...)`, `RenameView(...)` |
| Truncate | `migrationBuilder.TruncateTable(...)` |
| Seed data / raw SQL | `INSERT INTO ...`, passed through |

Limits:

- No in-place column type change. Plan a manual migration (new column, copy, drop). A nullability change works when the stored type stays the same.
- `DropCheckConstraint` emits `DROP CONSTRAINT`. It finds a named `CHECK` or a named `NOT NULL` constraint.
- No add or drop of a primary key.
- No computed columns.
- Foreign keys run `NO ACTION` or `RESTRICT` on the server. The provider sends `Cascade` and the other actions as `NO ACTION`.
  EF applies them only to tracked dependents. Delete untracked dependents first, or use `DeleteBehavior.Restrict`.
- Foreign-key errors: a missing parent `CADB0304`, a delete of a referenced key `CADB0305`, an update of a referenced key `CADB0306`.
- Foreign-key cycles across two or more tables are not supported. Self-references work.
- A foreign key needs an index that leads with the referencing columns.

Views: map with `modelBuilder.Entity<T>().HasNoKey().ToView("name")`. Keep them out of `SaveChanges()`.
Refresh a materialized view with `ctx.Database.ExecuteSqlRawAsync("REFRESH MATERIALIZED VIEW name")`.

## Other helpers

- `await ctx.Database.TruncateTableAsync("table");` then `ctx.ChangeTracker.Clear();`. It cannot run inside an explicit transaction.
- `await ctx.Database.RewriteStorageAsync("table");` converts stored rows. Pass `inline: true` for the inline form.
- Procedures: `await ctx.Database.ExecuteSqlAsync($"CALL transfer({from}, {to}, {amount})");`.
- Extension functions: map with `HasDbFunction(...).HasName("slugify")`. The provider has no model API for triggers.
- Index comments: `b.HasIndex(u => u.Email, "email_idx").HasComment("...")`.
- Table and column comments use EF Core `HasComment`.

## Prepared statements

The driver auto-prepares repeated EF queries and `SaveChangesAsync()` statements. No EF configuration is needed.
Tune with `MaxAutoPrepare` and `AutoPrepareMinUsages` in the connection string.
