# I153 — RealWorld revalidation against official Protos 0.4.252 Native

Date: 2026-11-29. Non-normative post-closure application compatibility evidence.

## Exact identities

- Owning issue: [I153 #1068](https://github.com/guillermomolina/protos/issues/1068), closed completed with the [owner-directed official-Hurl exception](I153_OWNER_DIRECTED_IMPLEMENTATION_CLOSURE_OFFICIAL_HURL_EXCEPTION_2026_11_23.md). That disposition is unchanged.
- Design authority: [D255-SQL1 #1107](https://github.com/guillermomolina/protos/issues/1107); SQLite sole persistent authority, one RootActor-owned Connection. Related library work: [LIB031 #1120](https://github.com/guillermomolina/protos/issues/1120).
- Application baseline: [9ee38c0930c912cd6ceef598231dc77e28ae7df0](https://github.com/guillermomolina/protos-realworld-example-app/commit/9ee38c0930c912cd6ceef598231dc77e28ae7df0), clean at start.
- Published follow-up: [af3a646ae0c74ab51a45368ca72720fac194941b](https://github.com/guillermomolina/protos-realworld-example-app/commit/af3a646ae0c74ab51a45368ca72720fac194941b), direct child and verified main HEAD. Four modified paths, 68 insertions, 60 deletions: Makefile, README.md, TODO.md, src/tests/test-sqlite-processes.sh. No .protos, Java or Hurl patch changes.
- Runtime: [official Protos v0.4.252 prerelease](https://github.com/guillermomolina/protos/releases/tag/v0.4.252), source 328ca5a3ecde93ad61ed688ad6fa2790995a1ea7; Native Linux x86_64 archive SHA-256 499b8f1f3304db6e38fdf5f14183f1ddd87e05926ff852a755d36cbe2e81919f. Maintainer downloaded, checksum-verified and extracted the archive into a fresh temporary directory. Version output: Protos 0.4.252. Linux x86_64, glibc 2.44, system libsqlite3.so.0 at /usr/lib/libsqlite3.so.0. PROTOS_ARGS empty; explicit SQLite authorization; no JVM or external FFM provider JAR used.
- External suite: [realworld-apps/realworld@4248dbe042138a357578c15a655a38c12abba353](https://github.com/realworld-apps/realworld/tree/4248dbe042138a357578c15a655a38c12abba353), Hurl 8.1.0. Controller asserted exact revision and clean checkout before both runs and unchanged status afterwards.

## Maintainer-executed results

| Gate | Result |
| --- | --- |
| make test | 12 reported in-memory groups PASS |
| make test-sqlite | Persistence and security PASS before and after script correction |
| make test-sqlite-restart | PASS twice before correction and once afterwards: init, verify, revocation, SIGKILL before and after confirmed commit, recovered state, HTTP data and revocation across restart |
| make test-sqlite-failures | PASS twice before correction and once afterwards: lock contention, future version, incompatible schema, foreign content preserved, absent database not created, missing SQLite authorization, corrupt database unchanged |
| External provider removal | SQLITE_EXTERNAL_PROVIDER_NEGATIVE=NOT_APPLICABLE_INTEGRATED, not JVM PASS |
| make test-http-lifecycle | Concurrent Workers, HTTP envelope, limit, drain and abort PASS |
| make test-http | REALWORLD_NATIVE_HTTP=PASS against fresh SQLite server; readiness and graceful shutdown PASS |
| Hurl official unmodified | 12/13 files, 157 requests executed, one failed file, 9020 ms reported; Hurl status 4, make status 2 |
| Hurl adjusted | 13/13 files, 157 requests executed, zero failed files, 9416 ms reported; make status 0 |
| Upstream suite integrity | OFFICIAL_SPEC_UNMODIFIED: PASS; separate disposable databases and keys; both servers graceful shutdown PASS |
| Post-edit CLI contract | bash -n PASS; valid grants in SQLITE_ARGS and PROTOS_ARGS accepted (2/2); invalid single-argument grant rejected by both Makefile and direct process runner in both variables (4/4) |
| Publication | Working-tree and staged diff whitespace checks PASS; synchronized 0 0 before commit; push and clean status reported; exact remote revision verified |

The original single-argument grant spelling --allow-library=sqlite3=libsqlite3.so.0 failed with unknown option and CLI status 2. The documented CLI and ProtosCli.java in the selected release and main accept the two-argument form --allow-library sqlite3=libsqlite3.so.0. The companion scripts and documentation were aligned to that contract; no core CLI or application changes and no translation layer. Existing explicit authorization semantics remain intact.

The Hurl discrepancy is reproducible at the pinned upstream errors_auth.hurl:274: a second password update reuses the revoked JWT from before the first successful password change. The official assertion expects HTTP 200; the application returns HTTP 401 with token invalid. The existing adjusted-suite patch captures the newly returned token, in a disposable copy with --fuzz=0. No upstream change or weakening of token revocation occurred. No tokens or signing keys are retained in this evidence.

## Scope and remaining work

The validation resolves the earlier missing exact upstream suite identity and verifies the published Native runtime against the unchanged application source. The README/TODO retain the initial two pre-edit multiprocess runs; the third post-edit run is recorded here. Application and Hurl tests ran on the clean starting revision; affected SQLite and CLI gates were rerun after editing and before commit. No fresh-clone full rerun after publication is claimed. No JVM external-provider compatibility or missing-provider negative execution, full unmodified official Hurl conformance, production readiness, frontend integration or upstream catalog acceptance is claimed. No new issue or normative decision is allocated; preserve historical records and existing completed issue states.

All execution evidence is maintainer-supplied; the coordinating agent independently inspected the published GitHub commit and exact changed files, not executed application tests.
