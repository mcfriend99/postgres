[⤌ Back](./index.md)

# Module result

`QueryResult` and `Cursor` — result containers for executed queries.
`QueryResult` holds all rows of a completed (non-cursor) query.
`Cursor` is a doubly-linked, cacheable forward/backward iterator over a
server-side portal, fetching rows in batches to minimise memory pressure.

## Classes

### `class QueryResult`

Holds the complete result of a query executed without cursor mode.
### Example
```blade
var result = conn.query('select id, name from users')
echo result.row_count()      # number of rows
echo result.rows[0]        # first row as a dict
echo result.columns[0]     # first column descriptor dict
echo result.command_tag    # e.g. 'SELECT 3'
```

This module implements the following decorated functions: `@to_string`.

#### Properties

- `rows` (*list*)

  List of row dicts.  Each dict key is the column name.

- `columns` (*list*)

  List of column descriptor dicts, each with keys:
  `name`, `type_oid`, `format`, `table_oid`, `col_attr`.

- `command_tag` (*string*)

  The command completion tag returned by the server, e.g. `'SELECT 5'`.

- `notices` (*list*)

  List of notice/warning dicts from the server, if any.


#### Methods

- `row_count()`

  Returns the number of rows in the result.

- `QueryResult(rows, columns, tag, notices)` (Constructor)

- `first()`

  Returns the first row, or `nil` if the result is empty.

- `last()`

  Returns the last row, or `nil` if the result is empty.

- `scalar(col_name, default_value)`

  Returns the value of column `col_name` from the first row, or `default`
  if the result is empty.

  #### Parameters

  - string  col_name  Column name.

  - any     default   Default value when result is empty.

- `each(fn)`

  Iterates rows, calling `fn(row, index)` for each.

  #### Parameters

  - function fn  Callback receiving `(row_dict, index)`.

- `map(fn)`

  Returns a new list containing `fn(row)` for each row.

  #### Parameters

  - function fn  Transform function receiving a row dict.


### `class Cursor`

A server-side cursor backed by a PostgreSQL portal.
Rows are fetched from the server in batches (`fetch_size`), cached in a
doubly-linked list, and exposed through `next()` / `prev()` navigation.
This minimises both memory usage and round-trips.
### Usage
```blade
var result = conn.query(sql, { cursor: true })
var cursor = result.cursor
var row
while ((row = cursor.next())) {
  echo row
}
cursor.close()
```
### Bidirectional navigation
```blade
cursor.next()   # advance and return the next row (nil at end)
cursor.prev()   # move back and return the previous row (nil at start)
cursor.reset()  # rewind to before the first row
```

This module implements the following decorated functions: `@to_string`.

#### Properties

- `name` (*string*)

  The cursor name (portal name on the PostgreSQL server).

- `columns` (*list*)

  Column descriptors (same format as `QueryResult.columns`).

- `fetch_size` (*number*)

  Number of rows to fetch per batch.  Default: 100.


#### Methods

- `Cursor(protocol, name, columns, fetch_size)` (Constructor)

- `next()`

  Advances to and returns the next row, or `nil` when exhausted.
  Fetches the next batch from the server when the local cache is depleted.

- `prev()`

  Moves back to and returns the previous row, or `nil` when at the start.

- `reset()`

  Rewinds the cursor position to before the first cached row.
  Does*not** re-execute the query; previously fetched rows remain cached.

- `fetched_count()`

  Returns the total number of rows fetched from the server so far.

- `close()`

  Closes the cursor, releasing the server-side portal and returning the
  connection to its pool (if pool-managed).

