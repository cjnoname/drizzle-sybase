# Changelog

All notable changes to this project will be documented in this file.

## [5.2.1](https://github.com/cjnoname/drizzle-sybase/compare/v5.2.0...v5.2.1) (2026-12-22)


### Bug Fixes

* **bulk:** Reject a copy that gave up its connection only once the server has ended its session ([7aebbe2](https://github.com/cjnoname/drizzle-sybase/commit/7aebbe2a8caf5830111ce8d0a9ea94f3cbca713a))
* **bulk:** Reject a copy that gave up its connection only once the server has ended its session ([1acaf5f](https://github.com/cjnoname/drizzle-sybase/commit/1acaf5f2930c8932c9106913ef01421c468526be))


### Code Refactoring

* **bulk:** Settle on the session's @[@spid](https://github.com/spid) read at login; no retry while a batch in doubt may commit ([7a31597](https://github.com/cjnoname/drizzle-sybase/commit/7a315977d1bf7eeb16aadb08392c967a8ab88eb9))

## [5.2.0](https://github.com/cjnoname/drizzle-sybase/compare/v5.1.2...v5.2.0) (2026-12-14)


### Features

* Upgrade bundled FreeTDS to 1.6.4 and dependencies to latest ([fc062f6](https://github.com/cjnoname/drizzle-sybase/commit/fc062f6e05e2790d054efb8126416f60ac270f48))

## [5.1.2](https://github.com/cjnoname/drizzle-sybase/compare/v5.1.1...v5.1.2) (2026-11-16)


### Bug Fixes

* Close the verification gaps left after [#18](https://github.com/cjnoname/drizzle-sybase/issues/18) and [#20](https://github.com/cjnoname/drizzle-sybase/issues/20) ([d98ae1f](https://github.com/cjnoname/drizzle-sybase/commit/d98ae1fe9263cfeb9c4515f9fcc2eed9e617a9e0))
* Flag a NULL variable column before a non-NULL one in a data-only-locked bulk copy ([08e380f](https://github.com/cjnoname/drizzle-sybase/commit/08e380f5d5f8ff1e360948cb659922e5c8863584))
* Flag a NULL variable column before a non-NULL one in a data-only-locked bulk copy ([0aa85da](https://github.com/cjnoname/drizzle-sybase/commit/0aa85daf1521c7132d6b567d67f7262c0d51fb2a))
* Refuse a data-only-locked bulk row whose variable column starts past byte 8191 ([f8e13c0](https://github.com/cjnoname/drizzle-sybase/commit/f8e13c0dbffc41e4f6c4db5d384062e234aa1f3b))
* Refuse a data-only-locked bulk row whose variable column starts past byte 8191 ([d562c2b](https://github.com/cjnoname/drizzle-sybase/commit/d562c2bdafbe6661582f1a20065ced984727d1f6))
* Say that a data-only-locked row past byte 8191 needs the unsupported wide row format ([6bf0587](https://github.com/cjnoname/drizzle-sybase/commit/6bf05879c5ac592a35f18dbef9a2fe6b18df0a3a))

## [5.1.1](https://github.com/cjnoname/drizzle-sybase/compare/v5.1.0...v5.1.1) (2026-11-11)


### Bug Fixes

* Count a bulk copy that failed waiting for locks as retryable ([da833ce](https://github.com/cjnoname/drizzle-sybase/commit/da833ced67c80364d2d65877948c51de54f9fcf6))

## [5.1.0](https://github.com/cjnoname/drizzle-sybase/compare/v5.0.0...v5.1.0) (2026-11-11)


### Features

* Say what a bulk copy failed on, and optionally replace what iso_1 cannot hold ([8b298e2](https://github.com/cjnoname/drizzle-sybase/commit/8b298e2eef3cc405f67bc33abf5bfaf80af52a41))

## [5.0.0](https://github.com/cjnoname/drizzle-sybase/compare/v4.0.0...v5.0.0) (2026-11-11)


### ⚠ BREAKING CHANGES

* behaviour that differs from 4.0.0:
    - A string holding a NUL character is refused in SQL (it was silently
      stripped).
    - insert() without .values() throws.
    - withConnection() throws when the session's state cannot be checked after
      the callback (the connection was lost, or its reset failed), even if the
      callback succeeded.
    - executeAtomic() refuses a batch containing COMMIT or ROLLBACK.
    - Introspection writes `{ owner: "dbo" }` for dbo tables, and no longer
      filters out tables named sys* or indexes named t*: generated schemas change.
    - A hard timeout's SybaseTimeoutError has timeoutMs set to the hard timeout
      itself and connectionDead true.
    - A call that sets its own timeoutSeconds does not inherit the configured
      hardTimeoutMs.

### Features

* In-process bulk copy, per-call timeouts and multiple result sets ([5993df5](https://github.com/cjnoname/drizzle-sybase/commit/5993df5ad660c24b845c3cf2884ff61f1a9bc8d4))


### Bug Fixes

* Copy the Linux test binary as root, and drop a redundant seconds check ([5dadca4](https://github.com/cjnoname/drizzle-sybase/commit/5dadca49c19d1559c19099f7d85f3ce0a0015f3f))

## [4.0.0](https://github.com/cjnoname/drizzle-sybase/compare/v3.2.0...v4.0.0) (2026-10-28)


### ⚠ BREAKING CHANGES

* on iso_1 servers, non-ASCII text is now decoded as Latin-1 instead of being passed through as (often invalid) UTF-8, so such values change. Text values containing NUL are no longer truncated at the first NUL. Connecting fails if the server character set cannot be determined. SQL text containing characters outside Latin-1 is rejected on iso_1 servers.

### Features

* Stream results to CSV, decode text by server charset, keep NULs ([519c2b6](https://github.com/cjnoname/drizzle-sybase/commit/519c2b6b49651269dadd7b111fd70c38b58b2e37))


### Bug Fixes

* Create CSV exports readable by their owner only ([f3b08bf](https://github.com/cjnoname/drizzle-sybase/commit/f3b08bfcadabe19ec67a9636acc177bc1a8c6467))


### Code Refactoring

* Sanitize UTF-8 without stepping the loop index back ([07f82d8](https://github.com/cjnoname/drizzle-sybase/commit/07f82d8e827421c8c2b28980fb3d206d8341d8be))

## [3.2.0](https://github.com/cjnoname/drizzle-sybase/compare/v3.1.0...v3.2.0) (2026-10-28)


### Features

* Columnar result transfer and executeColumns for bulk reads ([dcad3f4](https://github.com/cjnoname/drizzle-sybase/commit/dcad3f44503d37fd897ca237ea50f089e0cedb29))

## [3.1.0](https://github.com/cjnoname/drizzle-sybase/compare/v3.0.0...v3.1.0) (2026-10-24)


### Features

* Add isAlias property to SybaseTable class ([547cda3](https://github.com/cjnoname/drizzle-sybase/commit/547cda321ba80e8f7624481060aac46755c675ca))

## [3.0.0](https://github.com/cjnoname/drizzle-sybase/compare/v2.0.1...v3.0.0) (2026-10-23)


### ⚠ BREAKING CHANGES

* with() (CTEs) and fullJoin() removed; invalid limit/offset throw RangeError; unsigned ints are number/bigint; unitext is a Buffer and ntext() is deprecated; sybaseTable() is typed instead of any; COMMIT/ROLLBACK are refused inside db.transaction(); a raw batch leaving a transaction open is rolled back and rejected; connections that ran setuser are discarded; results over 1,000,000 rows throw unless maxRows is given; default packetSize is 2048; pagination uses TOP; #temp tables do not outlive their pool query or transaction (use db.withConnection()); invalid config throws.

### Features

* Harden pool, transactions and types; drop temp tables; add withConnection ([c866b8f](https://github.com/cjnoname/drizzle-sybase/commit/c866b8f046340f3bb733a0f4c7334684c899a383))


### Bug Fixes

* **clean:** Enhance path filtering to prevent deletion of absolute paths on Windows ([99707a9](https://github.com/cjnoname/drizzle-sybase/commit/99707a93333f846ab817ee7f7a472ec5b5d59630))
* **codec:** Optimize data type parsing to improve performance ([539eab3](https://github.com/cjnoname/drizzle-sybase/commit/539eab3bce659c30b6bc66ed7a18ff986ec35558))
* **docs:** Reorder import statements in README for clarity ([a4ed852](https://github.com/cjnoname/drizzle-sybase/commit/a4ed8526ad7e722cdb02cfee30bf57c1f8dd814b))

## [2.0.1](https://github.com/cjnoname/drizzle-sybase/compare/v2.0.0...v2.0.1) (2026-09-30)


### Bug Fixes

* **ci:** Poll per-version npm endpoint to verify publish instead of cached npm view ([0f7547d](https://github.com/cjnoname/drizzle-sybase/commit/0f7547dd1571ef5428700708a423baf8cc5b58c0))

## [2.0.0](https://github.com/cjnoname/drizzle-sybase/compare/v1.3.0...v2.0.0) (2026-08-22)


### ⚠ BREAKING CHANGES

* `SybaseInsertResult.insertId` is `undefined` when the identity value is too wide for a `number` to hold exactly, where it previously returned a rounded one. Read `insertIdText` for the exact digits.
* `bigint` columns are returned as `BigInt` instead of `number`. JSON.stringify throws on BigInt and mixing one into number arithmetic throws, and nothing in the type system catches it, so call sites that read bigint columns need updating. README gives the JSON replacer to use.

### Features

* Preserve exact numerics and decode temporal columns losslessly ([b478d1b](https://github.com/cjnoname/drizzle-sybase/commit/b478d1b5e7543f244de3cdc8e0527e025e3cde39))


### Bug Fixes

* **build:** Type-check tests in the pre-commit hook again ([0eaea40](https://github.com/cjnoname/drizzle-sybase/commit/0eaea40f3428ebe4fe73f0a93bd232000da9a3ff))
* Stop rounding wide identity values and keep tests out of the package ([91988f5](https://github.com/cjnoname/drizzle-sybase/commit/91988f5e165c1b06ea40a5d102eed49e01b6835d))


### Code Refactoring

* Remove duplicated definitions that had to be kept in sync by hand ([10656d9](https://github.com/cjnoname/drizzle-sybase/commit/10656d9514fd0a633903bdf4f0d26c2b197f04d6))


### Performance Improvements

* **datetime:** Streamline timezone component extraction ([4460664](https://github.com/cjnoname/drizzle-sybase/commit/4460664cd088af96fdde3951c676407bdeed11de))

## [1.3.0](https://github.com/cjnoname/drizzle-sybase/compare/v1.2.0...v1.3.0) (2026-07-01)


### Features

* Add AGENTS.md and LICENSE file; update README.md with license badge ([1fcccda](https://github.com/cjnoname/drizzle-sybase/commit/1fcccdaf7b3e9891f2f9301166690f0f70e3e896))
* Add FUNDING.yml to enable sponsorship options ([c5ccc23](https://github.com/cjnoname/drizzle-sybase/commit/c5ccc23c54b0dfe36bfb8d098392cb9df461ce8e))
* Add MSVC setup step for Windows builds and update CMake generator to Ninja ([b8980ce](https://github.com/cjnoname/drizzle-sybase/commit/b8980ce362ba56e79a5c4b06d9c31cf8bae85868))


### Bug Fixes

* Update typescript version to 7.0.1-rc in package.json and pnpm-lock.yaml ([b5c7ac5](https://github.com/cjnoname/drizzle-sybase/commit/b5c7ac5707d1c086f8958a103993b0ee1b8e9e55))

## [1.2.0](https://github.com/cjnoname/drizzle-sybase/compare/v1.1.0...v1.2.0) (2026-06-10)


### Features

* Add Sybase schema introspection (drizzle-sybase/introspect) ([f8e6bbc](https://github.com/cjnoname/drizzle-sybase/commit/f8e6bbcd3539781f83550d0aa839e5966bec95b6))


### Bug Fixes

* **ci:** Pass a module object with exports to process.dlopen in smoke test ([ee45c06](https://github.com/cjnoname/drizzle-sybase/commit/ee45c0650a9cbb71398e74ce7ccbbb301f90bfd9))
* **ci:** Strip Node 26 thin-LTO flags from Windows native build ([ee0aeb3](https://github.com/cjnoname/drizzle-sybase/commit/ee0aeb3d785abaab1744e0876d4b685450c730ea))

## [1.1.0](https://github.com/cjnoname/drizzle-sybase/compare/v1.0.2...v1.1.0) (2026-05-11)


### Features

* Add hard timeout support for queries and connection configuration options ([02d5ddb](https://github.com/cjnoname/drizzle-sybase/commit/02d5ddb30f096c8d50017ae30413dcb7dc439ae4))

## [1.0.2](https://github.com/cjnoname/drizzle-sybase/compare/v1.0.1...v1.0.2) (2026-05-09)


### Bug Fixes

* Add Docker build step for linux-arm64 platform in release workflow ([7e352f3](https://github.com/cjnoname/drizzle-sybase/commit/7e352f3c53f3f0db0e32249a41e67dbabf7c270a))

## [1.0.1](https://github.com/cjnoname/drizzle-sybase/compare/v1.0.0...v1.0.1) (2026-05-09)


### Bug Fixes

* Update canary publish command to skip git checks ([8c53650](https://github.com/cjnoname/drizzle-sybase/commit/8c5365037b64f3b945510956eb97e71543b6b07b))
* Update FreeTDS build configuration for improved compatibility and runtime settings ([79daa2b](https://github.com/cjnoname/drizzle-sybase/commit/79daa2b834206f3231245861e55ef9d54fe7e1b5))
* Update FreeTDS build process and improve error handling in native binding loading ([6f8c42d](https://github.com/cjnoname/drizzle-sybase/commit/6f8c42dca72ffbbe9d095c04e544a4981c1b9ceb))
* Update npm publish commands to use pnpm and adjust package manager version ([a31dd75](https://github.com/cjnoname/drizzle-sybase/commit/a31dd758c6d62ac2fbaf52f26e4a27d18fc1e5ea))
* Update release workflow to support Ubuntu 24.04 ARM architecture and remove Docker build steps for linux-arm64 ([89d3414](https://github.com/cjnoname/drizzle-sybase/commit/89d341444eee481e4cd567013e63c8c3f08c4a43))

## [1.0.0](https://github.com/cjnoname/drizzle-sybase/compare/v0.3.1...v1.0.0) (2026-05-08)


### ⚠ BREAKING CHANGES

* remove min pool size option, simplify pool to max-only sizing
* minimum Node.js version raised to 24

### Features

* Colocate tests with source, upgrade CI toolchain ([0dadd00](https://github.com/cjnoname/drizzle-sybase/commit/0dadd001683390047ac47c331b41e998878c90e9))


### Bug Fixes

* Update npm publish commands and remove unnecessary permissions ([5366c5e](https://github.com/cjnoname/drizzle-sybase/commit/5366c5e32ec47e029103505bab61fe5add1c4b5b))


### Code Refactoring

* Remove min pool size option, simplify pool to max-only sizing ([9fd542b](https://github.com/cjnoname/drizzle-sybase/commit/9fd542bc03e69259d507e02ba6cbfa33f2271244))

## [0.3.1](https://github.com/cjnoname/drizzle-sybase/compare/v0.3.0...v0.3.1) (2026-05-08)


### Code Refactoring

* Replace mssqlTable with lightweight sybaseTable implementation and update column type helpers ([3a4e6f1](https://github.com/cjnoname/drizzle-sybase/commit/3a4e6f1284f13df75b91397fab32ba092ccaf6a3))

## [0.3.0](https://github.com/cjnoname/drizzle-sybase/compare/v0.2.0...v0.3.0) (2026-05-08)


### Features

* Initial release ([1cc0fe5](https://github.com/cjnoname/drizzle-sybase/commit/1cc0fe51da58aec2c7e225864c3fca765b310f49))

## [0.2.0] - Unreleased

### Added

- **Error hierarchy**: Fine-grained error classes (`SybaseConnectionError`, `SybaseQueryError`, `SybaseTimeoutError`, `SybasePoolError`) extending base `SybaseError`
- **Transaction isolation levels**: Support `read_uncommitted`, `read_committed`, `repeatable_read`, `serializable` via `transaction()` options
- **Connection pool metrics**: Observable `pool.metrics` with connection counts, query stats, average duration, and acquire timeouts
- **Graceful drain/shutdown**: `pool.drain()` / `db.drain()` to finish in-flight operations before closing
- **Query logging**: `logger` option with `SybaseLogger` interface for query observability (SQL, duration, errors)
- **Pool state accessors**: `isDraining`, `isClosed` properties on pool
- **Comprehensive unit tests**: Query builder SQL generation, error hierarchy, pool state management (67+ new test cases)
- **Code quality tooling**: oxlint + oxfmt configuration (replaces ESLint/Prettier)
- **VSCode integration**: `.vscode/settings.json` and `extensions.json` for oxc extension
- **`npm run check`**: Combined lint + type check script
- **`npm run lint` / `npm run lint:fix`**: oxlint scripts
- **`npm run format`**: oxfmt formatting script

### Improved

- **`escapeString`**: Now strips null bytes (`\0`) that cause db-lib truncation
- **`serializeValue`**: Handles `NaN`/`Infinity` (throws), invalid `Date` (throws), `Buffer` (hex literal), `bigint`
- **OFFSET implementation**: Passes `maxRows` hint to native layer to reduce memory allocation
- **Connection errors**: Now include host/port context for easier debugging
- **Query errors**: Include truncated SQL for debugging without leaking full queries

### Changed

- `SybaseError` moved to dedicated `src/errors.ts` module (re-exported from index for backward compatibility)
- Pool now uses `SybasePoolError` for pool-specific errors and `SybaseTimeoutError` for acquire timeouts
- `transaction()` now accepts optional `SybaseTransactionOptions` parameter

## [0.1.0] - 2024-12-01

### Added

- Initial release
- Native FreeTDS db-lib bindings via N-API (C addon)
- Connection pooling with health checks
- Drizzle-compatible query builders (select/insert/update/delete)
- Real database transactions (BEGIN/COMMIT/ROLLBACK)
- Type-aware result mapping (int → number, bit → boolean, money → string)
- Cross-platform prebuilt binaries (linux-x64, linux-arm64, darwin-arm64, darwin-x64, win32-x64)
- Sybase ASE SQL dialect with SET ROWCOUNT pagination
- CTE (WITH clause) support
- Zod schema generation re-export
