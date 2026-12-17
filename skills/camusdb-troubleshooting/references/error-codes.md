# CamusDB error codes

Read this file when you have a `CADBxxxx` code. Find the row, explain the
meaning, and apply the fix. Source: https://camusdb.github.io/docs/error-codes

## Retry column legend

| Value | Meaning |
| --- | --- |
| `Replay` | Retryable. Roll back and replay the whole transaction from `BEGIN`, with backoff. |
| `Yes` | Retryable as is, usually after a short wait or on another node. |
| `After fix` | Retry only after an outside condition changes, such as fresh credentials or free disk. |
| `Finalize` | Resend the same `COMMIT` or `ROLLBACK` for the same transaction id. Never replay. |
| `No` | Change the request, the data, or the schema first. |
| `Operator` | Needs operator investigation. A blind retry rarely helps. |

A dagger (†) marks a code that the docs' retry guidance does not classify. The
value comes from the code's documented meaning.

## Where the code appears

- HTTP: `{"status": "failed", "code": "CADB0400", "message": "..."}`. A streaming
  response can fail after HTTP `200`; the code is in the last trailer line.
- gRPC: the `camus-error-code` trailer. A batch operation carries it in
  `BatchError`.
- .NET driver: `CamusException.Code`. Engine: `CamusDBException`.

## Driver connection codes

The drivers raise two codes of their own when a request can't reach a node.
The Python driver raises them as `OperationalError`. Its docs say that the .NET
and TypeScript drivers use them the same way. The driver doesn't send the failed
request to another node.

| Code | Meaning | Retry |
| --- | --- | --- |
| `CADB0001` | The driver couldn't connect. The request wasn't sent. | Yes. It is safe to send it again. |
| `CADB0000` | The connection failed after the request was sent. The request can already have executed. | No blind resend. Check the outcome first. |

## CADB00xx: catalog, metadata, storage state

| Code | Name | Meaning | Typical fix | Retry |
| --- | --- | --- | --- | --- |
| `CADB0010` | `DatabaseDoesntExist` | Database never created, dropped, renamed away, or (with auth) the caller has no grant on it. HTTP 404. | Create the database explicitly, fix the name, or grant access. | No |
| `CADB0011` | `TableDoesntExist` | The table does not exist, or the name is empty. | Fix the name or create the table. | No† |
| `CADB0012` | `DatabaseAlreadyExists` | `CREATE DATABASE`, `RELINK`, or a rename targets a name that a database or a database alias has. Also a relink of an orphan database that was already recovered. | Pick another name, or drop the alias. | No |
| `CADB0013` | `TableAlreadyExists` | A table already has the name of a new object or of a renamed table. The code names the kind in the way: a view returns `CADB0524`, and a sequence returns `CADB0542`. | Pick another name, or use `CREATE TABLE IF NOT EXISTS`. | No† |
| `CADB0014` | `SystemSpaceCorrupt` | CamusDB cannot decode or trust persisted metadata, rows, schema, index, or registry data. | Collect logs. Investigate storage. Consider restore. | Operator |
| `CADB0015` | `TableCorrupt` | Reserved for table-level corruption. Rarely surfaced. | Investigate storage. | Operator† |
| `CADB0016` | `IndexDoesntExist` | Reserved for a missing index. Rarely thrown. | Fix the index name. | No† |
| `CADB0017` | `InvalidIndexLayout` | Reserved for an invalid persisted index layout. | Investigate storage. | Operator† |
| `CADB0018` | `DatabaseNameReserved` | Name such as `_system` or `information_schema`. | Pick another name. | No |
| `CADB0019` | `DatabaseCreationIncomplete` | Reserved for older standalone layouts. Not expected today. | Investigate. | Operator† |
| `CADB00297` | `InvalidPageOffset` | Reserved, low-level page offset. Note the five-digit code. | Investigate storage. | Operator† |
| `CADB0096` | `InvalidInformationSchema` | Reserved, invalid information-schema state. | Investigate. | Operator† |
| `CADB0097` | `InvalidPageLength` | Reserved, low-level page length. | Investigate storage. | Operator† |
| `CADB0098` | `InvalidPageChecksum` | Reserved, low-level checksum mismatch. | Investigate storage. | Operator† |
| `CADB0099` | `InvalidInternalOperation` | Unexpected internal state: planner, replicated index shape, row vanished during update, forwarder response. Also a node whose `key_range_sharding` disagrees with the routing of a table it opens. Also function, procedure, trigger, or extension DDL sent to a node that isn't the database's schema leader; the message names the leader. Also an autocommit `ADD FOREIGN KEY` whose validation waits for an earlier writer to settle; its job resumes. | For schema-leader DDL, send it to the named leader. For the foreign key, let the job resume before more changes. Otherwise capture the statement and logs, and report it. | Operator |

## CADB03xx: integrity constraints

| Code | Name | Meaning | Typical fix | Retry |
| --- | --- | --- | --- | --- |
| `CADB0300` | `DuplicateUniqueKeyValue` | Insert, update, or index backfill violates a unique index or key. | Change the value, or update the existing row. | No |
| `CADB0301` | `NotNullViolation` | `NULL` into a `NOT NULL` column. | Supply a value or a default. | No |
| `CADB0302` | `ValueTooLong` | `STRING` or `BYTES` longer than the column maximum. | Shorten the value or widen the column. | No |
| `CADB0303` | `CheckConstraintViolation` | A row violates a `CHECK`, or an existing check hits incompatible values or a regex failure. A new `CHECK` with known incompatible types is refused when you define it. After an upgrade, a stored `LIKE` pattern in a check uses the new escape rules and can reject a value it accepted before. | Fix the data or the constraint. | No |
| `CADB0304` | `ForeignKeyViolation` | Child row has no parent, or `ADD CONSTRAINT ... FOREIGN KEY` finds orphans. HTTP 409, gRPC `FAILED_PRECONDITION`. | Insert the parent first, or fix orphans. | No† |
| `CADB0305` | `ForeignKeyRestrictDelete` | `DELETE` removes a parent key still referenced. HTTP 409. | Delete or repoint children first. | No† |
| `CADB0306` | `ForeignKeyRestrictUpdate` | `UPDATE` changes a parent key still referenced. HTTP 409. | Update children first, or keep the key. | No† |

## CADB04xx: invalid SQL or input

| Code | Name | Meaning | Typical fix | Retry |
| --- | --- | --- | --- | --- |
| `CADB0400` | `InvalidInput` | The request, input, or SQL shape is invalid. The message names the problem. The causes are many: see "CADB0400 causes" below this table. HTTP 400. | Read the message, then match it in "CADB0400 causes". Fix the request. For `Unknown transaction`, start a new transaction. | No |
| `CADB0401` | `UnknownType` | A type CamusDB cannot handle in that context. Also a known invalid assignment, refused before any row is read. A table with a `BEFORE` trigger checks the assignment after the trigger. | Use a supported type or cast. | No† |
| `CADB0402` | `DuplicatePrimaryKey` | Reserved. Duplicates usually report `CADB0300`. | As for `CADB0300`. | No† |
| `CADB0403` | `DuplicateColumn` | Same column name twice, ignoring case: in a schema, an `INSERT` column list, an `UPDATE` or `ON CONFLICT` `SET` list, or a typed row write. Also a rename to an existing column. Refused before any write. HTTP 400. | Remove or rename the repeated column. | No† |
| `CADB0404` | `UnknownColumn` | Column not present or not visible. | Fix the name. Check quoting. | No |
| `CADB0405` | `UnknownKey` | A named index doesn't exist on the table, for example in a `FORCE_INDEX` hint. In other cases, an internal key mismatch. | Fix the index name in the hint. Otherwise capture and report. | No† |
| `CADB0406` | `SqlSyntaxError` | The parser cannot parse the text. This includes an unknown character outside a literal, quoted identifier, or comment (a stray backslash, a bare `$`), a non-breaking space (U+00A0) or byte-order mark (U+FEFF), a raw line break or tab inside a literal, a comparison chain such as `a = b = c`, and an expression in an `IN` list, such as `IN (x + 1, 2)`. The message gives the line and column. In the current release, a parse failure doesn't abort the explicit transaction. | Fix the SQL. Use backticks for reserved-word identifiers. Retype copied whitespace. Use `E'line\nnext'` for a line break in a literal. Join comparisons with `AND`. Use a subquery or separate comparisons for an `IN` expression. Roll back the transaction anyway. | No |
| `CADB0407` | `InvalidAstStmt` | Parsed, but the shape is unsupported or unusable. Also an unknown function, even on an empty table or in an unused branch. Also a non-query statement sent to the HTTP query endpoint. | Rewrite the statement, or use the right endpoint. | No† |
| `CADB0408` | `SchemaLimitExceeded` | Name longer than `max_identifier_length`, or over `max_columns_per_table`, `max_indexes_per_table`, `max_tables_per_database`, or `max_databases`. Also a rename that would give a database more than eight aliases. | Shorten or reduce. | No |
| `CADB0409` | `InvalidAsOfSystemTime` | A malformed value, a positive offset (`'+10s'`), a future time, a time at or before the epoch, or an unbound parameter. A historical `SELECT` in an explicit transaction (the transaction rolls back). The clause below the outer query: in a subquery, a CTE body, a set-operation operand, or any subquery of `INSERT`, `UPDATE`, `DELETE`, or `CREATE TABLE ... AS`. | Use a past time in autocommit. Write the clause once, on the outer query or on the outer source of `INSERT ... SELECT` or CTAS. Wrap a set operation in a derived table. | No |
| `CADB0410` | `MalformedVector` | Vector `BYTES` not a whole number of 4-byte floats, or empty. | Fix the encoding. | No |
| `CADB0411` | `VectorDimensionMismatch` | Distance operands differ in dimension. | Use matching dimensions. | No |
| `CADB0412` | `InvalidVectorValue` | `NaN` or infinity, or zero vector in `cosine_distance`. | Clean the vector. | No |
| `CADB0413` | `StatementTooDeeplyNested` | Parse tree deeper than 1,000 levels, set operations nested deeper than 64 levels, or `WITH` queries whose expansion copies more than 250,000 parse nodes in one statement. HTTP 400, gRPC `INVALID_ARGUMENT`. | Reduce nesting or CTE reuse, store an intermediate result, or split the statement. | No |
| `CADB0414` | `ColumnStorageNotApplicable` | `STORAGE` on a type without variable-length values. | Use it only on `STRING`, `BYTES`/`BLOB`, `JSONB`, `ARRAY`. | No† |
| `CADB0415` | `InvalidForeignKeyDefinition` | FK target invalid: column count or type, no PK or unique index, a view, a materialized view, or another database. HTTP 400, gRPC `INVALID_ARGUMENT`. | Fix the reference. | No† |
| `CADB0416` | `ForeignKeyCycle` | FK would create a cycle across tables. Self-reference is allowed. | Remove the cycle. | No† |
| `CADB0417` | `NumericValueOutOfRange` | `NUMERIC` outside ±99999999999999999999999999999.999999999. | Scale the value. | No† |
| `CADB0418` | `InvalidJsonText` | Text for a `JSONB` value is not storable: invalid JSON, a `\u0000` escape or lone surrogate, or a number past the PostgreSQL `numeric` limits. HTTP 400. | Fix the text. | No† |
| `CADB0419` | `JsonNestingTooDeep` | A `JSONB` document nests deeper than 512 levels. HTTP 400. | Reduce the nesting. | No† |
| `CADB0420` | `IntegerValueOutOfRange` | `INT64` result outside its range: arithmetic, unary minus, a `SUM` total, a literal, or a conversion. A write or cast outside a declared `SMALLINT` (16-bit) or `INT`/`INTEGER` (32-bit) range, also for defaults, upserts, sequence values, and array elements. A float cast to an integer that is NaN, infinite, or out of range. The statement stores nothing. HTTP 400, gRPC `OUT_OF_RANGE`. | Use `BIGINT`/`INT64`, or `NUMERIC` for a wider exact value, or fix the data. | No† |
| `CADB0421` | `FloatValueOutOfRange` | A float result from finite inputs overflows or underflows, or a `FLOAT64` value does not fit `FLOAT32`. Also `exp` overflow, or underflow to zero, and an angle conversion that overflows or underflows. HTTP 400, gRPC `OUT_OF_RANGE`. | Scale the values, or use `NUMERIC`. | No† |
| `CADB0422` | `JsonbValueTooLarge` | `jsonb_agg` or `jsonb_object_agg` built a value over 268,435,455 bytes. HTTP 400. | Reduce the group size. | No† |
| `CADB0423` | `InvalidIndexExpression` | An expression index key can't be an ordered key: a clock function, a subquery, a time-zone argument, a call that isn't an immutable built-in, or a result type with no ordered key encoding. HTTP 400, gRPC `INVALID_ARGUMENT`. | Use values of the indexed row and immutable built-ins only. | No† |

### CADB0400 causes

`CADB0400 InvalidInput` has many causes. Match the message to a group.

- **Request shape.** A missing name, bad DDL or DML parameters, a bad cast, a
  malformed UUID, duplicate aliases, an invalid transaction priority, invalid
  TTL options, a bad `INSERT ... SELECT` column count, or a bad `GROUP BY`,
  `HAVING`, or `DISTINCT`. `CREATE TABLE` without a primary key. A typed
  `/update` or `/delete` with no filter.
- **Request body.** Malformed JSON on any REST endpoint, also an escaped lone
  surrogate. The message gives the JSON path and byte position. The
  `/v1/cluster/` endpoints have no `code` and put the message in `reason`. Half
  of a UTF-16 surrogate pair in a SQL string parameter or string-array element:
  the message names the parameter and position, even when it is unused.
- **Types.** A comparison, or a `CASE`, `COALESCE`, or `ARRAY[...]` result,
  across types with no rule, such as `5 = '5'` or `ARRAY[1, true]`. Date or
  datetime text in the right form with a field out of range: the message names
  the field, for example that February 2026 has 28 days. An invalid length in a
  cast to `STRING(N)` or `BYTES(N)`.
- **Checked before any row is read**, even on an empty table: a `WHERE`,
  `HAVING`, `JOIN ON`, or `CHECK` condition that isn't boolean (`WHERE 1`); a
  constant division by zero (`SELECT 1 / 0 WHERE FALSE`); a wrong argument
  count; an `ORDER BY` name that two different output columns share; a
  non-integer parameter bound to `LIMIT` or `OFFSET`, or a negative value.
- **Value errors while rows are read.** Division by zero, `sqrt` of a negative
  value, `sign(NaN)`, an infinite angle in `sin`, `cos`, `tan`, or `cot`, an
  `asin` or `acos` input outside `[-1, 1]`, and `INTERVAL` overflow (months or
  days past 32 bits, microseconds past 64 bits, or a timestamp outside years 1
  to 9999). An `ESCAPE` value longer than one character, a `LIKE` pattern that
  ends with its escape character when matching reaches it, and a negative
  `substring` length.
- **Joined writes** (`UPDATE ... FROM`, `DELETE ... USING`). A bare column that
  the target and a source share, an `UPDATE` target row that matches several
  source rows (nothing is written), or a `RETURNING` with a source column or a
  bare `*`.
- **Transactions.** `Unknown transaction`: a handle used after a failed
  statement, after an idle timeout, or on another node. `FOR UPDATE` in an
  optimistic or a read-only transaction. `SET TRANSACTION` after a read or a
  write. `SET TRANSACTION ... READ WRITE` after the snapshot is fixed.
- **Index keys.** An array column, or the same column twice in any letter case,
  in a primary key, unique key, or index key. A descending `STRING` or `BYTES`
  index column.
- **Date patterns.** An unsupported field, such as `TH`, `th`, or `SP`, in `to_char`,
  `to_timestamp`, or `to_date`.
- **Cache hints.** Hints on two table references of one `SELECT`.
- **Schema editions.** A transaction that tries to change its edition.
- **Settings.** `SET CLUSTER SETTING` with an unknown key, a `restart` key (any
  `kahuna.*` key too), or a value of the wrong type. A rule between two settings
  returns `CADB0600` instead.
- **Activity statements.** `CANCEL QUERY @id` or `KILL TRANSACTION @id` with no
  bound value, or a value that isn't a string.

Fixes: for a non-boolean condition, write `WHERE TRUE`. Guard a row divisor
with `CASE WHEN x <> 0 THEN 1 / x END`. Use unique aliases or `ORDER BY 2`. In
a joined write, qualify the column, or aggregate the source per target row
first. Put an extra column in `INCLUDE`, not in the key twice.

## CADB05xx: transactions, schema, prepared statements, auth, objects, statement limits, transaction kill

| Code | Name | Meaning | Typical fix | Retry |
| --- | --- | --- | --- | --- |
| `CADB0501` | `TransactionAlreadyCompleted` | Commit or rollback on a transaction that is no longer active, or Kahuna returned a permanent commit failure. Also a `KILL TRANSACTION` that lost to the transaction's own commit or rollback (the message says that it committed), or whose last commit has no known outcome yet. | Do not resend. Start a new transaction if the work is still needed. | No† |
| `CADB0502` | `TransactionConflict` | Lock conflict, conflicting concurrent write, or `FOR UPDATE` on a held row. Under wait-die, a younger transaction that already holds a lock or a staged write fails at once; an older one waits up to `lock_wait_deadline_ms` (500 ms), then fails. Also a schema change since the transaction started: a table that gained an index or constraint or changed its row layout, another schema change committed while the transaction was open, a view it read that another transaction changed, or a schema lease that wasn't valid from the first write to the commit. Message samples contended keys, names the index and the bounds of a locked range, or names the commit refusal class. | Replay. Shorten transactions. Shard hot rows. | Replay |
| `CADB0503` | `SchemaCatchingUp` | Node is more than one schema version behind, or can't renew its schema lease; it rejects reads and writes for that database. | Retry later or on another node. | Yes |
| `CADB0504` | `TransactionMustRetry` | Transient start, admission, routing, leader, transport, lock-wait, replication-wait, pre-write storage conflict, unservable read range, a read that waited too long for a commit, or a schema leader change during DDL. Also a batched write that waited for another transaction's range lock until `lock_wait_deadline_ms`, a schema change that waited 30 seconds for the database's DDL lock, and a backfill or validation that met an earlier writer whose commit isn't settled (the message names the nodes). | Replay with backoff. Check admission and leadership. For a DDL lock wait, find the holder with `SHOW CLUSTER TRANSACTIONS` (`holds_ddl_lock`). For an unsettled writer, retry after it settles. | Replay |
| `CADB0505` | `TransactionLifetimeExceeded` | Serializable read-write transaction passed its lifetime (1 hour default). | Roll back. Replay. Shorten it. | Replay |
| `CADB0506` | `TransactionMutationLimitExceeded` | Would exceed 20,000 row/index mutations. HTTP 400. | Split into batches. Use `TRUNCATE` to empty a table. | No |
| `CADB0507` | `SpillStorageUnavailable` | Cannot create the spill directory or open a spill file. | Free disk, fix permissions under `data_dir`, or use another node. | No |
| `CADB0508` | `DatabaseHasLiveDescendants` | `DROP DATABASE` on a database with live branches. | Drop the branches first. | No |
| `CADB0509` | `TransactionFinalizeUnresolved` | Commit or rollback has no terminal answer after bounded retries. It may have committed. The node keeps trying to resolve an outcome that its client left, also for an autocommit write. A repeated `COMMIT` on the same handle can return the recorded outcome. | Resend the same finalize for the same id. After an autocommit `CADB0509`, check whether the write or the schema change applied before you send it again. | Finalize |
| `CADB0510` | `OrphanNotFound` | `RELINK TO` or reclamation names an orphan id that doesn't exist, or that was reclaimed. An orphan that was already recovered gives `CADB0012` or `CADB0013`. | Check the orphan id. | No |
| `CADB0511` | `CommentTooLong` | Comment over 65,535 characters (UTF-16 code units). The message names the object and gives the length. | Shorten it. | No |
| `CADB0512` | `UserAlreadyExists` | `CREATE USER` on an existing user. | Use `IF NOT EXISTS`. | No |
| `CADB0513` | `UserDoesNotExist` | `ALTER`/`DROP USER`, `GRANT`, `REVOKE` on a missing user. `GRANT` never creates users. | Create the user first. | No |
| `CADB0514` | `UnsupportedAuthPlugin` | Plugin other than `sha256_password`. | Use `sha256_password`. | No |
| `CADB0515` | `InvalidPrivilege` | Unknown privilege, or invalid for the scope. | Fix the `GRANT`/`REVOKE`. | No |
| `CADB0516` | `AuthenticationFailed` | Credentials missing, invalid, expired, revoked, or rejected. HTTP 401. | Obtain fresh credentials. | After fix |
| `CADB0517` | `InsufficientPrivilege` | Authenticated, but lacks the privilege, also on tables that joins and subqueries read. HTTP 403. The node diagnostics, such as `SHOW ENGINE STATS` and `SHOW SLOW QUERIES`, need a superuser or `MONITOR ON *.*`. `SHOW CLUSTER SETTINGS` and `SET CLUSTER SETTING` need a superuser. Also a call to a routine with no `EXECUTE`, and a cancel or a kill of another user's work by a `MONITOR` account. | Grant the privilege or use a superuser. `ALL PRIVILEGES` includes neither `MONITOR` nor `EXECUTE`. | No |
| `CADB0518` | `TooManyAuthAttempts` | Login rate limit for the account or the source address, or too many password checks at the same time. The second case doesn't change the rate counters. | For a rate limit, wait for the time in the HTTP `Retry-After` header (seconds) or the gRPC `camus-retry-after-ms` trailer. With no such value, retry after a short random delay. | After fix |
| `CADB0519` | `InsecureTransport` | A plaintext request from another host while authentication and TLS are required. An anonymous request gets it too. HTTP 400. | Use HTTPS, or a trusted TLS proxy with `AllowInsecureCredentials`. | No |
| `CADB0520` | `UnknownPreparedStatement` | Handle not on this node, stream, or principal: expired, closed, other stream, other node, or restart. | Prepare again and replay once. On gRPC, prepare on the current stream. | Yes |
| `CADB0521` | `PreparedStatementLimitExceeded` | Count cap, byte budget, or size cap exceeded. | Close handles, reduce distinct SQL shapes, or tune limits. | No |
| `CADB0522` | `AnalyzeRequiresNoPendingWrites` | `ANALYZE` inside a transaction with uncommitted writes. | Commit or roll back first. | No |
| `CADB0523` | `ViewDoesntExist` | Missing view, a statement for the other view kind (such as `DROP VIEW` on a materialized view), or `SHOW STATISTICS FOR` a plain view. | Fix the name or the statement; query base tables' statistics. | No |
| `CADB0524` | `ViewAlreadyExists` | Name taken by a view or materialized view. A table in the way returns `CADB0013`. | Pick another name. | No |
| `CADB0525` | `ViewNotUpdatable` | DML on a view that can't be written through, or on a materialized view. The message names the rule that the view breaks. A simple view over one table is writable. | Write to the base table. | No |
| `CADB0526` | `ViewColumnNotUpdatable` | Write to a computed view column. | Write the base column. | No |
| `CADB0527` | `ViewCheckOptionViolated` | Row fails the view predicate under `WITH CHECK OPTION`. A condition that is `NULL` also fails. | Fix the row. | No |
| `CADB0528` | `ViewRecursionDetected` | View dependencies form a cycle. | Break the cycle. | No |
| `CADB0529` | `CannotChangeViewShape` | `CREATE OR REPLACE VIEW` changes names, types, or order. Only appending is allowed. A view from an earlier release can keep the old `STRING` type of a correlated aggregate subquery column, so a replace with the new type fails. | Drop and recreate. | No |
| `CADB0530` | `DependentObjectsExist` | Change would orphan dependent views, foreign keys, or `CHECK` constraints: a dropped referenced table or column, a dropped backing index, a truncate of a referenced parent, or a `DROP COLUMN` of a column that a check uses (the message names the constraint). Also a drop or rename of a column that an inline C# trigger body references. | Drop the dependent object or constraint first, or rewrite the trigger. | No |
| `CADB0531` | `MaterializedViewNotPopulated` | Read of a `WITH NO DATA` view never refreshed. | Run `REFRESH MATERIALIZED VIEW`. | No |
| `CADB0532` | `RefreshAlreadyInProgress` | Another refresh of the view is running. | Retry after it finishes. | Yes |
| `CADB0533` | `FeatureNotSupported` | Parsed but not implemented, such as `REFRESH ... CONCURRENTLY`, `FOR SHARE`, `FOR KEY SHARE`, `SKIP LOCKED` at Serializable, or a foreign-key action such as `cascade`, `set null`, or `set default`. A correlated subquery in `HAVING`, `JOIN ON`, `ON CONFLICT DO UPDATE`, or a grouped, aggregate, or windowed select list. HTTP 501. | Use the form named in the message. | No |
| `CADB0534` | `ConcurrentSchemaChange` | The definition changed under a derive-and-publish operation. Nothing applied. | Re-read the definition and run again. | Yes |
| `CADB0535` | `SequenceUnavailable` | No confirmed leader for a monotonic counter for `sequence_retry_budget_ms`. Nothing written. HTTP 503. | Run again once the election settles. | Yes |
| `CADB0536` | `InsufficientDiskSpace` | Free space below `min_free_disk_bytes`. Writes refused; reads and DDL still work. HTTP 507. | Free disk or lower the threshold. | After fix |
| `CADB0537` | `SnapshotPrecedesContentsGeneration` | `AS OF SYSTEM TIME` before a `TRUNCATE` cut. | Read at or after the cut, or `CREATE TABLE ... RELINK TO`. | No |
| `CADB0538` | `StatementNotAllowedInTransaction` | A schema statement that can't run in the explicit transaction. With transactional DDL on (the default): `TRUNCATE`, `ALTER TABLE ... REWRITE STORAGE`, `ALTER SEQUENCE ... RESTART`, `CREATE MATERIALIZED VIEW`, `REFRESH MATERIALIZED VIEW`, `CREATE TABLE ... RELINK`, a drop of a materialized view that an interrupted refresh left storage for, a schema change in a second database, or an index build or column fill on a committed table after the transaction changed its schema, wrote its rows, or took row locks. With the setting off, the first three still need autocommit. The refusal aborts the transaction. | Roll back. Run the statement in autocommit, or run the index build or fill first in the transaction. See playbook 26. | No |
| `CADB0539` | `BranchSnapshotProtectionLost` | Branch lost the snapshot protection at its fork point. HTTP 410. | Recreate the branch from the parent. | No |
| `CADB0540` | `LargeValueCorrupt` | Compressed or out-of-line value failed to decompress or checksum. | Investigate storage. | Operator† |
| `CADB0541` | `LargeValueNotResolved` | Internal read decoded an unfetched out-of-line value. | Report it. | Operator† |
| `CADB0542` | `SequenceAlreadyExists` | A sequence already has the name of a new object. | Another name or `IF NOT EXISTS`. | No† |
| `CADB0543` | `SequenceDoesntExist` | Sequence statement or function names a missing sequence. | Fix the name. | No† |
| `CADB0544` | `SequenceExhausted` | Next value would pass `MAXVALUE`. | Raise the limit: `ALTER SEQUENCE name MAXVALUE n` or `NO MAXVALUE`. | No† |
| `CADB0545` | `InvalidSequenceDefinition` | Non-positive increment, `CACHE` < 1, `MAXVALUE` < `MINVALUE`, or `START` out of range. | Fix the definition. | No† |
| `CADB0546` | `SequenceValueNotYetDefined` | `currval`/`lastval` before this transaction drew a value. | Call `nextval` first. | No† |
| `CADB0547` | `SequenceCallNotAllowedHere` | Sequence call where the draw count is unknowable, such as filters or joins. Also a sequence call in a nested `SELECT` without `FROM`, or in a filtered one unless the filter drops the row first. | Move the call. | No† |
| `CADB0548` | `SequenceInUse` | Owned by an identity column, or a default depends on it. | Drop or change the dependent first. | No† |
| `CADB0549` | `SpillLimitExceeded` | Spill would exceed `spill_max_total_bytes` on the node. Nothing kept. HTTP 507. | Let other queries finish, raise the limit, or reduce the spill. | After fix† |
| `CADB0550` | `ReturningResultTooLarge` | `RETURNING` rows do not fit in one gRPC non-query reply. Rolled back. | Use a streaming query endpoint, or the count-only flag. | No† |
| `CADB0551` | `QueryNotFound` | `CANCEL QUERY` found no visible query with that id. | Check the id with `SHOW QUERIES`. | No† |
| `CADB0552` | `QueryNotCancellable` | Write, schema change, or still parsing. | Wait for it to finish. | No† |
| `CADB0553` | `QueryOwnerUnreachable` | Owning node did not answer before the cancel timeout. The query may still run. | Retry the cancel. | Yes† |
| `CADB0554` | `QueryCancelled` | The statement was stopped by `CANCEL QUERY`. Rows already received are real. HTTP 409. | Rerun only if intended. In an explicit transaction, roll back and start again. | No† |
| `CADB0555` | `LockNotAvailable` | `SELECT ... FOR UPDATE NOWAIT` met a held row. The transaction ended. HTTP 409, gRPC `ABORTED`. | Do not replay automatically. Let the application pick other work, or retry later. | No |
| `CADB0556` | `ResultSetTooLarge` | A buffered result passed `max_buffered_result_rows` or `max_buffered_result_bytes`. The statement rolled back, including a write with `RETURNING`. HTTP 400, gRPC `RESOURCE_EXHAUSTED`. | Use a streaming transport, or page with `LIMIT`. | No† |
| `CADB0557` | `StatementTooLarge` | Inline SQL text passed `max_statement_bytes`. Refused before the parse. HTTP 413, gRPC `INVALID_ARGUMENT`. | Bind large values as parameters, or split the statement. | No† |
| `CADB0558` | `ConcurrencyLimitExceeded` | The node reached `max_open_explicit_transactions`, or `cluster_activity_max_concurrent_fan_outs` for the `SHOW CLUSTER` forms. Nothing ran. HTTP 503, gRPC `RESOURCE_EXHAUSTED`. | Retry after a back-off. Find leaked transactions with `SHOW TRANSACTIONS`. | Yes |
| `CADB0559` | `JsonbValueCorrupt` | Stored `JSONB` bytes do not decode: damage, or a value from a newer build. HTTP 500. | Investigate storage and node versions. | Operator† |
| `CADB0560` | `RecursiveQueryLimitExceeded` | A recursive CTE passed `max_recursive_cte_iterations` (default 10,000 steps that produce rows) or `max_recursive_cte_rows` (default 10,000,000 rows, seed rows included). HTTP 400. | Add a stopping predicate. Raise a limit with `SET CLUSTER SETTING` only after you check the query. `0` disables a limit. | No† |
| `CADB0561` | `TableFunctionRowLimitExceeded` | One read of a function in `FROM`, such as `generate_series`, produced more than `max_table_function_rows` rows (default 5,000,000), counted before `WHERE`. A `LIMIT` after a sort or an aggregate can't stop the read. HTTP 400. | Narrow the arguments, or raise the runtime cluster setting. `0` or less disables it. | No |
| `CADB0562` | `StatementTimeout` | The statement ran longer than `statement_timeout_ms` (runtime cluster setting, default `0`, off). It covers reads and writes, also the load of `CREATE TABLE ... AS SELECT`. A commit and schema DDL, such as an index backfill, aren't stopped. An autocommit statement rolls back. In an explicit transaction, the transaction becomes rollback-only. HTTP 400. | Speed up the statement (`EXPLAIN`), or raise the limit. In a transaction, roll back before you retry. See playbook 25. | No† |
| `CADB0563` | `ViewComplexityLimitExceeded` | A view definition at `CREATE`, or the view expansion of a statement, passed a view limit, such as `max_view_expanded_relations` or `max_view_expanded_nodes`. The message names the setting. HTTP 400. | Flatten the view graph, or raise the named runtime setting. `0` or less disables it. | No† |
| `CADB0564` | `TooManyTablesInStatement` | The statement reads more than `max_tables_per_statement` tables (default 64), counting the tables of subqueries and view bodies. HTTP 400. | Split the statement, store an intermediate result, or raise the setting. | No† |
| `CADB0565` | `TransactionKilled` | `KILL TRANSACTION` ended this transaction and rolled it back. Its next statement and its `COMMIT` fail; its `ROLLBACK` succeeds. A running read stops at its next row, and a running write before its next write. HTTP 409, gRPC `FAILED_PRECONDITION`. | Begin a new transaction. The node log names the user who killed it. Not retried automatically. | No† |
| `CADB0566` | `TransactionNotFound` | `KILL TRANSACTION` found no open transaction with that id that the caller can see: it ended, the id is wrong, or it belongs to another user. HTTP 404. | Check the id with `SHOW CLUSTER TRANSACTIONS`. | No† |
| `CADB0567` | `TransactionOwnerUnreachable` | The node that owns the transaction id didn't answer before the timeout. The transaction can still be open. HTTP 503. | Send the kill again. | Yes† |
| `CADB0568` | `TransactionKillPending` | The kill is in effect, but the rollback hasn't ended: a statement of the transaction still runs, or the rollback is in progress. The kill waits half of `cluster_activity_peer_timeout_ms`. The row shows `state = 'killing'`. The rollback releases the locks when it ends. HTTP 409, gRPC `DEADLINE_EXCEEDED`. | Send the same kill again to confirm. | Yes† |
| `CADB0569` | `TransactionKillRollbackFailed` | The kill is in effect, but the rollback failed. The transaction can't run statements or commit. Its locks are released when the storage layer ends the coordinator session, after its lease expires. The same kill returns this code again. HTTP 500, gRPC `INTERNAL`. | Don't resend it to get success. Check the node log, and wait for the session to expire. | Operator† |

## CADB06xx: configuration

| Code | Name | Meaning | Typical fix | Retry |
| --- | --- | --- | --- | --- |
| `CADB0600` | `InvalidConfig` | Invalid or missing config file, wrong mode, bad ports or peers, invalid transaction, locking, priority, prepared-statement, statistics, TTL, spill, large-value, diagnostics, parser-cache, or regex settings, unknown keys, or unsupported `kahuna` options. Also a `key_range_sharding` value that disagrees with the cluster's recorded routing mode (the node refuses to start). Also a `SET CLUSTER SETTING` that breaks a cross-field invariant, with HTTP 400 and gRPC `FAILED_PRECONDITION`; the setting isn't changed. An unknown key, a `restart` key, or a bad value in `SET CLUSTER SETTING` returns `CADB0400` instead. | Read the message; it names the setting(s). Fix and restart, or choose a valid value. | No† |

## Snapshot and read-only transaction codes

The docs list these with the common codes. Their numbers are in the `08xx`
range.

| Code | Name | Meaning | Typical fix | Retry |
| --- | --- | --- | --- | --- |
| `CADB0847` | `SnapshotTooOld` | Retention removed history that a snapshot read needs: an `AS OF SYSTEM TIME` read, or a long snapshot transaction. CamusDB fails instead of returning missing rows or older values. HTTP 409. | Read at a newer timestamp, or roll back and begin a new transaction. Raise `kahuna.persistent_revision_retention_age_seconds` before work that needs older history. | No† |
| `CADB0849` | `ReadOnlyTransaction` | A write in a read-only transaction: `INSERT`, `UPSERT`, `UPDATE`, `DELETE` (joined forms too), CTAS, schema statements, `COMMENT ON`, `REFRESH MATERIALIZED VIEW`, `nextval()`, or `setval()`. Nothing changes, and the transaction aborts. HTTP 400, gRPC `FAILED_PRECONDITION`. | Run the write in a read-write transaction. See playbook 27. | No |
| `CADB0850` | `SnapshotPrecedesBranchFork` | An `AS OF SYSTEM TIME` snapshot, also the source of `INSERT ... SELECT` or CTAS, is older than the branch's fork. HTTP 400, gRPC `FAILED_PRECONDITION`. | Query the source database. `SHOW ANCESTORS FROM <branch>` lists it. | No |

## CADB07xx: backup and point-in-time recovery

| Code | Name | Meaning | Typical fix | Retry |
| --- | --- | --- | --- | --- |
| `CADB0700` | `BackupNotConfigured` | `kahuna.backup_dir` is unset. HTTP 503. | Configure the backup directory. | No |
| `CADB0701` | `BackupChainInvalid` | No full root, a gap, a broken link, or a cycle. HTTP 422. | Inspect the chain. | Operator |
| `CADB0702` | `BackupNeedsFullBackup` | Reserved, and not returned in practice. When an increment isn't possible, CamusDB takes a full backup. | None. | No |
| `CADB0703` | `RestorePointOutOfWindow` | Restore point outside the chain coverage. HTTP 422. | Pick a covered time. | No |
| `CADB0704` | `RestoreFailed` | Failure copying the base image or replaying WAL. HTTP 500. | Investigate logs and artifacts. | Operator |
| `CADB0705` | `BackupParentMissing` | `parentBackupId` does not exist. HTTP 404. | Use a valid parent. | No |
| `CADB0706` | `BackupCorruptArtifact` | Artifact missing, truncated, extra, duplicated, or bad digest. HTTP 422. | Investigate the backup storage. | Operator |
| `CADB0707` | `RestoreTargetConflict` | Destination is outside `kahuna.restore_root`, goes through a symlink, or overlaps a protected path. HTTP 409. | Choose another target. | No |
| `CADB0708` | `BackupExactCheckpointUnavailable` | Backend cannot cut an exact checkpoint there. HTTP 409. | Choose another cut. | No† |
| `CADB0709` | `BackupUnsupportedFormat` | Legacy or unsupported manifest format. HTTP 422. | Use a supported backup. | No† |
| `CADB070A` | `BackupRetryableLeadershipLoss` | Leader lost mid-operation. Nothing durable applied. HTTP 503. | Retry once a leader is elected. | Yes |
| `CADB070B` | `BackupCancelled` | The caller cancelled. HTTP 499. | Run again if wanted. | Yes (per backup docs) |
| `CADB070C` | `RemoteRestoreDisabled` | No `kahuna.restore_root`, and `kahuna.allow_unconfined_remote_restore` is `false`. HTTP 403. | Configure `kahuna.restore_root`. | No |
| `CADB070D` | `BackupTopologyChanged` | Topology changed during a coordinated backup. Nothing published. HTTP 503. | Retry once membership is stable. | Yes |
| `CADB070E` | `BackupNotCoordinator` | Coordinated backup on a non-coordinator node. HTTP 421. | Send it to the coordinator. | No |
| `CADB070F` | `BackupInsecureRoot` | Backup or restore root is a symlink, or group/world-writable. HTTP 500. | Fix the directory and permissions. | Operator |
| `CADB0710` | `PitrBootstrapFailed` | Startup only. A joining node could not seed itself from a restored backup chain. | Copy a fresh restored data root into place and start again. | Operator† |

## CADB08xx: C# extensions

`CADB0800`-`CADB0808` and `CADB0827` stop the server at startup, except that
`CADB0807` happens at run time. They never reach a normal API caller.

| Code | Name | Meaning | Typical fix | Retry |
| --- | --- | --- | --- | --- |
| `CADB0800` | `ExtensionPathInvalid` | An extension path is relative, or is listed in both `extension_assemblies` and `unsafe_extension_assemblies`. | Use one absolute path. | Operator† |
| `CADB0801` | `ExtensionFileNotFound` | A configured extension file does not exist. | Deploy the file or fix the path. | Operator† |
| `CADB0802` | `ExtensionNotAnAssembly` | The file is not a loadable .NET assembly. | Deploy a valid build. | Operator† |
| `CADB0803` | `ExtensionContractMismatch` | Built against a newer `CamusDB.Extensions.Abstractions` than the server carries. | Rebuild the extension or upgrade the server. | Operator† |
| `CADB0804` | `ExtensionDuplicateAssembly` | Two files declare the same extension name and version. | Remove one. | Operator† |
| `CADB0805` | `ExtensionDuplicateMember` | A member name collides with a built-in, or one extension defines it twice. | Rename the member. | Operator† |
| `CADB0806` | `ExtensionVerificationFailed` | A SAFE assembly failed the static check. The message lists every finding. | Fix the extension. Move it to `unsafe_extension_assemblies` only after a review. | Operator† |
| `CADB0807` | `ExtensionAssemblyRefused` | At run time, a SAFE extension asked for an assembly outside the allow-list. HTTP 500. | Fix the extension, or review it for the unsafe list. | Operator† |
| `CADB0808` | `ExtensionInvalidSignature` | A member has a shape the server cannot bind. Also an aggregate with more than one public `Accumulate` or `Finish`. | Fix the signature or constructor. | Operator† |
| `CADB0809` | `ExtensionFunctionFailed` | An extension function threw. The message names it. HTTP 400. | Fix the input or the function. | No† |
| `CADB0810` | `ExtensionValueOutOfRange` | A `NUMERIC` does not fit `decimal`, or a returned `decimal` does not fit `NUMERIC`. HTTP 400. | Fix the value. | No† |
| `CADB0811` | `TriggerTypeNotFound` | `CREATE TRIGGER` names a type no loaded extension defines. HTTP 400. | Fix the type name. | No† |
| `CADB0812` | `TriggerTypeAmbiguous` | Two loaded extensions define the type. HTTP 400. | Use an unambiguous type. | No† |
| `CADB0813` | `TriggerTypeInvalid` | The type lacks the trigger interface or a public parameterless constructor. HTTP 400. | Fix the type. | No† |
| `CADB0814` | `TriggerAlreadyExists` | The table already has a trigger with that name. HTTP 409. | Pick another name. | No† |
| `CADB0815` | `TriggerNotFound` | `DROP TRIGGER` names a trigger the table does not have. HTTP 404. | Fix the name. | No† |
| `CADB0816` | `TriggerTargetInvalid` | A trigger targets a view or materialized view. HTTP 400. | Use a plain table. | No† |
| `CADB0817` | `TriggerBindingMismatch` | The installed version of a trigger's extension does not define the trigger's CLR type. HTTP 503. | Install a version that defines the type, or recreate the trigger. | After fix† |
| `CADB0818` | `TriggerFailed` | A trigger threw. The statement wrote nothing. HTTP 400. | Fix the data or the trigger. | No† |
| `CADB0819` | `ExtensionNestingTooDeep` | Triggers and procedures nested SQL past 16 levels. HTTP 400. | Remove the recursion. | No† |
| `CADB0820` | `ExtensionStatementRefused` | Extension SQL ran something other than `SELECT`, `INSERT`, `UPDATE`, `DELETE`. HTTP 400. | Remove the statement. | No† |
| `CADB0821` | `ProcedureNotFound` | `CALL` names no procedure. HTTP 404. | Fix the name, create the inline procedure, or install the extension. | No† |
| `CADB0822` | `ProcedureFailed` | A procedure threw. All writes of the `CALL` rolled back. HTTP 400. | Fix the input or the procedure. | No† |
| `CADB0823` | `ExtensionCaughtSqlError` | Extension code caught an error from its own SQL and returned. The transaction can only roll back. HTTP 400. | Let the error propagate. Roll back. | No† |
| `CADB0824` | `TransactionRollbackOnly` | A statement or commit ran on a transaction that an earlier failed statement aborted. A commit rolls it back. The message names the failed statement. HTTP 409, gRPC `FAILED_PRECONDITION`. | Roll back. Stop catching the error and continuing. Handle the named error. | No† |
| `CADB0825` | `TriggerMutationConflict` | A `BEFORE` trigger's SQL changed a row that its statement was about to write. HTTP 409. | Fix the trigger. | No† |
| `CADB0826` | `TriggerQueueTooLarge` | Rows kept for `AFTER` triggers passed `spill_threshold_bytes`. HTTP 400. | Write fewer rows per statement, or raise the budget. | No† |
| `CADB0827` | `ExtensionManifestInvalid` | No `[assembly: CamusExtension]` manifest, or a bad name, version, or `Requires` entry. | Fix the manifest. | Operator† |
| `CADB0828` | `ExtensionNotAvailable` | `CREATE` or `ALTER EXTENSION` names a build this node does not load. HTTP 400. | Deploy the file and list it in `extension_assemblies`. | After fix† |
| `CADB0829` | `ExtensionAlreadyInstalled` | The extension is already installed in this database. HTTP 409. | Skip the statement. | No† |
| `CADB0830` | `ExtensionNotInstalled` | `ALTER` or `DROP EXTENSION`, `CREATE TRIGGER`, `GRANT`, or `REVOKE` needs an extension not installed here. HTTP 404. | Install it, or fix the name. | No† |
| `CADB0831` | `ExtensionRequirementMissing` | A required extension is not installed in the database. HTTP 400. | Install it first. | No† |
| `CADB0832` | `ExtensionMemberConflict` | Another installed extension defines the same member name. HTTP 409. | Drop one, or rename the member. | No† |
| `CADB0833` | `ExtensionHasDependents` | Dependent extensions or objects block a drop, or the target version lacks a member in use. The message lists them. HTTP 409. | Drop the dependents first. | No† |
| `CADB0834` | `ExtensionNotLoadedOnNode` | A statement uses an installed extension that this node does not load in that build. HTTP 503. | Deploy the same file on every node. | After fix† |
| `CADB0835` | `ExtensionClusterMismatch` | A responding node does not load the target build for an install or update: name, version, DLL SHA-256, and dependency hash. The message names the nodes. A node that does not respond is skipped. HTTP 409. | Deploy the file there and restart them. Run it again. | After fix† |
| `CADB0836` | `TriggerRowMappingInvalid` | A typed trigger's row class does not fit the table. The message lists the problems. HTTP 400. | Fix the row class or the table. | No† |
| `CADB0837` | `StorageCorrupted` | The storage engine (RocksDB or Solarium) detected damage and stopped serving that store. HTTP 500, gRPC `DATA_LOSS`. The node reports the fault in `GET /v1/cluster/health`. | Never treat it as an empty result. Keep the node out of service. Recover from replicas or a backup. See `observability.md`. | Operator |

### Inline C# functions, triggers, and procedures

These cover `CREATE FUNCTION`, `CREATE TRIGGER`, and `CREATE PROCEDURE` with
`LANGUAGE csharp`. Compile and policy errors name the source positions where they
can. For writing or fixing inline code, use the `camusdb-csharp-extensions`
skill.

| Code | Name | Meaning | Typical fix | Retry |
| --- | --- | --- | --- | --- |
| `CADB0838` | `InlineFunctionCompileFailed` | Compilation failed, or passed its deadline (`inline_function_compile_timeout_ms`, 10 s). The message gives line and column. HTTP 400. | Fix the C# body. | No† |
| `CADB0839` | `InlineFunctionRefused` | The source or signature uses a construct outside the allowed subset: files, network, reflection, threads, async in a function, clock or `Random` in a function, a regex with no timeout, an unsupported type. Also SQL text for `Sql.ExecuteAsync` or `Sql.QueryAsync` that is not a compile-time constant, a call of them with no `await`, or these methods taken as delegates. The message lists each construct and position. HTTP 400. | Rewrite with allowed APIs. Pass values through `Sql.Set` parameters. | No† |
| `CADB0840` | `InlineFunctionBudgetExceeded` | A call or trigger fire passed its time (1 s), allocation (16 MiB), array (1,048,576 elements), or stack budget. Recursion too deep for the stack returns it too. The message names the setting. `CANCEL QUERY` doesn't stop a running inline call; `statement_timeout_ms` bounds a statement that calls it per row. HTTP 400. | Fix the body or the input, or raise the `inline_function_*` budget. | No† |
| `CADB0841` | `InlineFunctionsDisabled` | `inline_functions_enabled`, `inline_triggers_enabled`, or `inline_procedures_enabled` is off (the default), or this server build has no compiler. HTTP 400. | Ask the operator to enable it on every node and restart. | No† |
| `CADB0842` | `FunctionAlreadyExists` | The function exists, or its name collides with a built-in or an extension member. HTTP 409. | Pick another name, or use `CREATE OR REPLACE`. | No† |
| `CADB0843` | `FunctionNotFound` | `DROP`, `ALTER`, or `SHOW CREATE FUNCTION` names a missing inline function. HTTP 404. | Fix the name. | No† |
| `CADB0844` | `FunctionHasDependents` | A view, materialized view, `CHECK`, or inline trigger body calls the function, so a drop or a change of parameter or result types is refused. HTTP 409. | Drop or rewrite the dependents first. | No† |
| `CADB0845` | `InlineFunctionUnavailableOnNode` | This node cannot compile a required function or trigger. Also a trigger body that no longer compiles after a column type change, which is not checked. HTTP 503. | Upgrade every node to the same build. Replace a trigger whose body no longer compiles. | After fix† |
| `CADB0846` | `TriggerOwnerMissing` | The owner account of an inline trigger no longer exists, so its SQL cannot run. A new account with the same name does not inherit it. Also a trigger created with authentication off, which has no owner: after authentication is enabled, its nested SQL fails, even when a superuser fires it. A `BEFORE` trigger that only changes `NEW` still works. HTTP 403. | A superuser drops and recreates the trigger under an owner with the needed grants. | No† |
| `CADB0848` | `InlineDefinitionRateExceeded` | A user who isn't a superuser ran more inline function, trigger, and procedure definitions than `max_inline_definitions_per_user_per_minute` (default 60). Each node counts separately. HTTP 429. | Wait for the time that the message gives. | After fix† |
| `CADB0851` | `ProcedureAlreadyExists` | A procedure or a function already has the name. They share one namespace. | Pick another name, or use `CREATE OR REPLACE PROCEDURE`. | No† |
| `CADB0852` | `ProcedureOwnerMissing` | The inline procedure has no owner, or its owner was dropped, and authentication is on. HTTP 403. | A superuser runs `ALTER PROCEDURE name OWNER TO user`. | No† |

### Schema editions and node builds

For the workflow, use the `camusdb-migrations-and-recovery` skill. The docs page
`error-codes` lists only `CADB0856`. The others are in the page `schema-editions`,
without a name. The names here come from the engine source.

| Code | Name | Meaning | Typical fix | Retry |
| --- | --- | --- | --- | --- |
| `CADB0853` | `EditionNotSelectable` | The request names an edition that it can't use, such as a retired one. | Run `SHOW EDITIONS`, then use a current edition in the connection string. | No† |
| `CADB0854` | `EditionAlreadyExists` | The edition name was already used in this database. | Choose a new name. | No† |
| `CADB0856` | `NodeBuildTooOld` | A node's build can't apply this schema change: an edition, an inline procedure, or an `EXECUTE` change for `PUBLIC`. For `BEGIN EDITION`, also a node that didn't respond. The message names the nodes. HTTP 409, gRPC `FAILED_PRECONDITION`. | Upgrade or start those nodes, then retry. | After fix† |
| `CADB0857` | `ComputedColumnValueInvalid` | A `USING` expression of the edition could not compute a value. | Correct the data, or the expression. Run the edition block again. | No† |
| `CADB0858` | `EditionPreviousRefused` | The deadline closed the previous edition, and the request still uses it. | Deploy the new application version, or set a new deadline. | No† |
| `CADB0859` | `EditionInUse` | `COMPLETE EDITION` found recent requests that use the previous edition, or a node that it can't reach. | Stop the old clients, wait, then retry. | After fix† |
