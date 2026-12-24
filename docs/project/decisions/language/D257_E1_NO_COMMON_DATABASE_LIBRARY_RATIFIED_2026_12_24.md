# D257-E1 — No common database or persistence library for now

Owner-selected and ratified design, 2026-12-24. Durable non-normative decision record.

- Owning decision: [D257 #1121](https://github.com/protoslang/protos/issues/1121).
- Inspected Protos revision: [`41df7f9f`](https://github.com/protoslang/protos/commit/41df7f9f36512baba61560accdb99be9ffadd30b).
- Inspected RealWorld revision: [`f772eb05`](https://github.com/protoslang/protos-realworld-example-app/commit/f772eb05a74eed9d4bc7f836dacdd1507c15f314).

## Approval

After reviewing the comparison in the active interaction, the project owner was asked to approve D257-E1 with the four points below. The owner answered "ok lo apruebo". This is agent-recorded approval provenance, [also recorded on the Issue](https://github.com/protoslang/protos/issues/1121#issuecomment-8022923121), not an owner-authored comment.

## Selected contract

1. Do not create `std:db`, `std:storage` or a common database protocol now.
2. Treat relational database access and general durable storage as separate families.
3. Each backend has its own module, with its own authority, errors and transactions.
4. Reopen only when a second usable backend exists **and** two independent clients share code that works on both without per-engine branches.

Nothing changes in `spec/`, `protos/lib/`, providers or applications. No implementation work follows from this decision.

## Why

**Demand.** The search found one backend, `std:sqlite`, and one real client, RealWorld. It found no issue or code for a second backend in the organization.

**The engines do not share a contract:**

| Aspect | SQLite in Protos | Other engines |
| --- | --- | --- |
| Execution | Synchronous, RootActor-only | Network operations that may wait return `Future` |
| Failed `COMMIT` | An error; the transaction may stay active | PostgreSQL answers an aborted transaction's `COMMIT` with [a `ROLLBACK` tag](https://www.postgresql.org/docs/current/sql-commit.html), not an error |
| DDL | Transactional | [Implicit commit](https://dev.mysql.com/doc/refman/8.4/en/implicit-commit.html) in MySQL |
| Parameters | `?1` | [`$1`](https://raw.githubusercontent.com/lib/pq/master/doc.go) in PostgreSQL |
| Generated ids | `last_insert_rowid()` | [`RETURNING`](https://pkg.go.dev/github.com/lib/pq) in PostgreSQL |
| Types | [Five storage classes](https://www.sqlite.org/datatype3.html) | Boolean, numeric and date types |
| Authority | Host-authorized native alias, operating-system paths | `Network`, TLS trust and credentials |

**Decisive counterexample.** RealWorld requires that a transaction body never waits on a `Future`. On a network backend every query can suspend, so other work in the same Actor could use the connection in the middle of the transaction. The same body would be correct on SQLite and wrong on PostgreSQL.

A synchronous `libpq` binding through FFI would avoid that mismatch, but it would block the RootActor for every network round trip.

## Alternatives

| Candidate | Indicative total (of 60) | Outcome |
| --- | ---: | --- |
| A: status quo | 55 | Kept in practice; E adds the reopening criterion |
| B: minimal optional relational protocol | 34 | Rejected now: no second backend to validate it |
| C: `std:db` facade | 25 | Rejected now: hides engine differences and contradicts D256 |
| D: general storage protocol | 23 | Rejected now: a different family with no client |
| **E: defer, with an explicit criterion** | **58** | **Selected** |

Scores are judgments on the twelve `DESIGN.md` dimensions, not measurements. Confidence was high for A and E, medium for B and C, and low for D. The dimension-level scores were presented to the owner before approval.

## Precedents

- [Go `database/sql`](https://pkg.go.dev/database/sql) documents that not every driver supports `LastInsertId` or `RowsAffected`.
- [Python DB-API](https://peps.python.org/249) allows several parameter styles, and [`sqlite3`](https://docs.python.org/3/library/sqlite3.html) carries legacy transaction modes.
- [R2DBC](https://r2dbc.io/spec/1.0.0.RELEASE/spec/html/) is a separate non-blocking interface because JDBC blocks.
- [Microsoft.Data.Sqlite](https://learn.microsoft.com/en-us/dotnet/standard/data/sqlite/async) runs the asynchronous ADO.NET methods synchronously.
- [SQLx `Any`](https://docs.rs/sqlx/0.8.2/sqlx/any/index.html) selects a driver at run time and [rejects SQLite types it cannot map](https://docs.rs/sqlx-sqlite/0.8.6/src/sqlx_sqlite/any.rs.html).
- [Ecto SQLite3](https://hexdocs.pm/ecto_sqlite3/Ecto.Adapters.SQLite3.html) keeps engine-specific limits on constraints and concurrency.
- [Node `node:sqlite`](https://nodejs.org/api/sqlite.html) is an engine-specific API without a common layer.

## Cost of deferral

A common library can be added later as a module above the backends, without changing Core, FFI or `std:sqlite`. Applications that adopt it would rewrite their private repositories and their SQL.

**Strongest argument against:** without an early convention, backend modules may choose needlessly different names. New modules should use `std:sqlite` as a style reference, without promising a shared protocol.

**Regret scenario:** several backends appear with incompatible wrappers. The way out is to extract what their real clients share, which is the reopening criterion.

## GITHUB021 invariant and delta audit

| Invariant or earlier decision | Result |
| --- | --- |
| D256-C1/C1R: SQLite-specific, no JDBC, `std:db` or mandatory ORM | Preserved |
| D255-SQL1: SQLite is RealWorld's only authority, with private repositories | Preserved |
| D259: explicit native library authorization | Preserved |
| Actor-local, non-transferable live resources; no hidden suspension | Preserved |

No invariant was reopened.

## Limits of the evidence

- `SQLITE.md` was read in full. `FFI.md`, `IO_CORE.md`, `ERRORS.md`, `MODULES.md`, `ACTORS.md`, `FUTURES_AND_TASKS.md` and `FILESYSTEM.md` were read only in part, short of the whole-document reading `DESIGN.md` asks for. The owner was told this before approving.
- External precedents were consulted through search results, not by reading each document in full.
- No evidence was found for GraalPy, TruffleRuby or GraalJS. Sequel, ActiveRecord and rusqlite were not surveyed for this decision.
- Nothing was built, run or measured. Adapter overhead is unknown.

## Deferred

- A PostgreSQL or other second backend.
- Pooling, streamed rows, and Decimal, Boolean or date mapping.
- Optional SQLite helpers. RealWorld wrote its own statement cleanup and scoped transaction, which points to a SQLite helper rather than a cross-engine one, but one client is not enough to justify it.
