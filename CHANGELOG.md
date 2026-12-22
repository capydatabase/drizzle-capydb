# Changelog

All notable changes to `@capydb/drizzle` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Removed

- Automated test suite, test tooling and CI test jobs.

### Changed

- Dev tooling: `drizzle-orm` dev dependency 1.0.0-rc.6 (the peer range still accepts
  1.0.0-rc.5+), vitest 5.1.1, `typescript@next` 7.1.0-dev.20261120.1, pnpm 12.22.0; `engines.node`
  is `>=24.22.3`. No runtime change.
- Dev tooling: lefthook 2.3, oxfmt 0.84, oxlint 1.99, tsdown 0.23.11, postgres 4.3.0, pnpm 12.30.1; `engines.node` is `>=24.24.0`. Peer ranges are unchanged. No runtime change.

## [1.11.2] - 2026-11-17

### Changed

- Dev tooling: oxlint 1.94, oxfmt 0.79, `typescript@next` 7.1.0-dev.20261117.1, pnpm 12.21.0. No
  runtime change.

## [1.11.1] - 2026-11-12

### Fixed

- `callFunction` hands `json`/`jsonb` parameters the object or array itself. It JSON-encoded plain
  objects first, which postgres.js 3 needed; postgres.js 4 (the peer since 1.10.0) learns each
  parameter's type from the server and encodes json/jsonb values itself, so the function received
  a JSON *string* (`jsonb_typeof` = `string`) and a jsonb output column echoing it came back as a
  string. Values now go to postgres.js unchanged; JSON arrays can be passed directly too. Pass
  values, not `JSON.stringify(value)`: a string sent to a jsonb parameter is a JSON string.

### Changed

- `retryOnPause` docs (JSDoc and README) name the commit-in-doubt case: a transaction whose
  connection dies after the server committed but before the reply arrived is re-run in full, so a
  writing transaction is only safe to wrap when running it twice equals running it once. The docs
  said re-running a cut-off transaction was always safe.
- The scale-to-zero docs describe postgres.js 4: a pause fails one statement with `57P01` and the
  next one reconnects (postgres.js 3 failed two, `CONNECTION_CLOSED` then `57P01`). The live tests
  assert that sequence; `retryOnPause` keeps its 3-attempt default. CI had been red since the
  postgres.js 4 dev bump on 2026-11-08 because the tests still encoded the 3.4.9 sequence.
- Dev tooling: drizzle-orm 1.0.0-rc.5 (the tagged rc.5 release instead of the `rc5` branch build), postgres 4.1.1, oxlint 1.93, oxfmt 0.78, pnpm 12.20.0. No runtime change.

## [1.11.0] - 2026-11-08

_Nothing yet._

## [1.10.0] - 2026-11-08

### Changed

- Peer dependency `postgres` now requires `>=4` (was `>=3.4.9`); postgres.js 3 is no longer tested.

### Added

- `describeQueryError(error)` reads a failed query through drizzle's `DrizzleQueryError`
  (`Failed query: <sql>` with the reason only on `.cause`) and the driver error underneath it:
  the SQLSTATE, its class name (PostgreSQL Appendix A), whether it is retryable, the message
  with DETAIL/HINT/CONTEXT, the first 200 characters of the SQL, and the parameter Postgres
  named in its CONTEXT resolved to its value. On 2026-11-08 an ingest retried a deterministic
  `22008` (one day-00 date in a 2,256-parameter batch) five times because its own log showed only
  the SQL.
- `formatQueryError(error)` prints that on one line for catch blocks.
- `isTransientQueryError(error)`: true for pause/resume conditions (`isCellWakingError`), every
  connection error (class 08), `40001`, `40P01`, `53300`, `57P01`, `57P02` and `57P03`; false for
  data (22), constraint (23) and syntax (42) errors and a cancelled statement (57014). Kept in
  lockstep with the control plane's `retryable` verdict on the recent-errors endpoint.
- `batchClientOptions({ applicationName, statementTimeoutMs?, max? })`: postgres-js options for a
  long bulk/ingest session on the direct endpoint - `max` 3, `idle_timeout` 60, `application_name`
  and an optional `statement_timeout` startup parameter. Three ingest processes with the driver's
  default pool of 10 had reached 41 of a 60-connection plan.
- README section "Bulk ingest and error handling".

### Changed

- Dev tooling: oxlint 1.92.0, oxfmt 0.77.0, tsdown 0.23.7, vitest 5.1.0, lefthook 2.2.2,
  commitlint 21.2.4, `@types/node` 26.6.6, `typescript@next` 7.1.0-dev.20261022.1 and the
  `postgres` dev dependency on 4.1.0 (the peer range still accepts 3.4.9+);
  `packageManager` is `pnpm@11.28.11` and `engines.node` is `>=24.22.2`. No runtime change.

## [1.9.0] - 2026-09-30

### Changed

- **`search_path` is allowed in `connection` options on the pooled endpoint.** CapyDB's poolers
  run PgBouncer 1.26, which tracks `search_path` and applies the value a client sends at startup
  to each server connection it borrows (verified on Postgres 17 and 18 cells, with no carry-over
  to the next client). `assertPooledStartupParameters` - and so `createDb` against a `:6432` URL -
  no longer throws for it. Other unsupported parameters (e.g. `default_transaction_read_only`)
  still throw, and the timeout family still warns that it is not applied.
- Dev tooling: vitest 5.0.3 (was 5.0.2), lefthook 2.1.15 (was 2.1.14) and `typescript@next`
  7.1.0-dev.20260930.4 (was 7.1.0-dev.20260929.1). No runtime change.

## [1.8.0] - 2026-09-29

### Added

- **`retryOnPause(operation, options?)`** - re-runs idempotent work when a scale-to-zero pause
  cut it off. A connection that was open when the cell paused fails twice before postgres-js
  replaces it: the statement in flight with `CONNECTION_CLOSED`, then the next one with the
  server's `57P01`. The default budget (3 attempts, 100 ms backoff doubling to 2 s) covers both;
  any other error is rethrown untouched on the first attempt. Wrap a read or a whole transaction
  (one cut off by the pause was rolled back, so re-running it is safe), never a single write
  outside a transaction.
- **`CellPausedError`** - thrown by `retryOnPause` and `waitForWake` when the attempt budget runs
  out, with `attempts` and the last pause error as `cause`.
- **`callFunction(db | tx, name, args?, { schema? }?)`** - calls a Postgres function with named
  arguments (`select * from fn(a => $1, b => $2)`) and returns its rows typed as `TRow[]`. Names
  are quoted identifiers and values are bound parameters. Plain objects are JSON-encoded for
  `json`/`jsonb` parameters and arrays are sent as Postgres arrays. `undefined` leaves an argument
  out so its `DEFAULT` applies, where the myroomiev3 helper this replaces sent NULL: a missing
  argument without a default now fails loudly instead of silently becoming NULL.
- `LICENSE` with the MIT license text (the package was already declared MIT); it now ships in the
  npm tarball.

### Fixed

- **`isCellWakingError` did not recognise the error a mid-session pause actually produces.** A
  statement in flight when the cell pauses fails with postgres-js's `CONNECTION_CLOSED`, not
  `57P01` - the `57P01` reaches the statement after it. `CONNECTION_CLOSED` is now transient, so
  `waitForWake` retries it too. Found by reproducing the pause against a real Postgres.

### Changed

- `waitForWake` throws `CellPausedError` instead of a plain `Error` when the cell never answers.
  It is still an `Error`, and the message still says "the cell did not become ready after N
  attempts".
- Tests against a real Postgres (`test/live.test.ts`, skipped unless
  `CAPYDB_DRIZZLE_TEST_DATABASE_URL` is set; CI runs them against a `postgres:18` service). They
  reproduce a pause with `pg_terminate_backend`, pin the failure sequence `retryOnPause` is built
  on, and exercise `callFunction` against real functions.
- Tests: the `createDb`/`createDirectDb` tests clear the four connection-string variables before
  each case, so an exported `DATABASE_URL` or `CAPYDB_DATABASE_URL` in the developer's shell no
  longer fails them. No change to the published package.
- CI checks formatting: `pnpm format:check` (`oxfmt --check`) runs next to lint. No change to the
  published package.

## [1.7.0] - 2026-09-29

Tagged `@capydb/drizzle@1.7.0`; every other release uses the `vX.Y.Z` form.

### Changed

- No change to the published package: development tooling only (`oxlint` 1.86, `oxfmt` 0.71,
  `vitest` 5.0.2, `@types/node` 26.6.3, the TypeScript nightly), and `packageManager` pinned to
  `pnpm@11.28.2` (was `pnpm@12.5.1`).

## [1.6.5] - 2026-09-26

### Fixed

- The npm `repository` link pointed at a repository that does not exist; it now points at this one.

### Changed

- `packageManager` is `pnpm@11.28.2` (was `pnpm@11.28.2`), matching the other CapyDB JS repos; the
  lockfile records the same pnpm version.

## [1.6.4] - 2026-09-10

### Fixed

- **`pnpm build` failed on every second run.** `tsdown`'s `clean: true` deletes `dist` while tsc's
  `.tsbuildinfo` still claimed the declarations were current, so emit was skipped and the build died
  on `cp dist/index.d.ts`. `tsconfig.build.json` now sets `incremental: false` — the declaration
  build is fast and the cache was actively harmful, because it tracks outputs another tool deletes.
  `*.tsbuildinfo` is also gitignored now (it is still tracked in git and needs untracking once).

### Added

- **`timestamps: "iso"` on `createDb` / `createDirectDb`, plus an `isoTimestamp()` column type.**
  Two separate defects, both Safari-visible (`new Date('2026-09-10 10:49:14+00')` is `Invalid Date`
  there). drizzle replaces the postgres-js driver's type parsers while constructing the database, so
  parsers installed beforehand are silently discarded and `timestamptz` arrives as Postgres text —
  the option installs them afterwards. Relational queries (`with: { ... }`) are a second path
  entirely: they nest rows through `row_to_json` and cast string-mode timestamps `::text` first,
  never reaching the driver parsers, so those columns need `isoTimestamp()`, which carries both
  `fromDriver` and `fromJson`. `toIsoTimestamp` and `installTimestampParsers` are exported for
  hand-rolled clients.
- **`NestedDbTransactionError`** — opening a claims block inside another one now throws instead of
  deadlocking. With `max: 1` (the serverless default behind the pooler) the outer transaction holds
  the only connection while the inner block waits for one, forever; a larger local pool hides it, so
  the bug ships. Guarded with `AsyncLocalStorage`, so it is per-request rather than global.
- **`AbortedDbTransactionError`** — a caught statement error leaves the transaction in SQLSTATE
  `25P02`, and Postgres then refuses everything after it, surfacing at whatever ran next and
  pointing at the wrong line. The block now translates that into a named error carrying the
  savepoint guidance.

All three come from the myroomiev3 migration, where each cost a debugging round.

## [1.6.3] - 2026-09-07

### Fixed
- Repository URLs in the package metadata and changelog now point to the `capydatabase` organization, so links from the npm listing resolve correctly ([82692b3](https://github.com/capydatabase/drizzle-capydb/commit/82692b3))

## [1.6.1] - 2026-09-02

### Dependencies

- **deps:** bump @types/node, oxfmt, and oxlint ([9eef9ed](https://github.com/capydatabase/drizzle-capydb/commit/9eef9ed))

### Miscellaneous Chores

- bump dev tooling (@types/node, lefthook) ([2a7fff0](https://github.com/capydatabase/drizzle-capydb/commit/2a7fff0))
- update pnpm to version 12.0.0 in package.json and pnpm-lock.yaml ([bb64a3b](https://github.com/capydatabase/drizzle-capydb/commit/bb64a3b))
- update pnpm workspace configuration and improve TypeScript settings ([8290373](https://github.com/capydatabase/drizzle-capydb/commit/8290373))

## [1.6.0] - 2026-08-18

### Added

- `createDb` and `createDirectDb` factories for pooled and direct CapyDB connections, with pooler-safe defaults (`prepare: false` on the pooled `:6432` endpoint), plus connection string resolution from environment variables or explicit options via `resolveConnectionString`, `isPooledUrl`, and `resolveClientOptions` ([01d230d](https://github.com/capydatabase/drizzle-capydb/commit/01d230d))
- Startup parameter validation for pooled connections: `assertPooledStartupParameters` checks postgres-js `connection` options against the pooled endpoint's rules — tracked parameters pass through, ignored ones warn, and unsupported ones (e.g. `search_path`) throw at startup instead of failing on every connection; `resolveClientOptions` runs this check automatically when targeting a pooled connection ([8b0014e](https://github.com/capydatabase/drizzle-capydb/commit/8b0014e))
- `waitForWake` and `isCellWakingError` for handling scale-to-zero: detect transient pause/resume errors and block with exponential backoff until the database cell is ready ([9cde845](https://github.com/capydatabase/drizzle-capydb/commit/9cde845))
- `stripLibpqTLSParams` to remove libpq-only TLS query parameters (e.g. `sslrootcert`, `sslcert`) from connection strings that postgres-js would otherwise forward as unsupported wire parameters ([9cde845](https://github.com/capydatabase/drizzle-capydb/commit/9cde845))
- Row-level security context helpers: `withAuthContext` runs queries in a transaction with transaction-local `app.user_id`/`app.role`/`app.email`/`app.claims` settings (plus custom GUCs), and `withSupabaseJwtClaims` sets verified claims as `request.jwt.claims` for Supabase-compat databases; includes the `AuthContext` interface and `AuthContextTransaction` type ([5dfced0](https://github.com/capydatabase/drizzle-capydb/commit/5dfced0))
### Changed

- `createDirectDb` now rejects pooled connection strings, enforcing a direct connection for migrations ([1aab8e9](https://github.com/capydatabase/drizzle-capydb/commit/1aab8e9))
- Connection string handling sanitizes libpq-only TLS parameters automatically for postgres-js compatibility ([9cde845](https://github.com/capydatabase/drizzle-capydb/commit/9cde845))

## [1.4.0] - 2026-08-03

### Added

- `withAuthContext(db, context, callback)` - runs queries under a row-level-security context: opens a transaction, applies `app.user_id`/`app.role`/`app.email`/`app.claims` (plus custom GUCs via `set`) with `set_config(..., true)`, and hands the callback the transaction. Transaction-local is the only pooler-safe shape - a session-level `SET` through transaction-mode PgBouncer would leak one user's identity into another request's connection.
- `withSupabaseJwtClaims(db, claims, callback)` - the same, for databases converted with `capydb migrate rls --mode supabase-compat`: sets the verified claims object as `request.jwt.claims` for the `auth.*` shim.
- `AuthContext` interface and `AuthContextTransaction<TRelations>` type.

## [1.2.0] - 2026-07-28

### Added

- `waitForWake(client, options?)` - blocks until the database cell is ready, retrying transient pause/resume errors with exponential backoff.
- `isCellWakingError(error)` - identifies transient cell wake (pause/resume) errors that are safe to retry.
- `stripLibpqTLSParams(connectionString)` - strips libpq-only TLS query parameters (e.g. `sslrootcert`, `sslcert`) that postgres-js would otherwise forward as wire startup parameters, keeping only parameters postgres-js understands.
- `WaitForWakeOptions` interface for configuring `waitForWake` retry behavior.

### Changed

- Connection string handling now sanitizes libpq-only TLS parameters automatically, ensuring compatibility with postgres-js.

## [1.1.0] - 2026-07-22

### Added

- `assertPooledStartupParameters(connection)` - validates postgres-js `connection` options against the pooled (:6432) endpoint's startup-parameter rules: tracked parameters pass through, ignored parameters (`statement_timeout` and friends) emit a warning because the pooler accepts-and-ignores them, and unsupported parameters (e.g. `search_path`) throw so a misconfigured deploy fails loudly at startup instead of with `unsupported startup parameter` (08P01) on every connection.
- `resolveClientOptions` now asserts startup parameters when targeting a pooled connection.

## [1.0.0] - 2026-07-17

### Added

- Initial release: `createDb`/`createDirectDb` factories with pooler-safe transaction-mode defaults (`prepare: false` on :6432), `resolveConnectionString`, `isPooledUrl`, and `resolveClientOptions`.
- `createDirectDb` enforces a direct (non-pooled) connection for migrations.

[Unreleased]: https://github.com/capydatabase/drizzle-capydb/compare/v1.11.2...HEAD
[1.11.2]: https://github.com/capydatabase/drizzle-capydb/compare/v1.11.1...v1.11.2
[1.11.1]: https://github.com/capydatabase/drizzle-capydb/compare/v1.11.0...v1.11.1
[1.11.0]: https://github.com/capydatabase/drizzle-capydb/compare/v1.10.0...v1.11.0
[1.10.0]: https://github.com/capydatabase/drizzle-capydb/compare/v1.9.0...v1.10.0
[1.9.0]: https://github.com/capydatabase/drizzle-capydb/compare/v1.8.0...v1.9.0
[1.8.0]: https://github.com/capydatabase/drizzle-capydb/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/capydatabase/drizzle-capydb/compare/v1.6.5...v1.7.0
[1.6.5]: https://github.com/capydatabase/drizzle-capydb/compare/v1.6.4...v1.6.5
[1.6.4]: https://github.com/capydatabase/drizzle-capydb/compare/v1.6.3...v1.6.4
[1.6.3]: https://github.com/capydatabase/drizzle-capydb/compare/v1.6.1...v1.6.3
[1.6.1]: https://github.com/capydatabase/drizzle-capydb/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/capydatabase/drizzle-capydb/compare/v1.4.0...v1.6.0
[1.4.0]: https://github.com/capydatabase/drizzle-capydb/compare/v1.2.0...v1.4.0
[1.2.0]: https://github.com/capydatabase/drizzle-capydb/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/capydatabase/drizzle-capydb/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/capydatabase/drizzle-capydb/releases/tag/v1.0.0
