[⤌ Back](./index.md)

# Module statement

`PreparedStatement` — a named prepared statement for optimised, repeatable
query execution.
Prepared statements are parsed by the server once and cached for the
lifetime of the connection.  Repeated executions skip the parse phase and
go straight to the bind/execute cycle, significantly reducing latency for
hot-path queries.
### Example
```blade
import postgres { Connection, DataTypeOIDs }
var conn = Connection('postgres://localhost/mydb')
conn.connect()
var stmt = conn.prepare(
  'insert into events (user_id, action) values ($1, $2)',
  { paramTypes: [DataTypeOIDs.Int4, DataTypeOIDs.Text] }
)
iter var i = 0; i < 1000; i++ {
  stmt.execute({ params: [i, 'click'] })
}
stmt.close()
conn.close()
```

## Classes

### `class PreparedStatement`

Represents a named prepared statement on a PostgreSQL connection.
Obtain an instance via `Connection.prepare()` rather than constructing
directly.

This module implements the following decorated functions: `@to_string`.

#### Properties

- `name` (*string*)

  The server-side statement name.

- `param_oids` (*list*)

  List of parameter OIDs as reported by the server after parsing.

- `columns` (*list*)

  Column descriptors of the result set (empty for non-SELECT statements).


#### Methods

- `PreparedStatement(protocol, name, param_oids, columns)` (Constructor)

- `execute(options)`

  Executes the prepared statement with the given parameters and returns a
  `QueryResult`.
  ### Options
  | Key         | Type   | Default | Description                        |
  |-------------|--------|---------|------------------------------------|
  | `params`    | list   | `[]`    | Parameter values ($1, $2, …).      |
  | `cursor`    | bool   | `false` | Return a streaming `Cursor`.       |
  | `fetchSize` | number | `100`   | Rows per batch when `cursor:true`. |
  | `rowMode`   | string | `'dict'`| `'dict'` or `'list'` row format.  |

  #### Parameters

  - dict    options  Execution options.

- `close()`

  Closes the prepared statement on the server, freeing its resources.
  After closing, any attempt to `execute()` will raise a `ClosedError`.

- `is_closed()`

  Returns `true` if the statement has been closed.

