# Inline C# code reference

Read this file before you write the body of an inline function
(`CREATE FUNCTION ... LANGUAGE csharp`), an inline trigger
(`CREATE TRIGGER ... LANGUAGE csharp`), or an inline procedure
(`CREATE PROCEDURE ... LANGUAGE csharp`). Read it also before you grant `EXECUTE`.

## Syntax

```sql
CREATE [OR REPLACE] FUNCTION name(param TYPE [, ...]) RETURNS TYPE
  [CALLED ON NULL INPUT | RETURNS NULL ON NULL INPUT]
  LANGUAGE csharp AS $$ ...C# statements... $$;

ALTER FUNCTION name OWNER TO user_name;
DROP FUNCTION [IF EXISTS] name;
SHOW FUNCTIONS;
SHOW CREATE FUNCTION name;

CREATE TRIGGER name ON table {BEFORE | AFTER} event [, event ...]
  LANGUAGE csharp AS $$ ...C# statements... $$;
-- event: INSERT, UPDATE, DELETE

SHOW TRIGGERS [ON table];
SHOW CREATE TRIGGER name ON table;
DROP TRIGGER name ON table;

CREATE [OR REPLACE] PROCEDURE name(param TYPE [, ...])
  LANGUAGE csharp AS $$ ...C# statements... $$;

CALL name(expr [, ...]);
ALTER PROCEDURE name OWNER TO user_name;
DROP PROCEDURE [IF EXISTS] name;
SHOW PROCEDURES;
SHOW CREATE PROCEDURE name;
```

- Dollar quotes: `$$ ... $$` or `$tag$ ... $tag$`. Use a tag when the body
  contains `$$`. Outside these bodies, a bare `$` is a syntax error
  (`CADB0406`).
- `FUNCTION`, `RETURNS`, `CALLED`, `INPUT`, `LANGUAGE`, and `csharp` stay
  usable as identifiers.
- `SHOW CREATE TRIGGER` returns `EXTERNAL NAME` for a DLL trigger, or the
  dollar-quoted C# for an inline trigger.
- `SHOW TRIGGERS` lists both forms, with timing, events, form, owner, and
  source hash where it applies.
- `SHOW FUNCTIONS` has a `state` column with the compile state on this node:
  `not compiled`, `compiled`, or `failed:` with a reason.
- A function name cannot be a built-in name, or the name of a function of an
  extension that the node loads, even if the database does not install it.
  A name in use returns `CADB0842`.
- A function call needs a grant in the database, and `EXECUTE`. `PUBLIC` has
  `EXECUTE` on functions by default.

## Types

| SQL type | C# type |
| --- | --- |
| `INT64` | `long` |
| `FLOAT64` | `double` |
| `FLOAT32` | `float` |
| `BOOL` | `bool` |
| `STRING` | `string` |
| `UUID` | `Guid` |
| `BYTES` | `byte[]` |
| `DATETIME` | `DateTime` |
| `NUMERIC` | `decimal` |
| `ARRAY(E)` | `IReadOnlyList<T?>`, where `E` is one of the types above except `BYTES`. Elements are nullable. |

- Not supported in an inline signature: `OID`, `DATE`, `JSONB`, nested arrays.
  A refused signature gives `CADB0839`.
- A `NUMERIC` value must fit a .NET `decimal`. A value that does not fit fails
  with `CADB0810`.

## NULL rules

| Clause | Behavior |
| --- | --- |
| `RETURNS NULL ON NULL INPUT` (default) | Any NULL argument gives NULL. The body does not run. |
| `CALLED ON NULL INPUT` | The body runs. Arguments are nullable C# values. |

The body can always return `null`. That gives SQL NULL.

## Allowed code

The rules for triggers apply to the SQL of procedures too.

Allowed in functions and triggers:

- Local variables, loops, local functions, lambdas, pattern matching,
  exceptions, strings, numeric operations, supported collections, and LINQ.

Refused in functions and triggers:

- Files, networking, processes, reflection, unsafe code, threads and tasks.
- Some allocation, formatting, and deeply nested type shapes.
- A deferred LINQ chain kept in a local. Call `ToList` or `ToArray` first.
- A regex call with no match timeout.
- A custom sort comparison, such as `List<T>.Sort((a, b) => ...)` or
  `Comparer<T>.Create(...)`. Sort with `OrderBy` and a key, or use a built-in
  comparer such as `StringComparer.Ordinal`. A stored function or trigger that
  uses one returns `CADB0845` until you replace its body.

Refused in functions only:

- Async bodies and SQL calls.
- Calls to other SQL functions.
- The clock, `Random`, and `Guid.NewGuid`.

Refused in triggers only:

- An `await` on anything other than a `Sql` operation.
- A `Sql` operation with no `await`. Await each one where you start it.
- `Task.Run`, `Task.Delay`, and an `await` inside a lambda or local function.
- SQL text in `Sql.ExecuteAsync` or `Sql.QueryAsync` that is not a
  compile-time constant, and these methods taken as delegates. See "SQL text
  in a trigger or procedure".

Triggers may use `DateTime.UtcNow` and `Guid.NewGuid`.

Every type and member must be on the allowlist. `CADB0839` lists each refused
construct with its body position. `CADB0838` gives compiler errors with line
and column.

## Names in a trigger body

| Name | Use |
| --- | --- |
| `NEW`, `OLD` | Generated nullable row properties, typed from the table. `NEW` is null for `DELETE`. `OLD` is null for `INSERT`. |
| `Operation`, `Timing`, `TableName`, `TriggerName` | The event and the trigger metadata. |
| `Sql` | Bind typed parameters with `Set`, then `await ExecuteAsync` or `QueryAsync` with constant SQL text. Parameters clear after that SQL operation. |
| `Context` | The `ITriggerContext` row API. Use it for columns with no generated property. |
| An inline-function name of this database | Call it as a C# method. Its NULL rule and budget apply. |

Column-name rules:

- A C# keyword column uses a verbatim property: `NEW.@class`.
- Use the row API for a column that collides with a context name, starts with
  `__camus`, or has no supported property type:

```csharp
var t = Context.New!.GetString("Timing");
Context.New!.Set("Timing", "x");
```

Row rules:

- Change `NEW` only in `BEFORE INSERT` or `BEFORE UPDATE`.
- `OLD` is read-only. A change to `NEW` in an `AFTER` trigger returns `CADB0818`
  when the trigger fires.

## SQL text in a trigger or procedure

The SQL text for `Sql.ExecuteAsync` or `Sql.QueryAsync` must be a compile-time
constant: a literal, or literals joined with `+`. Pass values with `Sql.Set`.

```csharp
await Sql.Set("note", NEW!.note)
    .ExecuteAsync("UPDATE audit_notes SET note = @note WHERE id = 1");
```

- SQL text built from row values fails with `CADB0839`.
- Taking `ExecuteAsync` or `QueryAsync` as a delegate also fails with
  `CADB0839`.
- The SQL runs with the owner's privileges. Text joined from untrusted values
  would expose those rights.
- The SQL shares the transaction of the statement that fired the trigger or called
  the procedure. It also uses the schema edition of that transaction.
- The settings `max_buffered_result_rows` and `max_buffered_result_bytes` apply to
  nested queries.
- If the body catches the error of a nested SQL statement and returns, the outer
  statement returns `CADB0823`.
- In this SQL, `current_user()` returns the owner, not the writer. To record the
  writer in an audit row, the writer's statement sets a column to
  `current_user()`, and the trigger copies it from `NEW`.

## Inline procedures

- `CREATE PROCEDURE` needs `inline_procedures_enabled: true` and the `CREATE`
  privilege on the database.
- Parameters are nullable C# values. Check each one for null.
- DDL, transaction control, and a nested `CALL` are refused.
- `CALL` returns the number of changed rows and no result set. Send it with the
  non-query API of your client. You cannot prepare it.
- An exception in the body returns `CADB0822`.
- Procedures and functions share one namespace, with no overloads. A name in use
  returns `CADB0851`.
- A replacement keeps the owner and the grants. Only a superuser can transfer a
  procedure to another user.
- With authentication on, the SQL runs with the current privileges of the owner. If
  the owner was dropped, `CALL` returns `CADB0852` until a superuser assigns a new
  owner with `ALTER PROCEDURE name OWNER TO user`.
- Procedures share the compile rate limit and the runtime budgets of inline functions.

In a cluster:

- During a rolling upgrade, `CREATE`, `DROP`, and `ALTER PROCEDURE` return
  `CADB0856` if a node that responds has a build that cannot apply the change. The
  error names the nodes. In an explicit transaction, `COMMIT` does the check again.
- The check skips a node that does not answer in two seconds.
- A successful change waits until all live nodes apply it. If a node takes too long,
  the statement returns a timeout, but the change is committed. Check the definition
  with `SHOW CREATE PROCEDURE` before you retry.

## EXECUTE grants

```sql
GRANT EXECUTE ON PROCEDURE app.restock TO warehouse_app;
GRANT EXECUTE ON EXTENSION geo TO myapp;      -- all functions and procedures of it
REVOKE EXECUTE ON FUNCTION slugify FROM PUBLIC;
SHOW GRANTS FOR PUBLIC;
```

| Routine | Who can call it by default |
| --- | --- |
| Inline function, extension function | `PUBLIC` (all users) |
| Inline procedure | The owner and superusers |
| Extension procedure | Superusers |

- A superuser can grant `EXECUTE`. The owner of an inline routine can too.
- A name with no database refers to the current database. Built-in functions need no
  grant.
- A refused call returns `CADB0517`. `ALL PRIVILEGES` does not include `EXECUTE`.
- `CREATE OR REPLACE` keeps the grants. A drop and a new create go back to the
  defaults.
- A change for `PUBLIC` is transactional DDL. In a cluster, upgrade all nodes first.
  An older live node makes it fail with `CADB0856`.
- A revoke can return a warning with the objects that still use the function. Column
  defaults, `CHECK` constraints, and triggers can still call it.
- `EXECUTE` for `PUBLIC` on a procedure that a superuser owns returns a warning. Its
  SQL runs with the owner's privileges. Ask the user first.

## Trigger recompilation and ownership

- The first fire after a table change or an inline-function change recompiles
  the body on each node.
- Dropping or renaming a column that the body names fails with `CADB0530`.
- Dropping an inline function that the body calls, or replacing it with other
  parameter or result types, fails with `CADB0844`. Drop or rewrite the
  trigger first.
- These checks match names in the source conservatively. A local variable
  with the same name also matches. A string equal to a column name counts as a
  reference.
- Column type changes are not checked. If the body no longer compiles, each
  write that fires it fails with `CADB0845` until you replace the trigger.
- If the owner is dropped, each fire fails with `CADB0846`.
- A trigger created with authentication off has no owner. `SHOW TRIGGERS`
  shows an empty owner. After authentication is enabled, its nested SQL fails
  with `CADB0846`, even when a superuser fires it. A `BEFORE` trigger that only
  changes `NEW` still works. A superuser can drop the trigger and create it
  again under an owner with the needed grants.

## Budgets

Each function call, procedure call, and trigger fire runs under these budgets:

| Limit | Default | Setting |
| --- | --- | --- |
| Time per call or fire | 1 second | `inline_function_call_timeout_ms` |
| Managed allocation per call or fire | 16 MiB | `inline_function_allocation_limit_bytes` |
| Elements in `new T[n]` | 1,048,576 | `inline_function_array_limit` |
| Source size | 64 KiB of UTF-8 | `inline_function_source_limit_bytes` |
| Compile deadline, including the wait for a slot | 10 seconds | `inline_function_compile_timeout_ms` |
| Concurrent compiles on one node | 2 | `inline_function_compile_concurrency` |
| Inline functions per database | 256 | `max_inline_functions_per_database` |

- A runtime budget overrun fails the statement with `CADB0840`. The message
  names the setting.
- Recursion that is too deep for the stack also returns `CADB0840`.
- The checks run between framework calls. One framework call can finish before
  CamusDB finds the overrun.
- A budget error skips pending `finally` blocks in the body.
- In a trigger, time and memory spent in nested SQL do not count against the
  C# budget. SQL resource limits and the transaction mutation limit still apply.
- `CANCEL QUERY` does not stop a running inline call. Its budget stops it.
- A statement that calls a function on each row of a large table can run long,
  even when each call is in budget. Bound it with the runtime cluster setting
  `statement_timeout_ms`. Over it, the statement returns `CADB0562`.

## Compile rate limit

Each inline function, procedure, and trigger definition compiles C# on the node. `max_inline_definitions_per_user_per_minute` (default
`60`) limits how many of these statements one user can run in a minute. The
next one returns `CADB0848` (HTTP 429), and the message says when to retry.

- A user can run that many at once, then one statement each `60 / value` seconds.
- A statement counts when it reaches the compiler, also if the body does not
  compile. A statement that fails earlier, for example for a missing privilege,
  does not count. Functions, procedures, and triggers share one count.
- The limit does not apply to superusers, or to any user when authentication is off.
- Each node counts separately. A change of schema leader starts a new count.
- It is a runtime cluster setting. `0` or less turns it off.
- To load a dump with many functions, load it as a superuser, or raise the
  setting during the load.

## Settings

All keys need a restart, except `max_inline_definitions_per_user_per_minute`.

| Key | Default | Scope | Notes |
| --- | --- | --- | --- |
| `inline_functions_enabled` | `false` | cluster | Accept `CREATE FUNCTION`. Existing functions still run when off. |
| `inline_triggers_enabled` | `false` | cluster | Accept `CREATE TRIGGER ... LANGUAGE csharp`. Existing triggers still fire when off. |
| `inline_procedures_enabled` | `false` | cluster | Accept `CREATE PROCEDURE`. Existing procedures stay callable when off. |
| `inline_function_call_timeout_ms` | `1000` | cluster | Excludes nested trigger SQL. Zero or less turns it off. |
| `inline_function_allocation_limit_bytes` | `16777216` | cluster | Excludes nested SQL. Zero or less turns it off. |
| `inline_function_array_limit` | `1048576` | cluster | Zero or less turns it off. Other allocations still use the memory budget. |
| `inline_function_source_limit_bytes` | `65536` | cluster | Must be positive. |
| `inline_function_compile_timeout_ms` | `10000` | node | Must be positive. |
| `inline_function_compile_concurrency` | `2` | node | Must be positive. |
| `max_inline_functions_per_database` | `256` | cluster | Zero or less turns it off. |
| `max_inline_definitions_per_user_per_minute` | `60` | cluster | Runtime (`SET CLUSTER SETTING`). Non-superuser inline definitions per user per minute on a node. Over it: `CADB0848`. Zero or less turns it off. |

Use the same cluster-scope values on every node.

## Consistency across nodes

- Use ordinal string comparisons when every node must give the same result.
- Keep server builds and globalization modes the same on all nodes.
  Culture-sensitive comparisons and the last bits of platform math can differ.
- Upgrade every node before you use an API that a new server build allows. A
  node that cannot compile the code fails with `CADB0845`.
