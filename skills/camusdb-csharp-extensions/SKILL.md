---
name: camusdb-csharp-extensions
description: Writes, reviews, and deploys C# code inside CamusDB. Covers inline functions (CREATE FUNCTION ... LANGUAGE csharp AS $$ ... $$, CREATE OR REPLACE FUNCTION, DROP FUNCTION, CALLED ON NULL INPUT), inline triggers (CREATE TRIGGER ... LANGUAGE csharp, NEW, OLD, Sql.Set), inline procedures (CREATE PROCEDURE ... LANGUAGE csharp), DLL extensions built on CamusDB.Extensions.Abstractions ([CamusFunction], [CamusTableFunction], [CamusAggregate], ICamusTrigger, [CamusProcedure]), CREATE EXTENSION, ALTER EXTENSION, EXTERNAL NAME, CALL, GRANT EXECUTE, SHOW FUNCTIONS, SHOW PROCEDURES, SHOW TRIGGERS, SHOW EXTENSIONS, and the settings inline_functions_enabled, inline_triggers_enabled, inline_procedures_enabled, and extension_assemblies. Use it when adding custom SQL functions, triggers, aggregates, or procedures, choosing inline code or a DLL, or fixing CADB08xx errors such as CADB0818, CADB0822, CADB0823, CADB0834, CADB0838, CADB0839, CADB0840, CADB0841, CADB0844, CADB0845, CADB0846, CADB0848, CADB0851, or CADB0852.
---

# CamusDB C# extensions

CamusDB runs C# code inside the server process. The code is called from SQL.
There are two forms:

- **Inline code.** A `CREATE FUNCTION`, `CREATE TRIGGER`, or `CREATE PROCEDURE`
  statement holds a C# body in dollar quotes. No DLL. The operator turns each feature on. Users with
  the right privileges then create the objects.
- **DLL extensions.** A reviewed class library that the operator copies to every
  node and lists in `config.yml`. A superuser installs it in each database with
  `CREATE EXTENSION`.

Other skills cover nearby topics:

- `camusdb-sql`: the SQL that calls a function or fires a trigger.
- `camusdb-transactions`: the failed-statement rule, rollback-only transactions,
  and retries.
- `camusdb-local-dev`: `config.yml`, restarts, and cluster setup.
- `camusdb-troubleshooting`: error codes outside `CADB08xx`.

## Workflow

1. Choose inline code or a DLL with the table in "Choose inline or DLL".
2. Inline: confirm that the operator set the feature flag on every node and
   restarted. See "Enable inline code".
3. Write the body. Read [references/inline-code.md](references/inline-code.md)
   for the allowed types, the allowed code, and the budgets.
   For a DLL, read [references/dll-extensions.md](references/dll-extensions.md).
4. In a cluster, run function, procedure, trigger, and extension DDL on the
   database's schema leader. Another node returns `CADB0099` and names the leader.
5. Check the result with `SHOW FUNCTIONS`, `SHOW PROCEDURES`, `SHOW TRIGGERS`, or
   `SHOW EXTENSIONS`.
6. On a `CADB08xx` error, read
   [references/error-codes.md](references/error-codes.md).

## Choose inline or DLL

| Need | Use |
| --- | --- |
| A scalar calculation in SQL, no deploy step | Inline function |
| Normalization, validation, or audit rows on one table | Inline trigger |
| A table function (rows from C#) | DLL |
| A custom aggregate | DLL |
| A multi-statement operation behind one `CALL` | Inline procedure |
| A `CALL` that needs code outside the inline allowlist | DLL |
| Code outside the inline allowlist (for example, files or networking) | DLL. Unsafe list only, after review. |
| A function that must read the clock or `Random` | DLL with `IsVolatile = true`. Inline functions refuse them. |
| No operator access to the nodes | Inline, if the operator enabled it |

Inline code is checked against an allowlist and runs under time, memory, and
array budgets. DLL code has no budget: CamusDB cannot stop a DLL method that
never returns.

## Enable inline code

All three features are off by default. Each has its own flag:

```yaml
inline_functions_enabled: true
inline_triggers_enabled: true
inline_procedures_enabled: true
```

- Set the same value on every node. The scope is the cluster.
- Restart each node after a change.
- A disabled flag blocks only new definitions. Existing functions and procedures
  stay callable. Existing triggers still fire.
- With the flag off, the `CREATE ... LANGUAGE csharp` statement fails with
  `CADB0841`. A server build with no compiler gives the same code.
- The browser playground cannot compile inline code or load DLLs.

## Inline functions

```sql
CREATE FUNCTION slugify(s STRING) RETURNS STRING LANGUAGE csharp AS $$
    return s.Trim().ToLowerInvariant().Replace(' ', '-');
$$;

SELECT slugify('  New Book  ');  -- 'new-book'
SHOW FUNCTIONS;
SHOW CREATE FUNCTION slugify;
```

- The body is the statements of one C# 12 method. Use the parameter names and
  case of the declaration. Common namespaces, such as LINQ and regex, are imported.
- If the body contains `$$`, use a tag: `$body$ ... $body$`.
- Names are not case-sensitive. There are no overloads and no default arguments.
  A built-in name, or a function of an extension that the node loads (installed
  or not), returns `CADB0842`.
- Allowed types: `INT64`, `FLOAT64`, `FLOAT32`, `BOOL`, `STRING`, `UUID`,
  `BYTES`, `DATETIME`, `NUMERIC`, and `ARRAY(E)` of those except `BYTES`.
  `OID`, `DATE`, `JSONB`, and nested arrays are refused.
- The default is `RETURNS NULL ON NULL INPUT`. A NULL argument returns NULL and
  the body does not run. Add `CALLED ON NULL INPUT` to receive nullable C#
  arguments. A body can always return null.

```sql
CREATE OR REPLACE FUNCTION display_label(s STRING) RETURNS STRING
CALLED ON NULL INPUT LANGUAGE csharp AS $$
    return s ?? "untitled";
$$;

ALTER FUNCTION slugify OWNER TO app_owner;
DROP FUNCTION IF EXISTS slugify;
```

An inline function is deterministic. It cannot run SQL, call another SQL
function, read the clock, use `Random`, or call `Guid.NewGuid`. Use ordinal
string comparisons when all nodes must agree. A custom sort comparison, such as
`List<T>.Sort((a, b) => ...)`, is refused; sort with `OrderBy` and a key, or
`StringComparer.Ordinal`. A stored body that uses one returns `CADB0845`.

### Dependencies

- `DROP FUNCTION`, or a replace that changes the parameter or result types,
  fails with `CADB0844` while a view, a materialized view, a `CHECK`, or an
  inline trigger calls the function.
- A replace that changes only the body keeps the owner and the dependents.
  Dependents use the new body in later statements. A materialized view keeps
  its stored rows until `REFRESH`.
- A deterministic column default is computed once, at table creation. A new
  body does not change it.

### Compilation across nodes

- The schema replicates the source, not a DLL. Each node compiles it at first use.
- `SHOW FUNCTIONS` lists inline functions only, not DLL members. Its `state`
  column shows the compile state on this node: `not compiled`, `compiled`, or
  `failed:` with a reason. An `unloading` row is old code that a running statement holds.
- A node that cannot compile required code fails the statement with
  `CADB0845`. Upgrade every node before you use an API that a new server build
  allows.
- Compile rate limit: a user who is not a superuser can run at most
  `max_inline_definitions_per_user_per_minute` (default `60`) inline function,
  procedure, and trigger definitions per minute. The next returns `CADB0848` (HTTP 429). See
  [references/inline-code.md](references/inline-code.md).

## Inline triggers

```sql
CREATE TABLE posts (id INT64 PRIMARY KEY, title STRING, slug STRING);
CREATE TABLE post_audit (
  id OID PRIMARY KEY DEFAULT (gen_id()), op STRING, post_id INT64
);

CREATE TRIGGER normalize ON posts BEFORE INSERT, UPDATE LANGUAGE csharp AS $$
    if (NEW!.title is { } title)
        NEW.slug = slugify(title);
$$;

CREATE TRIGGER audit ON posts AFTER INSERT, UPDATE, DELETE LANGUAGE csharp AS $$
    await Sql.Set("op", Operation.ToString()).Set("id", (OLD ?? NEW)!.id)
        .ExecuteAsync("INSERT INTO post_audit (op, post_id) VALUES (@op, @id)");
$$;
```

- `NEW` and `OLD` are typed from the table. `NEW` is null for `DELETE`. `OLD`
  is null for `INSERT`.
- Change `NEW` only in a `BEFORE INSERT` or `BEFORE UPDATE` trigger. `OLD` is
  read-only. A change to `NEW` in an `AFTER` trigger returns `CADB0818` when it fires.
- Run SQL with `Sql`: bind with `Set`, then `await ExecuteAsync` or
  `QueryAsync`. The parameters clear after each SQL operation.
- Pass constant SQL text: a literal, or literals joined with `+`. SQL built
  from row values, or these methods used as delegates, fail with `CADB0839`.
  The SQL runs with the owner's privileges, so bind every value with `Set`.
- Call a database inline function as a C# method. Its NULL rule and budget apply.
- A trigger may use `DateTime.UtcNow` and `Guid.NewGuid`. A function may not.
- Await each `Sql` operation where you start it. A call with no `await`,
  `Task.Run`, `Task.Delay`, and an `await` inside a lambda or local function are
  refused (`CADB0839`).
- A throw fails the statement with `CADB0818`. A caught nested SQL failure
  still leaves the transaction rollback-only (`CADB0823`).

For the body names, the row API, and column-name rules, read
[references/inline-code.md](references/inline-code.md).

### Trigger rules for both forms

- A trigger fires once per affected row, in creation order, inside the
  statement's transaction. Nested SQL shares that transaction.
- `BEFORE` runs before validation. The final row must still pass type,
  `NOT NULL`, length, foreign-key, and `CHECK` rules. `BEFORE DELETE` cannot
  change the row, but it can throw to stop the delete.
- `AFTER` runs after the statement writes all rows and passes foreign-key
  checks.
- Triggers fire for `INSERT`, `UPDATE`, `DELETE`, `RETURNING`,
  `INSERT ... SELECT`, DML from procedures and triggers, and the typed HTTP and
  gRPC write APIs.
- Triggers do not fire for `TRUNCATE`, TTL expiry, schema backfills and
  rewrites, materialized-view refresh, restore, or dropped-table recovery.
  So an audit trigger cannot record every change. Control table access with
  privileges.
- On `ON CONFLICT` and `UPSERT`, `BEFORE INSERT` runs on each proposed row. A
  conflict update then fires the `UPDATE` triggers. A skipped row fires nothing
  more.
- A `BEFORE` trigger must not change, through `Sql`, a row that the outer
  statement already read and still writes. That fails with `CADB0825`.
- Create triggers on plain tables only. A recovered dropped table has no
  triggers. Recreate them.

### Trigger recompilation

The first fire after a table or inline-function change recompiles the body on
each node. Dropping or renaming a column that the body names fails with
`CADB0530`; dropping or retyping a called function fails with `CADB0844`. A
column type change is not checked: if the body no longer compiles, writes fail
with `CADB0845`. Read the details in [references/inline-code.md](references/inline-code.md).

## Inline procedures

```sql
CREATE PROCEDURE restock(sku STRING, quantity INT64) LANGUAGE csharp AS $$
    if (sku is null || quantity is not > 0)
        throw new ArgumentException("A SKU and positive quantity are required");

    await Sql.Set("sku", sku).Set("quantity", quantity)
        .ExecuteAsync("UPDATE inventory SET stock = stock + @quantity WHERE sku = @sku");
$$;

CALL restock('A-42', 10);             -- returns the number of changed rows
GRANT EXECUTE ON PROCEDURE restock TO warehouse_app;
SHOW PROCEDURES;
SHOW CREATE PROCEDURE restock;
DROP PROCEDURE IF EXISTS restock;
```

- Parameters are nullable C# values. Check them for null in the body.
- The SQL rules are those of inline triggers: constant text, values through
  `Sql.Set`, and one `await` per operation.
- The SQL shares the transaction of the `CALL` and runs with the **owner's**
  privileges. So a caller can do this one operation without write access to the table.
- DDL, transaction control, and a nested `CALL` are refused. A throw returns
  `CADB0822` and rolls back the changes of the call.
- Procedures and functions share one namespace. There are no overloads.
  A name in use returns `CADB0851`.
- `CREATE OR REPLACE PROCEDURE` keeps the owner and the grants.

## Privileges and ownership

| Action | Needs |
| --- | --- |
| `CREATE FUNCTION`, `CREATE PROCEDURE` | `CREATE` on the database, or superuser. The creator owns it. |
| `CREATE OR REPLACE FUNCTION` | `CREATE` and ownership, or superuser |
| `DROP FUNCTION`, `ALTER FUNCTION ... OWNER TO` | Ownership, or superuser |
| `ALTER PROCEDURE ... OWNER TO` another user | Superuser |
| `SHOW FUNCTIONS`, `SHOW CREATE FUNCTION` | `SELECT` or `CREATE` on the database |
| A function call | A grant in the database, and `EXECUTE`, which `PUBLIC` has by default |
| `CALL` | `EXECUTE` on the inline procedure or on the extension, ownership, or superuser |
| `GRANT`, `REVOKE EXECUTE` | Superuser, or the owner of the inline routine |
| `CREATE TRIGGER` (both forms) | `ALTER` on the table |
| `DROP TRIGGER` | `ALTER` or superuser. The owner of an inline trigger can also drop it, if the database is still visible to the owner. |
| `SHOW TRIGGERS`, `SHOW CREATE TRIGGER` | `SELECT` or `ALTER` on the database |
| `CREATE`, `ALTER`, `DROP EXTENSION` | Superuser |
| `SHOW EXTENSIONS` | Superuser. Node-local. |

- `EXECUTE` is not part of `ALL PRIVILEGES`. A refused call returns `CADB0517`.
  Before you revoke or grant for `PUBLIC`, read "EXECUTE grants" in
  [references/inline-code.md](references/inline-code.md).
- If a function owner is dropped, only a superuser can change the function. If a
  procedure owner is dropped, `CALL` fails with `CADB0852` until a superuser assigns one.
- An inline trigger's SQL runs with the **owner's** privileges, not the
  writer's. Grant the owner what that SQL needs. Changes to `NEW` stay part of
  the writer's own write. In that SQL, `current_user()` returns the owner. To
  record the writer, set a column to `current_user()` in the write and copy it from `NEW`.
- If the trigger owner is dropped, each fire fails with `CADB0846`, also when a new
  user has the same name.
- A trigger created with authentication off has no owner. After you enable
  authentication, its nested SQL fails with `CADB0846`. Recreate it under an owner.
- A DLL trigger uses the writer's privileges. For audit tables, read
  [references/dll-extensions.md](references/dll-extensions.md).

## DLL extensions in short

```sql
CREATE EXTENSION text_utils VERSION '1.0.0';  -- pin the version in deploy scripts
SELECT text_utils.greet('ann');
CREATE TRIGGER audit ON orders AFTER INSERT, UPDATE, DELETE
EXTERNAL NAME 'MyCompany.Ext.AuditTrigger';
CALL transfer('alice', 'bob', 30);
ALTER EXTENSION text_utils UPDATE TO '2.0.0';
DROP EXTENSION text_utils;
SHOW EXTENSIONS;
```

- Pin a minor version of `CamusDB.Extensions.Abstractions` that is not newer
  than your servers. `0.17.*` works with 0.17, 0.18, and 0.19 servers. A DLL
  built on a newer contract fails with `CADB0803`, and the server does not start.
- Declare `[assembly: CamusExtension("name", "1.0.0")]` once.
- Copy the DLL to every node, list its absolute path in `extension_assemblies`,
  and restart. The DLL is not replicated.
- The database records the name, version, DLL SHA-256, and a dependency
  hash. A node without that exact build fails statements that use it with
  `CADB0834`. Give each unsafe extension its own folder.
- Safe mode is not a sandbox. Deploy reviewed code only.

Read [references/dll-extensions.md](references/dll-extensions.md) for the
attributes, signatures, types, deploy steps, and rolling upgrade.

## Side effects and retries

- `Sql` writes commit and roll back with the outer statement.
- CamusDB can retry a statement after a serializable conflict or a schema
  change. A network call, a file write, or an in-memory counter can then run
  more than once. Make such effects idempotent, or do them after commit.
- After a nested SQL error, the transaction is rollback-only, even when the
  code catches the exception. There are no savepoints. A return then fails with
  `CADB0823`. A `COMMIT` rolls back with `CADB0824`.
- Triggers and procedures nest up to 16 levels (`CADB0819`). Their writes count
  against `max_mutations_per_transaction`.
- `CANCEL QUERY` does not stop a running inline call. Its call budget stops it.
  To bound a statement that calls a function on many rows, set the cluster
  setting `statement_timeout_ms`. Over it, the statement returns `CADB0562`.

## Common mistakes

- Creating inline code before the operator sets the flag for that kind of object on
  every node and restarts (`CADB0841`).
- An `OID`, `DATE`, or `JSONB` parameter in an inline signature (`CADB0839`).
- `DateTime.UtcNow`, `Random`, or `Guid.NewGuid` in an inline function. Use a
  trigger, or a volatile DLL function.
- A regex call with no match timeout, or a deferred LINQ chain kept in a
  local. Both are refused. Call `ToList` or `ToArray`.
- Dropping the user who owns an inline trigger, or turning on authentication
  after you created inline triggers with it off. Fires then fail with `CADB0846`.
- A procedure with a superuser owner and `EXECUTE` for `PUBLIC`. Every user then
  runs its SQL with superuser rights.
- An HTTP call or an email inside a trigger. A statement retry can repeat it.

## References

Read these files in this skill:

- [references/inline-code.md](references/inline-code.md): read before you write
  an inline body, or grant `EXECUTE`. Types, NULL rules, allowed code, trigger body
  names, SQL text, procedures, recompilation, budgets, and settings.
- [references/dll-extensions.md](references/dll-extensions.md): read before you
  build, deploy, install, or upgrade a DLL extension. Attributes, signatures,
  supported values, typed trigger rows, procedures, dependency hash, safe and
  unsafe lists, and `SHOW EXTENSIONS`.
- [references/error-codes.md](references/error-codes.md): read when you see any
  `CADB08xx` code.

Public docs, under `https://camusdb.github.io/docs/` (append the page name):

- `csharp-extensions` (`#inline-functions`, `#compile-rate-limit`,
  `#inline-triggers`, `#trigger-recompilation-and-ownership`, `#inline-procedures`,
  `#create-an-extension-project`, `#deploy-extensions`).
- `configuration` (`#inline-c-functions-and-triggers`), `settings-reference`
  (`#inline-c-functions-and-triggers`, `#statement-timeout`).
- `functions-set-returning` (`#row-limit`) for the table function row cap.
- `error-codes`, `sql-expression-syntax` (dollar quotes), `sql-transactions`
  (`#failed-statements`), `logical-dump-and-reimport`.
- `joins-and-subqueries` (`#lateral`, table-function arguments),
  `sql-authentication` (`#routine-execute`).
