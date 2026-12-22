# drizzle-sybase

[![npm version](https://img.shields.io/npm/v/drizzle-sybase.svg)](https://www.npmjs.com/package/drizzle-sybase)
[![npm downloads](https://img.shields.io/npm/dm/drizzle-sybase.svg)](https://www.npmjs.com/package/drizzle-sybase)
[![license](https://img.shields.io/npm/l/drizzle-sybase.svg)](https://github.com/cjnoname/drizzle-sybase/blob/main/LICENSE)

Drizzle ORM driver for **Sybase ASE** with built-in FreeTDS native bindings.

Zero system dependencies — FreeTDS is statically compiled into the native addon. Works on Lambda (ARM64/x64), containers, and local dev without installing anything.

## Install

```bash
npm install drizzle-sybase
# All platform binaries are included — only the matching one is loaded at runtime
```

## Usage

```ts
import { eq, sql } from "drizzle-orm";
import { createSybaseDrizzle, sybaseTable, int, varchar, datetime } from "drizzle-sybase";

// Define schema
const users = sybaseTable("users", {
  id: int("id").primaryKey().identity(),
  name: varchar("name", { length: 100 }).notNull(),
  email: varchar("email", { length: 200 }),
  createdAt: datetime("created_at")
});

// Create database instance (with connection pool)
const db = createSybaseDrizzle({
  host: "sybase-host",
  port: 5000,
  database: "mydb",
  username: "sa",
  password: "secret",
  max: 10 // max pool connections
});

// SELECT — rows are keyed by property name ({ id, name, email, createdAt })
const rows = await db.select().from(users).where(eq(users.name, "Alice"));

// INSERT (returns @@identity for identity columns)
const { insertId } = await db.insert(users).values({ name: "Bob", email: "bob@test.com" });

// UPDATE
await db.update(users).set({ email: "new@test.com" }).where(eq(users.id, 1));

// DELETE
await db.delete(users).where(eq(users.id, 1));

// Transaction (real BEGIN TRAN / COMMIT on single connection)
await db.transaction(async tx => {
  await tx.insert(users).values({ name: "Charlie" });
  await tx.update(users).set({ name: "Charles" }).where(eq(users.name, "Charlie"));
});

// Raw SQL
const result = await db.execute(sql`EXEC sp_helpdb`);

// Cleanup
await db.close();
```

## Type Inference

Row and insert types are inferred from the table definition, matching exactly
what the driver returns at runtime:

```ts
type User = typeof users.$inferSelect; // or InferSelectModel<typeof users>
// { id: number; name: string; email: string | null; createdAt: Date | null }

type NewUser = typeof users.$inferInsert; // or InferInsertModel<typeof users>
// { name: string; email?: string | null; createdAt?: Date | null }
```

- **Nullability**: a column is `T | null` unless it is `.notNull()` (or a primary key).
- **Insert**: a column is required only if it is not null and nothing else fills it. Optional are columns with `.default(value)` or `.hasDatabaseDefault()` — both declare a database `DEFAULT`, as `.default()` does in drizzle: the driver omits the column and the server fills it, `value` itself is never sent — and columns with `.$defaultFn()` / `.$onUpdateFn()`, which the driver computes. Identity columns are not accepted at all; the server assigns them.
- **Select results** follow the query. `db.select()` returns the table row; `db.select({ ... })` returns one key per field — a `sql<number>` expression is a `number`, a raw string expression `unknown`. A `leftJoin` makes the joined table's columns nullable, a `rightJoin` every earlier table's. A table given by name (`from("#tmp")`) is untyped.
- **Clashing joins** do not compile: with no fields, every column lands in one flat row, so joining two tables that share a property name is a type error naming the property. Pass the fields explicitly instead.
- **Use the returned builder.** Builders change in place (as in drizzle), but only the value a method returns carries the updated type: chain the calls, or keep the result (`const joined = q.leftJoin(...)`) — a bare `q.leftJoin(...)` leaves `q` typed as before.
- **Narrowing**: `.$type<"active" | "disabled">()` narrows a column's value type.

| SQL type                                                                           | Read as   | Accepted on write                                                                            |
| ---------------------------------------------------------------------------------- | --------- | -------------------------------------------------------------------------------------------- |
| `int`, `smallint`, `tinyint`, `unsigned smallint`, `unsigned int`, `float`, `real` | `number`  | `number`                                                                                     |
| `bigint`, `unsigned bigint`                                                        | `bigint`  | `bigint` or a digit string                                                                   |
| `numeric`/`decimal`, `money`, `smallmoney`                                         | `string`  | a digit string; also a `number` if precision ≤ 15, a `bigint` if a wider integer (see below) |
| `bit`                                                                              | `boolean` | `boolean`                                                                                    |
| `datetime`, `smalldatetime`                                                        | `Date`    | `Date`                                                                                       |
| `date`, `time`, `bigdatetime`, `bigtime`                                           | `string`  | `string` (see [Date and Time Columns](#date-and-time-columns))                               |
| `char`, `varchar`, `nchar`, `nvarchar`, `unichar`, `univarchar`, `text`            | `string`  | `string`                                                                                     |
| `binary`, `varbinary`, `image`                                                     | `Buffer`  | `Buffer`                                                                                     |
| `unitext`                                                                          | `Buffer`  | `Buffer` — UTF-16LE: `Buffer.from(s, "utf16le")` / `buf.toString("utf16le")`                 |

`unitext` is bytes because db-lib receives it as an image: there is no way to tell
it apart in a result, and a string literal written to it goes through the server
charset and loses what that cannot represent. UTF-16LE bytes round-trip exactly.
`ntext()` is deprecated — ASE has no such type.

Every insert/update value may also be a SQL expression, e.g. `` sql`getdate()` ``.

Comparison operators come from `drizzle-orm` and do not check the compared
value against the column type: `eq(users.id, "x")` compiles.

## Bulk Reads (Column by Column)

For exports — Arrow, DuckDB, Parquet, CSV — `db.executeColumns()` returns the
result column by column instead of as one object per row. Each column is a
single array holding every row's value, decoded as in row results:

```ts
const { columns, rowCount } = await db.executeColumns(
  sql`select id, name, created_at from users where id > ${lo} and id <= ${hi}`,
  { maxRows: 5_000_000 }
);
for (const { name, type, values, nulls } of columns) {
  // name: "id", type: "int", values: Int32Array, nulls: Uint8Array | undefined
}
```

- Fixed-width columns are typed arrays — `Int32Array` (`tinyint`,
  `smallint`, `int`), `Float64Array` (`float`, `real`, `unsigned smallint`,
  `unsigned int`), `BigInt64Array` (`bigint`), `BigUint64Array`
  (`unsigned bigint`), and `Float64Array` of epoch milliseconds for `datetime`
  and `smalldatetime` (the instant a row's `Date` holds — `new Date(ms)` — at
  8 bytes per value instead of a ~100-byte `Date`). A typed array cannot hold
  `null`, so NULL reads as `0` there: check `nulls`, which is 1 for each NULL
  (and `undefined` when the column has none).
- Every other column is a plain array with `null` in place: `boolean` (`bit`),
  `Buffer` (binary types), `string` (the rest, including `money` and
  `numeric`).
- It is also on `tx`, `withConnection`'s handle, `SybaseSession`
  (`executeColumns`), `SybasePool` and `SybaseConnection` (`queryColumns`; there,
  as with their `query`, datetime columns are canonical text).

Row results are built from the same column data, so `execute()` and
`select()` are fast too; the column form saves building the row objects and
hands numbers over without boxing them.

### Straight to a file (CSV → DuckDB / Parquet)

To land a large result rather than process it in JS, `db.executeToFile()`
writes the rows to a CSV file as they arrive, on the native worker thread: one
row is held at a time and no JS value is created, so memory does not grow with
the number of rows (only with the largest single value) and the event loop
stays free. The file is written beside `path` and renamed into place when the
query succeeds: a failed query leaves an existing file untouched and no partial
one behind, and a query whose connection was closed before it finished (as on a
hard timeout) publishes nothing — unless the close lands while the finished file
is being renamed into place: then it is still published, possibly just after the
call has rejected (only a slow file system makes that window noticeable). So a
retry after a timeout should write to a path of its own: one into the same path
could be overwritten by the late rename of the attempt that timed out. On Linux and macOS the file is created
readable by its owner only (mode `0600`), since it holds query results; `chmod`
it if another user must read it. The file is not fsynced: it is meant to be read
right away (by DuckDB, or an upload), not to survive a crash of the machine.

```ts
const file = await db.executeToFile(sql`select id, name, created_at from users`, {
  path: "/tmp/users.csv"
});
// { columns, columnTypes, rowCount, affectedRows, bytes }

// DuckDB then turns it into Parquet:
const types = {
  int: "INTEGER",
  smallint: "SMALLINT",
  tinyint: "UTINYINT",
  bigint: "BIGINT",
  float: "DOUBLE",
  real: "DOUBLE",
  bit: "BOOLEAN",
  datetime: "TIMESTAMP"
};
const columns = file.columns
  .map((name, i) => `'${name}': '${types[file.columnTypes[i]] ?? "VARCHAR"}'`)
  .join(", ");
await duck.run(`copy (select * from read_csv('/tmp/users.csv', header = true, quote = '"', escape = '"',
  nullstr = '', allow_quoted_nulls = false, auto_detect = false, columns = {${columns}}))
  to '/tmp/users.parquet' (format parquet)`);
```

- **Format:** RFC 4180 CSV in UTF-8 with a header row. **NULL is an empty
  unquoted field and the empty string is `""`**, so the two stay distinct with
  `nullstr = ''` and `allow_quoted_nulls = false`.
- **Values** are what a row result holds, as text: floats in the fewest
  significant digits (15–17) that read back as exactly the same double, `bit` as `true`/`false`, `money` and `numeric`
  exactly, datetime types as their stored wall clock (not converted to any
  zone), binary as lowercase hex (empty bytes as `""`, like an empty string). Text that is not valid UTF-8 gets the same
  U+FFFD replacement a JS string would.
- **No default row cap** (rows are not accumulated); `maxRows` still truncates
  if given. The query's `hardTimeoutMs` (default: twice the connection
  `timeout`, at least 30 s) covers the whole export — set it for long ones.
- Only the first result set is written. A batch with none (DML only) writes an
  empty file, with `columns: []`.
- It is also on `tx`, `withConnection`'s handle, `SybaseSession`
  (`executeToFile`), `SybasePool` and `SybaseConnection` (`queryToFile`).

Measured in AWS Lambda against ASE 16, 1M rows to Parquet: about 1.8 s via the
file (main thread busy ~20 ms, peak RSS ~0.4 GB) against about 4.7 s via
`executeColumns` and the DuckDB appender (main thread busy ~3 s, peak RSS
1.1–1.6 GB).

## Bulk Copy (bcp, in process)

`db.bulkInsert()` loads rows with ASE's bulk copy protocol — what the `bcp`
utility uses — from inside the process: no `bcp` binary, no separate Lambda,
no payload limits. Rows are arrays of values or TSV, read as the copy goes:

```ts
const { rowsCopied, batches } = await db.bulkInsert({
  table: "apradb..DDSD", // db..table, db.owner.table, owner.table, table or #temp
  columns: ["RCSBkey", "cd_unit_type", "line_number", "price"], // default: every column
  rows: [["A0000001", "C", 1, "12.3456"] /* , ... */], // arrays, an async generator, or TSV
  batchSize: 20_000, // default "all": one batch for the whole call
  expectedRows: 20_000 // optional: fail unless exactly this many are copied
});
// { rowsCopied: 20000, batches: [{ rows: 20000 }], rejected: [], rejectedCount: 0, elapsedMs }
```

It is on `db` (a pooled connection) and on `withConnection`'s handle (to load a
`#temp` table created in the same callback). It is not on a `db.transaction()`
handle, and is refused when a transaction is open, or in chained mode (where
every statement opens one): each batch it commits must be committed for good.

**Rows.**

- **Values:** any `Iterable` or `AsyncIterable` of arrays — an array, a
  generator, an object-mode stream.
- **TSV:** a `string` or `Buffer` of UTF-8 text, or an iterable of such pieces
  (e.g. `fs.createReadStream(path)`) split anywhere. bcp's character format:
  fields separated by tab, rows by `\n` or `\r\n`, an empty field is NULL, no
  quoting, binary columns in hex. As in bcp, every line is a row — an empty one
  too — and a byte-order mark is data.
- An array of strings is TSV pieces, not rows: `["a", "b"]` is the one row
  `ab`; rows of values are arrays (`[["a"], ["b"]]`).
- **Memory:** the input is never held whole. Rows are read ahead of what is
  being sent, so reading and sending overlap: about three chunks of up to 4 MiB,
  plus a copy of the TSV piece being cut (a stream's are 64 KiB).

**Atomicity.** Each batch is a transaction on the server: it commits whole or
not at all. With `batchSize: "all"` (the default), a failure before the server
confirms the copy's end commits nothing. With a batch size, each batch commits
as soon as it is full — even when it turns out to be the only one, before the
source is known to have ended — so a failure after it (the source throwing on
its next row, say) leaves it committed, and the error says exactly which:

```ts
try {
  await db.bulkInsert({ table, rows, batchSize: 20_000 });
} catch (err) {
  if (err instanceof SybaseBulkCopyError) {
    err.rowsCommitted; // rows of the batches the server confirmed before the failure
    err.batches; // [{ rows }, ...] — the batches committed, each with its count
    err.rowsInDoubt; // see below; 0 in every other case
    (err.row, err.column); // the input row (1-based) and column a refused value was in
    err.cause; // SybaseQueryError (e.g. Msg 2601 duplicate key), SybaseTimeoutError, ...
    err.kind; // "refused" | "source" | "server" | "connection" | "timeout"
    err.retryable; // true for a lost connection, a timeout, a deadlock or a failed lock wait; never for refused rows
    err.settled; // the server is done with the copy: the table now shows what it left (see below)
  }
}
```

Decide whether to try again on `retryable` (or `kind`), not on
`connectionDead`: a failed copy always closes its connection — that is what
rolls back its open batch — so `connectionDead` is true for a refused row too.

A failed copy is abandoned by closing its connection — that is what makes the
server roll back the batch it never saw the end of — so the pool never hands
out a connection left in the middle of a copy. A duplicate key in a unique
index fails the batch that holds it, as a whole. The one case the outcome cannot be
known is when the connection is lost (or the deadline passes) while the server
is committing a batch: the answer never arrives, and the error reports those
rows as `rowsInDoubt` instead of guessing — every row of that batch handed to
the server, so an upper bound (rows it would have refused under `maxErrors` are
in it too). Only then does the caller have to look.

**Look only once it is `settled`.** A copy that gave up its connection rejects only once the server
has ended that connection's session, or `settleTimeoutMs` (default 60 s, on top of
`hardTimeoutMs`) has passed. The server finishes the command it is in — loading or committing the
last batch, which under a slow disk can take minutes — before it notices the connection is gone,
and until then the table does not show the copy's rows: counting them at once can find none of a
batch that is about to commit, and sending the copy again races the abandoned one (its rows meet
the new ones as duplicate keys, or the other way round). The connection's session (its `@@spid`, read
when it opened) is looked for in `master..sysprocesses` on a connection of its own, every 500 ms. `err.settled` says whether the server is done: true — or the connection was
kept — and the table holds all it ever will of the copy; false (the session outlived the wait, or
could not be looked for) and what the copy left is not known yet — and, with rows in doubt, the copy
is not `retryable`: a repeat would race the batch that may still commit.

**Bulk copy is not an `insert`: CHECK constraints, foreign keys, rules and
triggers are not applied.** This is ASE's bulk copy itself — the `bcp` utility
behaves the same — not this driver: the server checks a row's types, NOT NULL
and unique indexes, but a row that breaks a CHECK constraint or references a
missing parent row is stored, and no insert trigger fires (checked against ASE
15.7). So a copy into a table that has any of these is **refused** before it
starts, naming what the table has. Load such a table through a staging table
and an `insert ... select`; or, when the rows are known to satisfy them (or the
trigger need not run), pass `allowConstraintBypass: true` to copy anyway. The
check is made once, as the copy starts: changing the table's constraints or
triggers while a copy into it runs is not supported.

**Counts are the server's.** `rowsCopied` and each batch's `rows` are what the
server reported when it committed (`bcp_batch` / `bcp_done`), never what was
sent; a batch whose count differs from what was sent fails the call.
`expectedRows` is checked before the last commit, so a mismatch commits
nothing more.

**Locking and size.** A batch is one transaction holding its locks until it
commits. Once a batch holds more rows than the table's lock promotion
threshold, ASE escalates to a **table lock** for the rest of that batch,
blocking every other reader and writer of the table until it commits: the
`row lock promotion HWM` for datarows tables (ASE's default is 200; many
servers raise it — the one this was tested on uses 25,000; see
`sp_configure "row lock promotion HWM"` and `sp_setrowlockpromote`), the `page
lock promotion HWM` for allpages tables. On a table others use, keep
`batchSize` below it. A batch is also logged as one transaction (a table with
indexes gets a fully logged "slow" bcp), so a very large single batch needs log
space for all of it. The driver does not cap or split batches behind your back.

**Values are copied exactly, or refused.** Each value is checked and converted
before it is sent, with the query builders' rules — except that money takes no
`bigint` here (below):

- `money`/`smallmoney` take a decimal string (`"12.3456"`) — **not a
  `bigint`**: an amount held as an integer may count whole units or
  ten-thousandths, and guessing wrong stores it 10,000 times off without an
  error. Turn it into the decimal string for its unit first.
- `numeric`/`decimal` take a decimal string or a `bigint` (a whole number).
  More fraction digits than the column keeps are
  refused, never rounded (`"1.50000"` is fine, `"12.34567"` into money is not).
  A `number` is refused where it cannot hold every value of the column.
- Integers must be in the column's range; `bigint` takes a `bigint` or digits.
- `datetime`/`smalldatetime` take a `Date` (written as its wall clock in the
  configured `timeZone`, like everywhere else) or a wall-clock string
  `YYYY-MM-DD[ HH:MM[:SS[.mmm]]]`, stored as written. The sub-millisecond
  rounding to 1/300 s is the server's own: a copied value equals the same
  literal inserted with SQL.
- A string longer than its column is refused, never cut — measured in bytes in
  the server's character set, after the trailing blanks ASE drops anyway.
- Bulk copy runs only against iso_1 and utf8 servers, the character sets text
  is converted to; any other is refused rather than sent unconverted.
- A TSV row longer than 4 MiB fails the copy (no table's row comes near it).
- On an iso_1 server text is sent as Latin-1; a character Latin-1 cannot hold
  (e.g. `中`) refuses its row, naming the row, column and character — it is
  not stored as `?` unless asked: `unmappable: "replace"` writes `?` for each
  such character instead (the text is then not copied exactly).
- Text holding a NUL character refuses its row, as SQL text with one is
  refused (db-lib would store a lone NUL as a blank).
- A number, date or bit given as a string of more than 127 characters refuses
  its row: no value of those types is written that long.
- In a datarows or datapages table, a row in which a variable-length column
  would start past byte 8191 refuses its row. Only a 16K-page server stores
  such rows, in a database with `allow wide dol rows` (on by default in
  temporary databases), in a wide row format the bulk copy does not implement.
  Load them into an allpages table instead (e.g. a staging table, then
  `insert ... select`).
- An empty string is stored as ASE stores `''` from SQL: one blank. NULL stays
  NULL — except that, as with the bcp utility, a NULL (an empty TSV field,
  `null`, `undefined`) or a column left out of `columns` gets the column's
  DEFAULT. `ignoreDefaults: true` keeps them NULL instead (bcp's
  `--ignoredefaults`).
- Identity columns are assigned by the server and left out of the default
  `columns`. `keepIdentity: true` copies them from the rows (bcp's `-E`;
  `identity_insert` is switched back off afterwards).
- `maxErrors: n` leaves up to `n` rows with a refused value out (listed in
  `rejected`) instead of failing; the default 0 fails on the first.

Column types that can be loaded: `tinyint`, `smallint`, `int`, `bigint`, `bit`,
`float`, `real`, `money`, `smallmoney`, `numeric`, `decimal`, `datetime`,
`smalldatetime`, `char`, `varchar`, `nchar`, `nvarchar`, `binary`, `varbinary`.
Columns of other types (`text`, `image`, `unichar`, `univarchar`, `date`,
`time`, `bigdatetime`, unsigned integers, `timestamp`, ...) can be left out of
`columns`.

**Timeouts.** `timeoutSeconds` is the cooperative timeout for each wait on the
server during the copy — including a batch's commit, which on a large indexed
table can take a while — and `hardTimeoutMs` (default: twice that, at least
30 s) bounds the whole call, reading the rows included. When it passes the
connection is closed, rolling back the open batch.

**Throughput.** The server sets the pace, not the driver. What helps:

- **Fewer, larger calls.** Each call costs about five round trips before and
  after its rows (reading the table, opening the copy, ending it). Load a large
  input in one call with `batchSize`, not many small calls.
- **Load staging tables before indexing them.** Every index is maintained row by
  row during the copy; build it afterwards.

Datarows and datapages tables are supported through FreeTDS changes not yet
released, carried in `patches/`.

## Timeouts

`timeout` (seconds, default 30) is the cooperative timeout of each connection:
when a statement waits on the server longer than that, db-lib cancels it and the
call fails with a `SybaseTimeoutError`, leaving the connection usable. It is
set on each connection's own DBPROCESS, not process-wide.

`timeoutSeconds` overrides it for one call, on `execute`, `exec`, `executeRaw`,
`executeColumns`, `executeToFile` and `bulkInsert`:

```ts
await db.execute(sql`exec long_report ${id}`, { timeoutSeconds: 600 });
await db.executeRaw("select ...", { timeoutSeconds: 5 });
```

It applies to that call only — set on its connection before the call and
restored after it; other calls, on that connection or others, keep theirs.

**Budget a call on its hard timeout, not on `timeoutSeconds`.** The cooperative
timeout limits each wait for the server, not the call: a query whose rows keep
arriving runs past it for as long as it takes. `hardTimeoutMs` bounds the whole
statement: when it passes, the call fails with a `SybaseTimeoutError` and the
connection is closed (the pool replaces it). The call settles by then, plus at
most one second — given a JS thread that is not blocked.

- **Default:** `max(2 * timeoutSeconds * 1000, 30000)` ms. A configured
  `hardTimeoutMs` applies to calls that do not set their own `timeoutSeconds`
  (a longer wait asked for must not be cut short by it).
- **`bulkInsert`:** it bounds the whole copy, reading the rows included, with no
  grace.
- **Abandoned calls:** the worker thread and the server session are released
  within about a second, even from one long wait (a lock, a `waitfor`).

```ts
// Each wait at most 30 s; the statement at most 45 s.
await db.execute(sql`exec check_batch ${id}`, { timeoutSeconds: 30, hardTimeoutMs: 45_000 });
```

**What it does not cover.** It starts when the statement is handed to the
native layer (waiting there for a worker thread counts). Not counted:

- waiting behind other calls on the same connection (several at once in a
  `withConnection` callback, say);
- up to `acquireTimeoutMs` (default 10 s) waiting for a pool connection;
- after a statement that may have left session state behind (an open
  transaction, `#temp` tables, a `SET`), a query or two to restore it, under
  the connection's `timeout`;
- for a read-only statement whose connection was lost, `retries` more attempts
  (default 2), each with its own acquire and hard timeout, `retryDelayMs` apart.

A call that must finish by a deadline needs an `acquireTimeoutMs` and
`hardTimeoutMs` that fit it, and a pool sized so calls do not queue.

## Multiple Result Sets

A batch or procedure that selects several times returns only its first result
set by default (`rows`), as before. `allResultSets: true` returns all of them —
every result set that has columns, in order — as `resultSets`, with `rows`
still the first:

```ts
const { rows, resultSets } = await db.executeRaw("exec report_with_totals @run = 42", {
  allResultSets: true
});
// resultSets: [[...detail rows], [{ total: "1234.5000" }]]
```

It works on `execute`, `exec`, `executeRaw` and `executeColumns` (there,
`resultSets` holds one `{ columns, rowCount }` per set). `maxRows` caps each
set on its own; as for one set, a set cut short there is not marked as such.
A statement of the batch that fails fails the call: the sets read before it are
not returned. `executeToFile` writes one result set and refuses the option.

## Why not `child_process` + `tsql`?

|                | Old (tsql child_process)    | New (native db-lib)            |
| -------------- | --------------------------- | ------------------------------ |
| Connection     | New process + TCP per query | Persistent pooled connections  |
| Overhead       | Fork + exec + parse stdout  | Direct C function call         |
| Types          | Everything is a string      | int → number, bit → boolean    |
| Transactions   | Hack (batch in stdin)       | Real BEGIN/COMMIT on held conn |
| Prepared stmts | Impossible                  | Possible (future)              |
| Lambda         | Needs Layer for tsql binary | Self-contained in node_modules |

## Supported Platforms

| Platform | Architecture          | Binary                            |
| -------- | --------------------- | --------------------------------- |
| Linux    | ARM64 (Graviton)      | `sybase_native.linux-arm64.node`  |
| Linux    | x64                   | `sybase_native.linux-x64.node`    |
| macOS    | ARM64 (Apple Silicon) | `sybase_native.darwin-arm64.node` |
| macOS    | x64 (Intel)           | `sybase_native.darwin-x64.node`   |
| Windows  | x64                   | `sybase_native.win32-x64.node`    |

All platform binaries are bundled in the package. At runtime, only the binary matching your `process.platform` + `process.arch` is loaded via `dlopen`.

- **Linux** binaries need glibc 2.34 or later — AWS Lambda's Amazon Linux 2023,
  Debian 12, Ubuntu 22.04 and later. musl (Alpine) is not supported.
- **Windows** needs the Microsoft Visual C++ runtime (it links `/MD`).
- **No TLS.** FreeTDS is built without a TLS library, so the connection to ASE
  is not encrypted: run it over a network you trust (a VPC, a VPN or an SSH
  tunnel).

## Building from Source

To rebuild the binary for one of the platforms above (the loader knows no
others):

```bash
# Requires: C compiler, node-gyp, curl. On Windows: scripts/build-win.ps1
bash scripts/build.sh
```

This will:

1. Download FreeTDS source, check its SHA-256, and apply
   `patches/freetds-<version>-*.patch` (fixes from FreeTDS's development branch
   not yet in a release, and a few of our own; each patch says which, and why)
2. Compile as static library (`libsybdb.a`)
3. Build the N-API addon linked against it
4. Place the `.node` file in `src/native/` (e.g. `sybase_native.darwin-arm64.node`),
   and in `dist/native/` when it exists (an installed package)

After a change to `binding.c` alone, `npm run build:native` rebuilds just the
addon and puts it in the same places.

## Architecture

```
┌─────────────────────────────────────────────────────┐
│  Your Application                                    │
│  db.select().from(users).where(eq(users.id, 1))    │
└──────────────────────────┬──────────────────────────┘
                           │ Drizzle API
┌──────────────────────────▼──────────────────────────┐
│  drizzle-sybase                                      │
│  - SybaseDialect (SQL generation)                    │
│  - Query Builders (SELECT/INSERT/UPDATE/DELETE)       │
│  - SybaseSession (execution + transactions)          │
│  - SybasePool (connection management)                │
└──────────────────────────┬──────────────────────────┘
                           │ N-API
┌──────────────────────────▼──────────────────────────┐
│  sybase_native.node (C addon)                        │
│  - connect() → dbopen()                              │
│  - query()   → dbcmd() + dbsqlexec() + dbresults()  │
│  - bulkSend()→ bcp_sendrow() + bcp_batch()/done()   │
│  - close()   → dbclose()                             │
│  - Async on libuv worker threads                     │
│  - FreeTDS libsybdb.a statically linked              │
└──────────────────────────┬──────────────────────────┘
                           │ TDS 5.0 (TCP)
                           ▼
              Sybase ASE Server (port 5000)
```

## Sybase SQL Dialect Notes

- **No LIMIT/OFFSET**: `limit()` is `SELECT TOP n` (offsets fetch `offset + limit` rows and skip the first `offset`); `limit()`/`offset()` take non-negative integers only. TOP, unlike `SET ROWCOUNT`, leaves nothing set on the connection
- **No RETURNING**: Uses `SELECT @@identity` after INSERT
- **No multi-row VALUES**: Each row is a separate INSERT statement; a multi-row insert runs all-or-nothing (in its own transaction, or under a savepoint inside `db.transaction`), so its locks are held until the last row is written
- **No CTEs (`WITH`) and no `FULL OUTER JOIN`**: ASE supports neither; use derived tables / `UNION` of left and right joins
- **Server-aborted transactions**: ASE rolls a transaction back on its own after some errors (conversion, divide-by-zero, deadlock). Once that happens the `tx` handle refuses further statements and `db.transaction` rejects instead of committing
- **Raw multi-statement batches are not atomic**: after a statement-level error (e.g. a duplicate key) ASE carries on with the rest of the batch, so earlier and later statements may already be applied when the error is reported. Run such batches inside `db.transaction()` if they must be all-or-nothing
- **Session state does not leak between pool users**: a connection always returns to the pool with no open transaction, `ROWCOUNT 0`, chained mode off, its original isolation level and the configured database. A raw statement outside `db.transaction()` that leaves a transaction open is rolled back and reported as an error — use `db.transaction()` instead. A connection that ran `setuser` is discarded rather than reused, since its original identity cannot be restored reliably. Other `SET` options (`dateformat`, `textsize`, ...) are not reset
- **Inside `db.transaction()`, the callback must not end the transaction itself**: a batch containing `COMMIT` or a `ROLLBACK` without a savepoint name is refused before it is sent — once it ran, the rest of its batch would run in autocommit. A procedure that commits or rolls back cannot be seen in the SQL: the driver detects it after the call (from `@@trancount`) and refuses every later statement (what the procedure committed stays committed). It cannot detect a procedure that ends the transaction and then begins another — the depth is the same — so do not call one that does. Savepoints (`save tran x` / `rollback tran x`) are fine
- **Results are capped at 1,000,000 rows**: a larger result fails rather than being silently cut short. Pass `maxRows` (`db.execute(query, { maxRows })`, also on `exec`, `executeRaw` and `executeColumns`) to raise the cap or accept a truncated result. `executeToFile` holds no rows and has no cap
- **Packet size**: `packetSize` defaults to 2048, ASE's out-of-the-box `max network packet size`. A server whose limit was raised (e.g. to 4096) can take a larger value for fewer round-trips on big results; one whose limit was lowered (it can go down to 512) needs a smaller one. A request above the server's limit is refused with the same "Login failed" (Msg 4002) as a wrong password — the error message points this out
- **Temporary tables do not outlive their query or transaction**: a `#temp` table created by a pool query is dropped when that query finishes (the next one may run on another connection), and one created inside `db.transaction()` is dropped when the transaction ends. To use one across several statements, run them in `db.withConnection(async conn => ...)`: one connection, no transaction, and its `#temp` tables are dropped when the callback returns. (Inside `db.transaction()` ASE only allows creating them when `ddl in tran` is enabled.)
- **Identifiers**: Quoted with `[brackets]`
- **Character sets**: on a server whose character set is `iso_1`, `char`/`varchar`/`text` hold Latin-1 bytes and are read and written as such — one byte per character, `é` as `0xE9` — so text written by other clients reads correctly and other clients read what the driver writes. A character past U+00FF cannot be held in those columns: string values containing one are sent as `U&'…'` literals, which store exactly into `unichar`/`univarchar`/`unitext` and which a `char`/`varchar` column refuses (Msg 2402) rather than storing garbled. Raw SQL text containing such a character (outside a `U&` literal) is refused before it is sent. `unichar`/`univarchar` are always read as Unicode. On a `utf8` server text is UTF-8 throughout; any other server character set is passed through unconverted, with a `DRIZZLE_SYBASE_CHARSET` warning. The character set is read when a connection opens (from `master..syscharsets`); if it cannot be read the connection fails rather than guess
- **Date format**: `'YYYY-MM-DD HH:MM:SS.mmm'` (no T separator)

## Exact Numeric Types

`money`, `smallmoney`, `bigint` and `numeric`/`decimal` hold more significant
digits than a JS double (money alone needs 19), so the driver never routes them
through one:

| Sybase type                                | Read as                | Accepts on write                                                  |
| ------------------------------------------ | ---------------------- | ----------------------------------------------------------------- |
| `money`, `smallmoney`, `numeric`/`decimal` | string (digits intact) | string → `convert(<type>, '...')`, number/`BigInt` → bare literal |
| `bigint`                                   | `BigInt`               | `BigInt`/number → bare literal, string → `convert(bigint, '...')` |
| `int`, `smallint`, `tinyint`               | number                 | bare literal                                                      |
| `float`, `real`                            | number                 | bare literal                                                      |

ASE refuses a quoted literal against these types (`Msg 257: Implicit conversion
from datatype 'VARCHAR' to 'MONEY' is not allowed`), so a decimal string bound to
one is wrapped in `CONVERT` — in `values()`, `set()` and in `where` / `join ... on`
/ `having` alike. The value stays quoted and escaped, so this is not an injection
vector, and `CONVERT` parses the digits server-side at full precision, so nothing
is lost.

Two cases are deliberately **not** wrapped, so that they fail loudly rather than
lose digits:

- **A literal with more fraction digits than the target keeps.** `'1.5'` against
  `bigint`, or `'1.234'` against `numeric(10,2)`, stays a plain string and ASE
  rejects it with Msg 257. Converting it would silently round instead.
- **`numeric`/`decimal` declared without a precision.** ASE defaults a bare
  `numeric` to `(18,0)`, which would round every fraction away, so
  `numeric("col")` never gets a `CONVERT`. Declare the width the column actually
  has — `numeric("col", { precision: 19, scale: 4 })` — and it works. Introspected
  schemas always carry the width, so this only affects hand-written ones.

`insertId` after an `INSERT` follows the same rule. `@@identity` is
`numeric(38,0)`, so an identity past 2^53 has no exact `number`; `insertId` is
`undefined` in that case and `insertIdText` carries the digits, which is always
populated when the table has an identity column.

### Serializing rows that contain a `bigint`

`bigint` columns come back as `BigInt`, which `JSON.stringify` refuses to
serialize. Nothing in the type system catches this, so anywhere a row reaches
JSON — an API response, a log line, a cache write — needs a replacer:

```ts
JSON.stringify(rows, (_, v) => (typeof v === "bigint" ? v.toString() : v));
```

### Arbitrary-precision arithmetic

The driver deliberately does none, and needs no decimal library: exact numerics
cross the wire as digit strings and `CONVERT` has ASE parse them server-side at
full precision. If you need to _compute_ with them, do it in your own code with
whichever library you already use, and hand back a plain decimal string:

```ts
import Decimal from "decimal.js";

const total = new Decimal(row.totPrRoyalty).plus("0.0001");
await db.update(winf).set({ totPrRoyalty: total.toFixed(4) }).where(...);
```

`$mapToDriver` can do that last step per column. There is no `$mapFromDriver`:
results are decoded from the type metadata the addon reports, and at that point
the query's schema is no longer available — `db.select().from("NAME")` returns `*`, joined
columns can share a name, and an aggregate belongs to no column. Converting on
read is a line at the use site instead.

A bare value interpolated into a raw `sql` template carries no column, so nothing
can be inferred for it. Bind it explicitly when the target is an exact numeric:

```ts
// Rejected by ASE — the literal is a plain string
await db.execute(sql`select * from WINF where tot_pr_royalty = ${"1.5000"}`);

// Converted, because the parameter knows its column
await db.execute(
  sql`select * from WINF where tot_pr_royalty = ${sql.param("1.5000", winf.totPrRoyalty)}`
);
```

## Date and Time Columns

`datetime` and `smalldatetime` are always returned as `Date`, and `Date` values
are always written as `'YYYY-MM-DD HH:MM:SS.mmm'`. The type never varies with
configuration, so a row is never sometimes a `Date` and sometimes a string.

These columns store a naive wall clock — no offset, no zone — so `timeZone` says
which zone that wall clock belongs to. It applies to both directions and defaults
to `UTC`:

```ts
const db = createSybaseDrizzle({
  /* ... */
  timeZone: "Australia/Sydney"
});
```

An invalid zone is rejected when the connection is created, not on the first
query. Leaving `timeZone` unset makes reads and writes exact inverses in UTC,
which is correct as long as nothing else interprets the stored values; set it when
the stored wall clocks are meant to be a particular zone's local time.

**Set it to the zone the server's clock is in.** Values written by the server
itself (`getdate()`, column defaults, other applications) are in that zone, and
reading them as another would shift every one by the difference. When a
connection opens, the driver compares the server's offset (`getdate()` against
`getutcdate()`) with `timeZone`'s and, if they differ, emits a process warning
with code `DRIZZLE_SYBASE_TIMEZONE`, once per server, database and zone.

A stored wall clock cannot always be mapped to one instant, because the column
holds no offset. Both cases follow `Temporal`'s `compatible` disambiguation,
which is also what `new Date("YYYY-MM-DDTHH:mm")` does with the process zone:

- **A wall clock a backward transition repeats** matches two instants. The
  **earlier** one is returned.
- **A wall clock a forward transition skips** matches none. It is moved forward
  by the size of the jump — what the zone's clocks did. Only reachable for values
  written by something other than this driver, since the driver never writes a
  wall clock that does not exist.

A `Date` outside what an ASE `datetime` can hold — before 1753-01-01 or after
9999-12-31 **on the server's clock** — is rejected before the statement is built,
rather than sent as a literal ASE answers with an arithmetic-overflow error that
names neither the column nor the value.

`date`, `time`, `bigdatetime` and `bigtime` are returned as canonical text
(`2016-06-09`, `09:48:46.753`, `2016-06-09 09:48:46.753456`) rather than `Date`: a
bare date or time is not an instant, and `bigdatetime`/`bigtime` carry microseconds
that a `Date` would silently truncate.

All of these are formatted by the native addon from the raw value, not by db-lib's
text conversion. db-lib formats through a locale-dependent format string, which in
several common locales drops the seconds and milliseconds entirely — under
`LANG=it_IT.UTF-8` the same value comes out as `09/06/2016 09:48`.

## Schema Introspection (generate schema from an existing database)

Reverse-engineer Sybase ASE tables into drizzle-sybase definitions, Zod
schemas, and TypeScript types — the Sybase equivalent of `drizzle-kit pull`.

The generated file imports `zod`, which this package does not depend on:
install it in the project that uses the generated code (`npm i zod`; the output
is checked against Zod 4). The `<Table>Row` / `New<Table>` types it exports are
identical to `typeof table.$inferSelect` / `$inferInsert`.

`nchar`/`nvarchar` lengths are read in characters using the server's own
`@@ncharsize`, so they are right on single-byte server charsets too.

### CLI

```bash
npx drizzle-sybase-introspect \
  --host=sybase-host --port=5000 --database=mydb \
  --username=sa --password=secret \
  --tables=USERS,ORDERS --owner=dbo \
  --out=src/drizzle/generated/sybase.ts
```

Credentials can also be supplied via env vars: `SYBASE_HOST`, `SYBASE_PORT`,
`SYBASE_DATABASE`, `SYBASE_USERNAME`, `SYBASE_PASSWORD`, `SYBASE_TABLES`.
Omit `--out` to print to stdout, and omit `--tables` to introspect all user tables.

### Programmatic

```ts
import { writeFileSync } from "node:fs";

import { introspectSybase, introspectWith } from "drizzle-sybase/introspect";

// Self-contained: opens a short-lived pool and closes it.
const { code, warnings } = await introspectSybase({
  host: "sybase-host",
  port: 5000,
  database: "mydb",
  username: "sa",
  password: "secret",
  tables: ["USERS", "ORDERS"]
});
warnings.forEach(w => console.warn(w));
writeFileSync("src/drizzle/generated/sybase.ts", code);

// Or reuse an existing db/pool (e.g. credentials from a secrets manager):
const db = createSybaseDrizzle({/* ... */});
const result = await introspectWith(db, { database: "mydb", tables: ["USERS"] });
```

The generator reads the Sybase system catalogs (`sysobjects`, `syscolumns`,
`systypes`, `syscomments`, `sysindexes`), resolves user-defined types back to
their base system type, halves byte lengths for national (Unicode) char types,
and emits:

- `sybaseTable(...)` definitions (single-column primary keys inline; composite
  keys preserved as a comment and in the exported `<table>Indexes` constant)
- `<table>Indexes` metadata (primary/unique flags + key columns)
- Zod select schemas (`<table>Schema` + `<Table>Row` type)
- Zod insert schemas (`<table>InsertSchema` + `New<Table>` type, identity columns excluded)

The two are not mirror images. `<Table>Row` describes what the driver actually
returns, so exact numerics are `z.string()` (digits intact) and `bigint` is
`z.bigint()`; it never coerces, because a coercion there would only paper over a
row type that disagrees with reality.

The insert schema accepts every type the column can hold **without losing
digits**, and no others:

| Column width                       | Insert accepts                                   |
| ---------------------------------- | ------------------------------------------------ |
| scale 0, precision ≤ 15            | `number` (integer) or an integer string          |
| scale > 0, precision ≤ 15          | `number` or a decimal string                     |
| scale 0, precision > 15 (`bigint`) | `BigInt` or an integer string — **not** `number` |
| scale > 0, precision > 15          | a decimal string only                            |

A plain `number` is refused for integers wider than a double on purpose:
`9007199254740993` has already become `...992` before any validator sees it, so
`z.coerce.bigint()` would report success on a value that had silently lost a
digit. The string forms are constrained to plain digit literals, which is exactly
what the dialect can write — anything else would reach ASE as a quoted value and
come back as Msg 257, so it fails validation instead.

Unmapped Sybase types fall back to `varchar` and are reported via `warnings`.

## License

MIT. The native binaries statically link [FreeTDS](https://www.freetds.org/),
which is licensed under the GNU LGPL; see
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
