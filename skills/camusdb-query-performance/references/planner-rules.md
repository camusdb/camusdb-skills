# CamusDB planner rules

Read this file to predict which access path, sort strategy, join algorithm and
join order the planner picks, and how CTEs and `LATERAL` sources run. Then design
the index or rewrite that gets the plan you want.

## Planner configuration

| Setting | Default | Effect |
| --- | --- | --- |
| `cost_based_access_path_enabled` | `true` | Compares index candidates and a full scan by estimated cost |
| `cost_based_join_order_enabled` | `true` | Searches left-deep inner-join orders by cost |
| `plan_cache_enabled` | `false` | Reuses planning decisions across literal values |
| `plan_cache_max_entries` | `512` | Plan cache capacity |
| `max_query_parallelism` | `1` | Decode workers per full scan, per node |
| `spill_enabled` | `true` | Lets blocking operators spill to disk. Off in the browser playground |
| `spill_threshold_rows` | `500000` | Rows one operator holds before spilling |
| `spill_threshold_bytes` | `268435456` | Estimated bytes one operator holds before spilling. `<= 0` removes the cap |
| `hash_join_max_build_rows` | `1000000` | With spill off: largest hash build before a nested-loop fallback |
| `hash_join_max_build_bytes` | `1073741824` | With spill off: same, by estimated bytes. `<= 0` removes it |
| `stats_top_values` | `100` | Most common values `ANALYZE` keeps per column. `0` keeps no list |
| `stats_plan_time_lookup_max_rows` | `2000` | Largest dimension table the join planner reads at plan time. `0` turns it off |

Turning a cost-based flag off keeps cost annotations and the heuristic
cross-product repair.

## Single-table access paths

The planner picks one of six scans:

1. Full table scan (`table-scan`).
2. End-to-end scan of one index (`table-scan ... forced-index=`). It comes from
   `t@{FORCE_INDEX=idx}` when no other scan applies, or from a streaming `DISTINCT`
   or `GROUP BY`.
3. Point lookup on a unique index (`index-lookup`).
4. Range scan on an index (`index-range-scan`).
5. `IN`-list probes (`index-in-list`), when repeated probes beat a wider scan.
   A constant list (literals and parameters) can be hashed once and used for
   probes. A list with a column, such as `IN (preferred_status, 'pending')`, is
   evaluated per row and is not converted into an index seek. The list can also use
   a later column of a composite index, when equalities fix all columns before it.
   With an index on `(kind, year)`, `kind = 'service' AND year IN (2020, 2022)` seeks,
   and the plan shows `prefix=1`.
6. GIN scan for a JSONB predicate (`gin-scan`).

### Heuristic scoring

- Full equality on a unique index beats every other candidate.
- Equality on a non-unique index, or an equality prefix, is a strong candidate.
- An equality prefix plus a range on the next column drives a composite range
  scan.
- An equality never loses an index because its value has no successor. That covers
  `DATE`, `DATETIME`, `FLOAT32`, `BYTES`, a value at its type's maximum and a
  descending column. These use an inclusive `[v, v]` range.
- An index whose prefix matches the `ORDER BY` can win without any filter.
- An `IN (...)` list on an indexed column competes with range and full scans.

### Cost-based selection

Runs when `cost_based_access_path_enabled` is on, the table has a positive
row-count estimate, and the table has analyzed statistics. A table never
analyzed keeps the heuristic choice. `UPDATE` and `DELETE` row-location scans
always use the heuristic path.

How a range scan is priced:

- The equality prefix is priced by distinct count: the prefix tuple's `key` row, else
  the column's count, else the product of column counts. With no count at all, it
  uses the `0.10` fallback.
- The next column is priced by its histogram over its bounds, else by interpolation
  between min and max, else by its distinct count when one value is pinned, else by
  fixed constants (one side `0.50`, two sides `0.10`).
- Equal-cost candidates are ordered: covering first, then more bound key columns,
  then the index name. So `a = ? AND b >= ?` keeps the index `(a, b)` over a
  prefix-only index on `a`.

The cost-based path falls back to a full scan when that is cheapest. The always-on
range-versus-full-scan veto applies at the 40 % breakeven.

### FORCE_INDEX

- `t@{FORCE_INDEX=idx}` first asks for the bounded scan `idx` can serve. When there is
  one, it is the plan. It does not compete on cost, and the veto does not apply.
- When the predicate cannot bound `idx`, the automatic choice runs as if there were no
  hint. The hint becomes an end-to-end scan only when no automatic scan is chosen.
- This happens with no comparison on the leading column, or a unique index that would
  omit rows with a `NULL` key.
- A name that is not an index of the table fails with `CADB0405 UnknownKey`.
- The hint is part of the plan-cache shape.

### Predicate handling

- The planner splits predicates into index-servable comparisons,
  column-to-column comparisons and residual conjuncts.
- Comparisons implied by the scan bounds are removed. The rest becomes the
  `filter`.
- Literals are normalized to the column type before index matching. Valid text
  literals convert for `OID` and `UUID` columns.
- A range bound of `NULL` cannot drive a seek.
- `col IS NULL` seeks an ordered, non-unique index. It also extends the equality prefix
  of a composite index: `(shipped_at, id)` serves `shipped_at IS NULL AND id >= 1000`.
  `expr IS NULL` works with a matching expression index.
- A unique index has no entry for a `NULL` key, so it does not serve `IS NULL`.
  `IS NOT NULL` is always a filter.
- Keep an indexed column outside the calculation.
  `created_at > now() - INTERVAL '7 days'` can use an index range scan.
  `created_at + INTERVAL '7 days' > now()` gives no range bound.
- `LIKE`, `ILIKE`, `~`, `~*`, `!~`, `!~*` are always residual filters.
- A `NOT IN (...)` value list is always a filter.
- An `IN` list of more than eight constant items runs once per statement into a hash
  set, in every position.
- A seek drops an equality on a bound column from the residual filter, for every
  column type.
- A unique composite index gives a point lookup only when the predicate fixes
  every key column needed for one row. Nullable trailing columns prevent it.

### Covering indexes

```sql
CREATE INDEX orders_customer_idx ON orders (customer_id) INCLUDE (status, total);
```

- A query is covered when every needed column is a key or `INCLUDE` column.
  That includes columns used only in filters, ordering or aggregation.
- A covered scan shows `index-only=true` and `rows_read = 0` under
  `EXPLAIN (ANALYZE)`.
- A predicate on an `INCLUDE` column is a filter, not a bound.
- Limits: 32 columns per index (key + included), `max_index_columns`. 4 KiB
  encoded `INCLUDE` payload per entry, `max_index_include_tuple_bytes`.
- A primary key does not support `INCLUDE`.
- To change an `INCLUDE` list, drop the index and create it again.
- `INCLUDE` may hold `BYTES` and `ARRAY(T)` columns. Key columns cannot be
  arrays.

Create covering indexes three ways:

```sql
CREATE INDEX orders_customer_idx ON orders (customer_id) INCLUDE (status, total);
ALTER TABLE orders ADD INDEX orders_customer_idx (customer_id) INCLUDE (status, total);
-- inside CREATE TABLE:
--   KEY orders_customer_idx (customer_id) INCLUDE (status, total)
```

### Expression indexes

```sql
CREATE UNIQUE INDEX users_lower_email ON users ((lower(email)));
SELECT id FROM users WHERE lower(email) = 'alice@example.com';
```

- An ordered index key can mix expressions and columns. Wrap each expression in
  parentheses. A bare function call also works: `ON users (lower(email))`.
- The planner matches the expression in `WHERE` comparisons and in `ORDER BY`.
  Write the same expression in the query as in the index. For a sized cast, use
  the same target length.
- `EXPLAIN` shows `expressions=[...]` in the scan detail.
- Expression keys have no statistics. Join lookups and streaming `GROUP BY` or
  `DISTINCT` use column keys only.
- The expression must read the indexed row and call immutable built-ins only. A
  clock function or a subquery fails with `CADB0423 InvalidIndexExpression`.
  Primary keys, GIN keys and `INCLUDE` lists take column names only.

### GIN indexes

```sql
CREATE INDEX events_payload_gin ON events USING GIN (payload);
```

- A GIN index has exactly one `jsonb` column. It has no `INCLUDE` and no `DESC`.
- It serves these top-level `WHERE` conjuncts when the other operand is a constant:
  `col @> doc`, `doc <@ col`, `col ? key`, `col ?| keys`, `col ?& keys`,
  `col ->> 'k' = text`, `col -> 'k' = doc`, and their function forms.
- It does not serve a conjunct under `OR` or `NOT`, or `col @> '{}'`, `'[]'` or a
  scalar. It does not serve `col ->> 'k' = text` when the text starts with `{` or `[`.
  It does not serve a join.
- The planner tries it when no ordered index narrows the scan. The estimate does not
  change the choice: it is the fallback `0.10` of the table.
- The full predicate stays as a `filter` above the `gin-scan`. The index gives a
  superset of the matching rows.
- A write costs one entry per distinct leaf of the document. These count against the
  transaction mutation limit.
- A GIN decision is never in the plan cache.

### Composite index design

- Put equality columns first, then one range or order column.
- Put the most selective equality column first when queries follow that shape.
- The `ORDER BY` columns and directions must match an index prefix, left to
  right. `(kind ASC, year DESC)` serves `ORDER BY kind ASC, year DESC`. A column
  that an equality filter fixes can be skipped. `(customer_id, placed_at DESC)` serves
  `WHERE customer_id = 17 ORDER BY placed_at DESC LIMIT 20`, also when the query
  fetches columns from the row. A range on the descending column can be a bound too.
- Under key-range sharding, do not lead an index with a time column. Every
  insert then hits the last range.

## Sort elision and ordering

- An index scan in the requested order removes the `sort` node.
- Index scans run forward only. `(year ASC)` serves `ORDER BY year ASC`, not
  `DESC`.
- `DESC` index columns are allowed for `OID`, `UUID`, `INT64`, `FLOAT64`,
  `FLOAT32`, `BOOL`, `DATE` and `DATETIME`. `STRING` and `BYTES` `DESC` columns
  fail with `CADB0400`.

### Bounded sort (`topk`)

A sort feeding a `LIMIT` keeps only `offset + limit` rows. It still reads every
qualifying input row. The full `sort` stays when:

- `LIMIT` is unknown or negative, or `OFFSET` is negative.
- `offset + limit` overflows or exceeds the maximum 32-bit integer.
- Spill is on and the bound exceeds the spill threshold.
- An operator between sort and limit changes the row count, such as an
  aggregate.

A `topk` normally stays in memory. With spill on, it changes to an external sort
when the kept rows pass `spill_threshold_bytes`.

A grouped query ordered by one aggregate alias with a `LIMIT` can carry `top_k` on
its `aggregate` node: `COUNT` or `MAX` descending, or `MIN` ascending on a
`NOT NULL` column, without `HAVING`. It sends or rereads fewer groups. It does not
read fewer input rows. See
[explain-nodes.md](explain-nodes.md#grouped-top-k).

### LIMIT pushdown

The scan stops early when all hold:

- The scan already supplies the requested order.
- No extra filter runs after the scan.
- No `GROUP BY`, `HAVING` or `DISTINCT` blocks an early stop.

### DISTINCT

- Streaming (`distinct streaming: true`): projected columns are simple column
  names, all `NOT NULL`, and the scan order covers them. Constant memory.
- Hash (`distinct hash`): every other case, including `SELECT DISTINCT *`.
  Can spill.

## Operator chains

| Query shape | Chain, leaf to root |
| --- | --- |
| Plain select | `Scan -> [Filter] -> [Sort] -> [Limit] -> [Aggregate] -> [Having] -> [Project]` |
| Grouped | `Scan -> [Filter] -> Aggregate -> [Having] -> [Sort] -> [Project] -> [Limit]` |
| Distinct | `Scan -> [Filter] -> [Aggregate] -> [Having] -> [Project] -> Distinct -> [Sort] -> [Limit]` |

## Window functions and set operations

- The window step runs after `WHERE`, `GROUP BY` and `HAVING`, and before the select
  list, `DISTINCT`, `ORDER BY` and `LIMIT`.
- It sorts once per distinct `(PARTITION BY, ORDER BY)`.
- A `LIMIT` never cuts the rows a window reads. Narrow with `WHERE`.
- A filter on a window result needs a derived table, and it runs after the window.
- The window inputs of the current partition stay in memory, even with spill on.
- `UNION ALL` streams its operands. A `LIMIT` stops them early. It never spills.
- `UNION` runs through `DISTINCT`. Prefer `UNION ALL` when duplicates cannot occur.
- `INTERSECT` and `EXCEPT` count the right operand's distinct rows in a hash table,
  then stream the left operand. `EXCEPT` also keeps the distinct left rows it returned.
- The planner does not estimate a set operation's result size.
- A set-operation `ORDER BY` takes an output column name or position. To sort by an
  expression, wrap the set operation in a derived table.

## Joins

Supported: `JOIN`, `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN` (run as a swapped
left join), `CROSS JOIN`, comma joins, a set-returning function on either side,
`LATERAL` sources and `VALUES` lists. See
[LATERAL and VALUES sources](#lateral-and-values-sources).
Not supported: `FULL [OUTER] JOIN`,
`NATURAL JOIN`, `JOIN ... USING (...)`, a `RIGHT JOIN` whose left operand
is itself a join, and `RIGHT JOIN LATERAL`.

### Algorithms

| Algorithm | Chosen when |
| --- | --- |
| `index-nested-loop-join` | Right join key has an index and probes are cheaper |
| `hash-join` | Equality join where build and probe is cheaper, or no right index |
| `merge-join` | Both sides readable in join-key order, left estimate above 100 rows |
| `nested-loop-join` | Fallback, for example without an equality key |

Join step cost model (`L` = left rows, `R` = right rows after filter, `S` =
right table scan cost):

| Candidate | Cost |
| --- | --- |
| Index nested loop | `0.65 × L + probes × (probeWeight + matchesPerProbe)` |
| Hash join | `S + L + 0.1 × min(L, R)` |
| Nested loop | `S + 0.1 × max(1, L) × max(1, R)` |

An available index lookup wins unless hash is strictly cheaper. Merge join is not
costed during order search.

Index nested loop terms:

- `probes` is the distinct keys expected among the left rows that hold a key. With `r`
  keyed rows of a table of `N` rows and `d` distinct values, it is
  `d × (1 − (1 − r/N)^(N/d))`. A NULL key probes nothing.
- `probeWeight` is `3` for a unique index and `16` for a non-unique index.
- `matchesPerProbe` is `1` for a unique index, else right rows over the column's
  distinct count, or the named keys' share when a plan-time lookup knows them.
- A popular key of a skewed column returns more rows than `matchesPerProbe`.

Index nested loop execution:

- It probes a page of left rows at a time. A page's distinct keys cost one batched
  index read and one batched row read. Rows still come out in left-row order.
- It keeps the right rows of each probed key in a memo, up to 65,536 rows. A repeated
  key reads nothing. The `ON` predicate still runs for each pair.
- When several `ON` conjuncts could drive the lookup, a unique index wins over a
  non-unique one, whatever their order.

- Hash join build side: smaller estimate for inner joins; always the right
  table for left outer joins.
- With spill on (the default), a large hash build runs as a Grace hash join over
  spill files (`ran=grace-hash`).
- With spill off, a build past `hash_join_max_build_rows` (1,000,000) or
  `hash_join_max_build_bytes` (1 GiB estimated) runs as a nested loop
  (`ran=nested-loop-fallback`). `SHOW ENGINE STATS` counts it in
  `join.nested_loop_fallbacks`. A nested loop past the same limits rereads its
  right side for each left row.
- Merge join buffers only the current run of equal keys.

### Join order

- Cost-based search: connected left-deep orders, dynamic programming over reachable
  table sets, at most 30 tables. Needs loaded row counts for all base tables.
- Past 2,000,000 costed steps it takes a greedy order: the fewest rows after the filter
  first, then the connected table with the smallest estimated result. The step count
  depends only on the join graph, so the same query takes the same path each time.
- Above 30 tables, or when an order needs a cross product, the heuristic plans the
  join. `plan-info` shows which path ran under `EXPLAIN (ANALYZE)`.
- Never enumerates a cross product or bushy trees.
- Heuristic order scores each table: 0 for a unique-index equality, 1 for
  another indexed predicate, 2 for none. Lower scores go first.
- Cross-product repair works without statistics, up to 64 sources.
- An outer join anywhere in the tree keeps the written order. So does a `LATERAL`
  source.
- A volatile condition, such as one using `random()`, restricts movement.
- Join-key equality is estimated as `1 / max(NDV_left, NDV_right)`. Without
  counts the fallback selectivity is `0.1`.
- A composite join key, such as `a.x = b.x AND a.y = b.y`, can use the composite
  distinct count of the column pair. That count includes their correlation.
- NULL keys match nothing. The estimate keeps only each side's share of rows that hold
  a key.
- A single-column key, unique on neither side, with a histogram on both, uses the two
  value distributions. This catches both sides concentrating on the same values.
- If the join key contains every column of a unique index on one side, that side
  contributes at most one match per row.

### Plan-time lookup

A filter such as `it.info = 'release dates'` can name one row of a small table. The
planner reads that row before the join search when all of these hold:

- The table has a single-column unique key.
- It has at most `stats_plan_time_lookup_max_rows` rows.
- The filter has an equality or an `IN` list on constants.
- At most 64 rows are kept.

The search then prices probes at the named keys' real share of the fact column.
`EXPLAIN` reads the same keys, so it reads that small table too.

### Join tuning

- Index the right-side join key, for example `posts(user_id)` for
  `JOIN posts p ON p.user_id = u.id`.
- Index both join keys of a large equi-join to make a merge join possible.
- Filter early. A filter on the preserved side of an outer join pushes down.
  A filter on the null-extended side stays above the join.
- Qualify column names in joins.
- Under Serializable read-write, a join leaf with a pushed filter no index serves holds
  a shared lock over the whole table until the transaction ends. Index the filter
  column. An index leaf locks only the keys it reads.

## Subqueries

| Shape | Plan |
| --- | --- |
| Eligible uncorrelated `x IN (SELECT key FROM t)` | `hash-semi-join` or `index-semi-join` |
| Eligible uncorrelated `x NOT IN (SELECT key FROM t)`, both key columns `NOT NULL` | `hash-anti-join` or `index-anti-join` |
| Same, with a nullable key column | `hash-null-aware-anti-join` or `index-null-aware-anti-join` |
| Eligible correlated `EXISTS` with an equality key | `hash-semi-join` or `index-semi-join` |
| Eligible correlated `NOT EXISTS` with an equality key | `hash-anti-join` or `index-anti-join` |
| `EXISTS` that is not eligible, index on the correlated equality columns | Indexed seek per outer row; the full inner predicate runs after the seek |
| Same, without such an index | Full inner scan per outer row |
| Other correlated scalar, `EXISTS`, `IN`/`NOT IN` or quantified body | Prepared once, then run per outer row through the full query pipeline (joins, aggregation) |
| Uncorrelated subquery of any kind, in any expression position | Evaluated once, result folded into the outer plan |
| Derived table in `FROM` | `derived-table-scan`, materialized once |
| CTE read once, or `NOT MATERIALIZED` | Inlined as a `derived-table-scan` in each reader |
| CTE read more than once, or `MATERIALIZED` | Computed once; readers show `computed_once=<name>` |

Position rules:

| Position | Supported forms |
| --- | --- |
| `SELECT` `WHERE`; `SELECT` list without grouping, aggregates or window functions | Scalar, `EXISTS`, `IN`/`NOT IN`, quantified. Correlated or uncorrelated. |
| `UPDATE ... SET` and `WHERE`, `DELETE ... WHERE` | The same forms. The outer scope is the target row. |
| `HAVING`, `JOIN ON`, `INSERT VALUES`, `ON CONFLICT DO UPDATE`, a grouped, aggregate or windowed select list | Uncorrelated only. A correlated form fails with `CADB0533`. |
| `ORDER BY`, `GROUP BY` | No subquery. Fails with `CADB0400`. |

- Uncorrelated subqueries also run in `CASE`, `BETWEEN` bounds and function
  arguments, inside a derived table, a set-operation operand and a view body.
- A correlated scalar subquery returns `NULL` for no rows and fails for more than
  one row.
- A name resolves in the nearest query first, then in enclosing queries. An
  inner column can hide an outer one. Qualify columns.
- In `UPDATE` and `DELETE`, correlated bodies read at the statement timestamp.
  They do not see changes made earlier by the same statement.
- A correlated `IN` or `NOT IN` runs for each outer row. See the next section for the
  forms that become a join.
- In a join, correlation is evaluated where all referenced outer aliases are
  available.
- A semi-join evaluates its inner `WHERE` in the subquery's own name scope. It can
  qualify a column with the inner alias.

### Semi-joins and anti-joins

A semi-join keeps each outer row that has a match. An anti-join keeps each outer row
that has no match. The rewrite needs all of these:

- The condition is in the `WHERE` of a `SELECT`, alone or joined with `AND`. A
  condition under `OR`, `NOT`, or `CASE` runs as a general subquery.
- It is an uncorrelated `IN` or `NOT IN`, or a correlated `EXISTS` or `NOT EXISTS`
  with an equality key.
- The subquery is simple enough. Check the plan to see if the rewrite applied.

The planner compares two methods by cost:

| Method | Work | Needs an index |
| --- | --- | --- |
| `hash-...` | One scan of the inner table into a hash table | No |
| `index-...` | One probe of a single-column index per outer row | Yes |

- A usable `FORCE_INDEX` hint on the inner table selects the index probes.
- A hash table past the memory limit spills to disk. With spill off, the join uses
  index probes or a nested loop.
- `NOT IN` against a nullable column follows SQL `NULL` rules. Use `NOT EXISTS` when
  you only want the rows without a match.

### Per-statement result reuse

Within one statement, a bounded cache can reuse a correlated subquery result
when the same outer values recur. This cuts repeated work in joins.

- The cache is not shared across executions.
- Volatile bodies, some references through enclosing query levels, and the
  simple indexed `EXISTS` path bypass it.
- Index the useful inner predicates and check the plan. Do not assume that every
  repeated body is cached.

### EXISTS and NOT IN details

- An `EXISTS` body discards its select list, `DISTINCT`, `GROUP BY` and
  `ORDER BY`. `EXISTS (SELECT 1 / 0 FROM posts)` does not divide by zero.
  Unknown names and known type errors in those clauses still fail.
- Aggregates, `HAVING`, `OFFSET` and `LIMIT` keep their meaning. `LIMIT 0` is
  false and reads no rows. A negative `LIMIT` or `OFFSET` is an error.
- A correlated `EXISTS` body can use joins, views, derived tables, set
  operations, aggregates, window functions and nested subqueries. It can omit
  `FROM` and read outer values only.
- An empty inner result makes `NOT IN` true, even for a `NULL` outer value. The
  inner `WHERE` decides whether the result is empty.
- A correlated subquery's value error is raised only when the expression uses
  the value. An unused `CASE` branch or `COALESCE` fallback can skip it.

Example rewrite target:

```sql
CREATE INDEX posts_user_idx ON posts (user_id);

SELECT email
FROM app_users
WHERE EXISTS (
  SELECT * FROM posts
  WHERE posts.user_id = app_users.id AND posts.published = true
);
```

Under a Serializable transaction, the indexed `EXISTS` seek range is protected
against phantoms.

## WITH queries

A CTE names a query for one statement. How it runs decides its cost:

- At the start of a statement or its source query, a CTE read once is inlined. Its
  reader runs it as a derived table.
- A CTE read more than once is computed once. Its rows are shared for the
  statement. `EXPLAIN` marks each reader with `computed_once=<name>`.
- `MATERIALIZED` asks for one computation. `NOT MATERIALIZED` runs a separate copy
  for each reference.
- A computed-once CTE finishes in full before a reader gets a row, even when that
  reader has a `LIMIT`. Each reader filters its own copy of the kept rows.
- Use `NOT MATERIALIZED` for a large result that a reader only partly reads.
- The kept rows can spill to disk. They are released when the statement ends.
- A `WITH` inside parentheses is always inlined, even with `MATERIALIZED`.
- Readers of a computed-once CTE see the same `random()` values.
- An index hint on a CTE reference, such as `x@{FORCE_INDEX=...}`, fails with
  `CADB0400`.
- `EXPLAIN` shows the inner plan of each inlined CTE under its
  `derived-table-scan` row. A computed-once CTE shows its plan once, under the
  first reader.
- The `WITH` queries of one statement can copy at most 250,000 parse nodes when
  they expand references. A chain of small CTEs where each reads the previous one
  twice reaches it after about 13 steps. It fails with `CADB0413`. Shorten the
  chain or store an intermediate result.

The keyword goes after `AS`:

```sql
WITH paid AS NOT MATERIALIZED (
  SELECT id, customer_id, total FROM orders WHERE status = 'paid'
)
SELECT id, total FROM paid WHERE customer_id = 42;
```

### Recursive CTEs

- The seed runs once. Each step reads only the previous step's rows. Recursion
  ends when a step produces no rows.
- A single reader streams rows as steps produce them, so its `LIMIT` can stop the
  recursion early.
- Several readers compute the whole result first. An outer `LIMIT` then does not
  stop the recursion.
- Work tables can spill. The duplicate set of `UNION` (not `UNION ALL`) stays in
  memory.
- `UNION` drops rows already produced, which can end a walk over a cyclic graph. A
  changing depth or path column keeps rows distinct, so add a stopping predicate.

| Setting | Default | Limit |
| --- | --- | --- |
| `max_recursive_cte_iterations` | `10000` | Recursive steps that produce rows |
| `max_recursive_cte_rows` | `10000000` | Output rows per run, seed rows included |

Both are runtime cluster settings. `0` disables a limit. Past either limit the
statement fails with `CADB0560 RecursiveQueryLimitExceeded`. A retry without a
change fails again. Add a stopping predicate before you raise a limit.

## LATERAL and VALUES sources

A `LATERAL` source reads columns of the sources to its left:

```sql
SELECT c.id, o.id, o.total
FROM customers AS c
CROSS JOIN LATERAL (
  SELECT id, total FROM orders
  WHERE customer_id = c.id ORDER BY total DESC LIMIT 2
) AS o;
```

- The planner keeps the written join order and uses nested loops for lateral
  sources. `EXPLAIN` marks the join `lateral`.
- The body runs per left row. Repeated left values can share a small result within
  the statement. A volatile body runs again for each left row.
- Under `EXPLAIN (ANALYZE)`, the join shows `lateral-runs=` (body runs),
  `lateral-kept-reads=` (left rows served by an earlier run) and `lateral-ms=`
  (time in the body). Compare `lateral-runs` with the left row count.
- A table-function argument that reads a left column also runs per left row, with
  or without the `LATERAL` keyword: `FROM t, jsonb_each(t.payload)`. An argument
  without column references runs once.
- Filter the left side before the lateral source. The left row count sets the
  number of body runs.

A `VALUES` list gives a small inline relation:

- It runs through derived-table and `UNION ALL` execution.
- For thousands of reusable rows, use a stored table instead.
- A source-only `EXPLAIN` shows `values(alias=v, rows=N)`.

## Statistics

| Statistic | Maintained by |
| --- | --- |
| Row count, index entry counts, min/max of indexed columns | Every write (advisory, always approximately current) |
| Histograms, distinct counts per column and per composite key prefix, most common values, `NULL` share | `ANALYZE` (manual or automatic) |

- `ANALYZE` collects the leading column of every index, then other columns, up to
  `stats_analyze_max_columns` (32) in total. `0` keeps only the leading index
  columns. A filter on an unindexed column can therefore get a real estimate.
  `BYTES`, `JSONB` and `ARRAY` columns and expression index keys get no column
  statistics.
- Filter estimates use the values bound to parameters. `status = @status` gets the same
  estimate as the literal. A parameter with no value at plan time gets a fixed estimate.
- Equality estimate on a heavy value: that value's share from the most common values.
- Equality estimate on any other value: `(1 − heavy shares) / (NDV − heavy count)`, at
  least one row. With no heavy value this is `1 / distinct_count`.
- The same rule prices filters and index scans. After `ANALYZE`, a common value and
  a rare value can get different estimates on one index.
- Range estimate: from the histogram. An inclusive bound on a heavy value carries its
  whole mass.
- `col LIKE 'abc%'`: the histogram range of the prefix.
- Other `LIKE` and `ILIKE` patterns: the share of histogram bucket bounds that match.
  The fallback applies without a histogram. `NOT LIKE` is `1 −` that share.
- `a = ? AND b = ?` over a composite index uses the measured `key` row for
  `a,b`, not a product of two selectivities.
- Manual `ANALYZE TABLE` reads the whole table at full scan rate, so its time grows
  with the table. Row counts, index entry counts and bounds come from the full scan.
- `stats_analyze_sample_rows` (100,000) is the number of values that it keeps per
  column for the histogram, as a uniform sample. It limits memory, not the scan. `0`
  turns the sampling off. `status` in the result says when it sampled.
- Its distinct counts are exact up to that number of distinct values, and estimates
  above it.
- Manual `ANALYZE TABLE` reads its own snapshot and cannot make your transaction abort. In a transaction
  with uncommitted writes, it fails with `CADB0522` and the transaction rolls
  back.
- Automatic analyze reads all rows at up to 50,000 rows/s, builds histograms from
  a 10,000-value sample per column, and estimates NDV with HyperLogLog (about
  2.3 % error). It runs one table at a time and pauses when foreground work in
  flight exceeds `auto_analyze_load_pause_threshold` (default 16).
- Stale rule: `mutations_since_analyze >= 0.20 × row_count + 500`.
- With `auto_analyze_enabled` off, histograms and distinct counts change only after a
  manual `ANALYZE`.
- Opt one table out:

```sql
ALTER TABLE application_logs SET (sql_stats_automatic_collection_enabled = false);
```

- After `TRUNCATE`, previous statistics are ignored. Run `ANALYZE` after
  refilling.
- A materialized view gets counts at refresh but no histograms until analyzed.
- A plain view has no statistics (`CADB0523`).

## Plan cache

- Off by default. Caches decisions, not rows or literals.
- Single table: index name and scan kind. Join: alias order and build mode.
- Invalidated by schema changes, index changes and new analyzed statistics.
  DML row-count changes do not invalidate it.
- Every statistics publish, manual or background, bumps the table's analyze generation
  on that node. The next lookup of an affected shape misses and plans again. A running
  statement keeps its plan.
- Another node loads a table's statistics once and keeps them until the entry is
  evicted or the node restarts. Until then it plans with the older statistics.
- A single-table entry keeps the estimate it was made for. A hit re-estimates. If the
  `WHERE` selectivity or the `LIMIT` demand moved by more than 4 times, it plans again.
- Risk: a decision made for one literal can still be slow for another when the
  estimate does not move. Disable the cache to compare against a fresh plan.
- Distributed (fragment) plans never come from the plan cache.
- `EXPLAIN` never reads the plan cache, so it shows a fresh plan. When repeated
  runs behave differently from that plan, turn the cache off to compare.

## Known planner limits

- Statistics are estimates. Skew estimates are one pair of columns at a time, and a
  cross-table correlation that no column statistic shows still misleads the model.
- `EXPLAIN (LOGICAL)` shows the physical tree.
- Descending use of an index is limited to indexes declared `DESC`.
- `COUNT(DISTINCT ...)` is not supported.
- Interesting orders are not kept in the join search. It does not keep a costlier
  sub-plan for an order a parent needs.
- A tree with an outer join gets no search. It keeps its written order.
- A `LATERAL` source keeps its written order and always runs as a nested loop.
- A computed-once CTE runs in full before a reader gets a row, even under `LIMIT`.
- When the query writes only `a.x = b.x AND b.x = c.x`, no edge joins `a` and `c`
  directly.
- A heuristic or repaired join input can get a fixed 10,000-row fallback
  estimate.

Sources: https://camusdb.github.io/docs/query-planning,
https://camusdb.github.io/docs/query-planner-internals,
https://camusdb.github.io/docs/sql-indexes (expression indexes),
https://camusdb.github.io/docs/show-statistics,
https://camusdb.github.io/docs/automatic-analyze,
https://camusdb.github.io/docs/spill-to-disk,
https://camusdb.github.io/docs/json,
https://camusdb.github.io/docs/sql-queries,
https://camusdb.github.io/docs/joins-and-subqueries,
https://camusdb.github.io/docs/statement-nesting-limit,
https://camusdb.github.io/docs/data-types,
https://camusdb.github.io/docs/explain,
https://camusdb.github.io/docs/sql-expression-syntax,
https://camusdb.github.io/docs/engine-stats (join fallbacks)
