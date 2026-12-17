# CamusDB gRPC API overview

Read this file before you build a gRPC client from the proto, or debug the connector's gRPC transport.
The `camusdb` connector already implements this protocol. Set `protocol: 'grpc'` instead of writing your own when you use Node.js.
The docs call this page the gRPC protocol reference, for driver authors, custom clients, and transport
diagnostics. The .NET and TypeScript drivers support gRPC; Python uses REST.
Source docs: https://camusdb.github.io/docs/grpc-api and https://camusdb.github.io/docs/prepared-statements

## Basics

- The proto contract is `CamusDB.Grpc.Contracts/Protos/camus_sql.proto` in the CamusDB source tree. The connector ships a copy in `proto/camus_sql.proto`.
- The proto declares no package. Services are `CamusSql`, `CamusRows`, and `CamusAuth`.
- The gRPC listener uses HTTP/2 on its own port (`grpc_port`, `5096` in the docs).
- Without a certificate, the listener uses plaintext HTTP/2. Use TLS in production.
- Send `authorization: Bearer camus_<id>.<secret>` metadata when authentication is on.

## Services

| Service | RPC | Shape | Purpose |
| --- | --- | --- | --- |
| `CamusAuth` | `Login` | unary | `LoginRequest { user, password }` returns `LoginReply { token, expires_at_unix_ms, expires_in_seconds }` |
| `CamusAuth` | `Logout` | unary | Revokes the token in metadata |
| `CamusSql` | `ExecuteQuery` | server stream | `SELECT`, `SHOW`; schema first, then rows |
| `CamusSql` | `ExecuteNonQuery` | unary | `INSERT`, `UPDATE`, `DELETE`, account statements; `returning_schema` and `returning_rows` for a write with `RETURNING` |
| `CamusSql` | `ExecuteDdl` | unary | Schema statements |
| `CamusSql` | `StartTransaction` | unary | Returns a `TxnHandle` |
| `CamusSql` | `CommitTransaction`, `RollbackTransaction` | unary | Finalize by handle |
| `CamusSql` | `BatchExecute` | bidirectional stream | Pipelined SQL, transactions, prepared statements |
| `CamusSql` | `Ping` | unary | Liveness |
| `CamusSql` | `GetNodeStats` | unary | Disk, CPU, and memory of the node that answers |
| `CamusRows` | `InsertRow`, `Query`, `QueryById`, `UpdateRows`, `UpdateById`, `DeleteRows`, `DeleteById` | mixed | Typed row CRUD without SQL text |

Through `ExecuteNonQuery`, a write with `RETURNING` puts the count in `affected_rows`, and the rows and their schema in
`returning_rows` and `returning_schema`. Set `discard_returning_rows` when you need the count only.

`DdlReply` and `NonQueryReply` carry `affected_rows` and `warning`. A `CREATE TABLE ... AS SELECT` or
`INSERT ... SELECT` time-travel copy that reads no rows sets `warning`. An absent warning is the empty string, as proto3 requires.

## `SqlRequest`

Fields: `database`, `sql`, `parameters` (`map<string, Value>`), `txn_handle`, `isolation_level`, `transaction_mode`, `locking`, `causal_token_l`, `causal_token_c`, `causal_token_n`, `statement_id`, `positional_parameters`, `priority`, `routing_accept_version`, `discard_returning_rows`.

- Omit `txn_handle` for autocommit.
- Enum values: `READ_COMMITTED` / `SERIALIZABLE`, `READ_WRITE` / `READ_ONLY`, `PESSIMISTIC` / `OPTIMISTIC`, priority `BACKGROUND` to `CRITICAL`.
- `TRANSACTION_PRIORITY_UNSPECIFIED` means the server default, not background.
- A request that continues a `txn_handle` ignores these fields. A transaction's properties are fixed at start.

### Commit timestamp

- `CommitReply` has the transaction's HLC commit timestamp in the `commit_timestamp_*` fields. Compare two values by `l`, then `c`, then `n`.
- The fields are all zero when the transaction wrote nothing.
- A batched `COMMIT` or `COMMIT_IF_OK` reply has the same fields. Autocommit replies do not.
- A retry of the commit after `CADB0509` returns the same value.
- Two transactions that write the same row are in commit-timestamp order. With the default pessimistic locking,
  a commit that read another's write can still get a lower timestamp. Order is certain only with optimistic locking or read validation.
- The causal token is a later reading of the server clock. It does not give the position of the commit.

### Causal tokens

- The .NET and TypeScript gRPC clients carry causal tokens for you. These rules are for a custom client.
- `NonQueryReply`, `DdlReply`, `CommitReply`, and `QueryComplete` carry a token. The `TxnHandle` from `StartTransaction` carries none.
- Send all three parts (`n`, `l`, `c`) on the next request that takes a token. Do not drop `n`.
- An autocommit query reads at a timestamp at least this token.
- `CamusRows` requests take the token at the top level.
- `StartTxnRequest`, or the `SqlRequest` of a batch `START`, takes the token of your last commit. It is the transaction's floor.
- An autocommit write, a DDL statement, and every statement of an explicit transaction ignore the token.
- The server does not read `TxnHandle.causal_token_*`. Do not rely on those fields.

## `Value` encoding

| Column type | Field | Encoding |
| --- | --- | --- |
| NULL | `null_value` | typed NULL sentinel |
| ID / OID | `id_value` | 24 lowercase hex characters |
| INT64 | `int64_value` | signed 64-bit |
| STRING | `string_value` | UTF-8. A Protobuf library can replace a lone surrogate half with U+FFFD before it sends; the server cannot detect that. Validate text before encoding. |
| BOOL | `bool_value` | boolean |
| FLOAT64 | `float64_value` | double |
| FLOAT32 | `float32_value` | float |
| BYTES | `bytes_value` | raw bytes |
| DATE | `date_value` | UTC .NET ticks at midnight |
| DATETIME | `datetime_value` | UTC .NET ticks |
| ARRAY | `array_value` | element type plus nested `Value` items |
| UUID / GUID | `uuid_value` | 16 bytes, big-endian canonical order |
| NUMERIC | `numeric_value` | decimal text |
| JSONB | `json_value` | JSON text; a cell is the PostgreSQL text form |

- Send ObjectIds in `id_value`, not `string_value`.
- Send UUIDs as 16 bytes, not text.
- Send a vector as its packed `float32` bytes in `bytes_value`.
- Send dates as ticks, not ISO strings.
- Include the array element type even for an empty array.
- Treat an unset `Value` and `null_value` as NULL.
- `Infinity`, `-Infinity`, `NaN`, and `-0` travel in the IEEE fields. They are column values. Do not map `NaN` to NULL or 0.
- `json_value` accepts any valid JSON text. Invalid text fails with `CADB0418`. Nesting deeper than 512 levels fails with `CADB0419`.
- A client built before `json_value` existed reads a `jsonb` cell as NULL, with no error.
- A string in `string_value` is a STRING. A `jsonb` column parses it when it is written.
- Take each column type from the schema message, not from the first non-null value.

## Query streams

```text
QueryStreamMessage(schema)        exactly once, even for zero rows
QueryStreamMessage(row) ...       row.values[i] belongs to schema.columns[i]
[QueryStreamMessage(cache_metadata)]
[QueryStreamMessage(routing_advice)]
```

Replay a streamed query automatically only while the caller has seen no row.

The query stream is not bounded by the buffered result caps, because it holds one row at a time.
A write with `RETURNING` is buffered on the server, so `CADB0556` applies to it.

## `CamusRows` filters

- `UpdateRows` and `DeleteRows` need at least one filter. A request with none fails with `INVALID_ARGUMENT` (`CADB0400`).
- To touch every row on purpose, use SQL with `WHERE TRUE`.
- A request with two keys in `values` that differ only in case fails with `CADB0403`.
- Protobuf keeps the last value of a repeated wire key before the server sees it. Send each key once.

## `BatchExecute`

- Each request has `request_id`, `kind`, and `request` (a `SqlRequest`).
- Kinds: `QUERY`, `NON_QUERY`, `START`, `COMMIT`, `ROLLBACK`, `PREPARE`, `CLOSE`. Negotiated streams add `FRAME` and `COMMIT_IF_OK`.
- Responses can interleave and arrive out of order. Match them by `request_id`.
- A query emits `schema`, rows, then `query_complete`. A failure emits `BatchError { code, message }`.
- Put every operation of one transaction on the same stream. Autocommit work can use any stream.
- Wait for the `START` reply before you send its statements, unless frame version 2 is negotiated.
- A `START` request carries `database`, `isolation_level`, `transaction_mode`, `locking`, and the causal token.
- A transaction started inside a stream rolls back when the stream ends without a commit.
- A failed statement rolls its transaction back at once. Later use of the handle fails with `CADB0400` ("Unknown transaction").
- Frames: send `kind = FRAME` only after the `camusdb-batch-frames` response header appears. Max 256 items and 1 MiB of item payload per frame.
- Items after the 256th are not executed. Each gets `CADB0504` by `request_id`, and you can send it again.
- `txn_start_ref` must point back to a `START` in the same frame. It cannot be used with `request.txn_handle`, on `START` items, or on prepared-statement items.
  A violation returns `CADB0400`, and the item is not executed. If the referenced `START` fails, each item that names it gets the same error.
- `COMMIT_IF_OK` commits only if no earlier operation of that transaction on the stream failed. Otherwise it rolls back and returns the first failure.

## Prepared statements on gRPC

```text
PREPARE (database, sql)  -> PrepareReply { statement_id, parameter_names[] }
QUERY | NON_QUERY (statement_id, positional_parameters[])
CLOSE (statement_id)     -> CloseReply
```

- Prepared statements live only on the `BatchExecute` stream. Unary RPCs reject a handle.
- `statement_id` is an `int32` handle scoped to that stream.
- `parameter_names` lists the distinct placeholder names in binding order, first occurrence first. Each keeps its `@`.
- `positional_parameters[i]` binds to `parameter_names[i]`. A repeated name occupies one slot. The list includes placeholders inside subqueries. The number of values must equal the number of names.
- The names do not travel on the wire. A client that binds by name maps its arguments to the ordinals itself.
- With a `statement_id`, omit `sql`, `database`, and `parameters`. The server refuses a request with both; it applies no precedence rule.
- Wait for the `PrepareReply` before you send anything that uses its id. Operations on a stream run concurrently.
- Repeating `CLOSE` is harmless, and closing an unknown id succeeds.
- The stream frees every handle when it ends: normally, by cancellation, or by a fault. A long stream must still close unused handles to stay under `grpc_max_prepared_statements_per_stream` (512 by default).
- A handle belongs to one stream on one node. CamusDB never replicates it.
- On `CADB0520`, prepare again on the current stream and replay once.
- A stream has 2^31 registrations. After that, the server tells the client to open a new stream.

## Errors

- Unary and server-stream calls return a gRPC status. Trailers carry `camus-error-code` and `camus-error-message`. A rate-limited login can add `camus-retry-after-ms`.
- Batch operations return `BatchError` inside the stream.
- Auth: `UNAUTHENTICATED` for a bad or expired token, `PERMISSION_DENIED` for a missing privilege, `RESOURCE_EXHAUSTED` for login rate limits.
- Bad client input, including SQL syntax errors and `CADB0413` (`StatementTooDeeplyNested`), maps to `INVALID_ARGUMENT`. So does `CADB0564` (too many tables in one statement).
- Foreign-key violations map to `FAILED_PRECONDITION`. Invalid foreign-key definitions map to `INVALID_ARGUMENT`.
- A missing object, such as a table or an index, maps to `NOT_FOUND`. A duplicate key maps to `ALREADY_EXISTS`.
- `CADB0849` (write in a read-only transaction) and `CADB0850` (snapshot before a branch's fork) map to `FAILED_PRECONDITION`.
- `CADB0562` (statement timeout), `CADB0561` (table function row limit), and `CADB0563` (view complexity limit) map to `RESOURCE_EXHAUSTED`.
- An error with no specific mapping returns `INTERNAL`.
- A value outside its type's range maps to `OUT_OF_RANGE` (`CADB0417`, `CADB0420`, `CADB0421`).
- `ABORTED` also covers `CADB0555`, which is not retried. Branch on `camus-error-code`, not on the status.
- `RESOURCE_EXHAUSTED` also covers `CADB0556` and `CADB0558`.
- `CADB0824` maps to `FAILED_PRECONDITION`.

| Code | Retry rule |
| --- | --- |
| `CADB0502`, `CADB0504`, `CADB0505` | Replay the whole transaction from a fresh `START`. |
| `CADB0509` | Retry the same `COMMIT` or `ROLLBACK` on the same handle. |
| `CADB0555` | `FOR UPDATE NOWAIT` met a held row. The transaction ended. Do not replay automatically. |
| `CADB0556` | Buffered result too large. The statement rolled back. Read a stream, or page the result. |
| `CADB0558` | Node at a concurrency cap. Retry `START` after a backoff. |
| `CADB0520` | Prepare again, replay once. |
| `CADB0550` | `RETURNING` reply too large; use `ExecuteQuery` streaming or discard rows. |

An open `BatchExecute` stream survives ordinary token expiry. It ends with `CADB0516` on revocation. Log in again and open a new stream.
