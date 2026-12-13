# I210 / D296-C1 — Standalone Filesystem publication assurance: integration and validation

Date: 2026-12-13. Historical, non-normative implementation evidence.

## Publication identity

- [I210 #1492](https://github.com/guillermomolina/protos/issues/1492) closed as completed on merge of [PR #1498](https://github.com/guillermomolina/protos/pull/1498) at 06:28:48 UTC.
- PROTOS_REVISION: [441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5](https://github.com/guillermomolina/protos/commit/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5), verified on main. Parent: `9fb0e76e0159e267b898bd48fbe063759bacbbaf`; PR head: `af1df5183c9e20b55f372376e500d2de941fa91e`.
- Authority: [D296 #1487](https://github.com/guillermomolina/protos/issues/1487), [exact owner-selected D296-C1 record](https://github.com/guillermomolina/protos-project-docs/blob/96ade8461298cc71e9dc585463df10cf6dfe027f/docs/project/decisions/language/D296_C1_STANDALONE_FILESYSTEM_PUBLICATION_ASSURANCE_SELECTED_2026_12_13.md).
- Development version remains `0.4.287-SNAPSHOT`; [implementation fragment](https://github.com/guillermomolina/protos/blob/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5/changelog/pending/I210-filesystem-publication-assurance.md) and [specification fragment](https://github.com/guillermomolina/protos/blob/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5/spec/changelog/pending/I210-filesystem-publication-assurance.md) published under release-cycle versioning.
- [CI run 49075729028](https://github.com/guillermomolina/protos/actions/runs/49075729028): 30/30 jobs successful; [protos-pr-exhaustive](https://github.com/guillermomolina/protos/actions/runs/49075729028/job/150962579883) successful. Tested merge commit `30baf06a9de56742228dc9815ab770c64ce3c283` and published commit have identical Git root tree `e096a3d4aaff0a29f484f6830941775c030e4df4`, independently read from GitHub.

## Delivered scope and invariants

- One valueless, once-only, default-off `--assure-filesystem-ordinary-access-profile` option, only with explicit directory grant and reinforced mode. The launcher selects the existing `FilesystemGrant.directoryWithOrdinaryAccessProfile(root)`; one production Java file changed. No new grant representation, provider, library operation, execution infrastructure or hot-path check.
- Assertion is a host responsibility for the exact grant, not discovery or certification. Ordinary POSIX access profile, absence of relevant ACL/default ACL/security metadata, stable access metadata and protected staging/parent bindings remain prerequisites. Entropy is separately granted; no ambient authority or implied provider selection.
- Portable default, migration notice, refusal on unavailable reinforced provider and unassured publication refusal preserved. Invalid/valued/duplicate/ineligible combinations fail as usage; pre-entry regions form a single option domain and post-entry tokens are data. Only the application receives the selected grant, not package planning or materialization.
- Existing I207 publication receipt, no-clobber creation, bounded expected-byte check before atomic replacement, commitment/cleanup reporting and failure/cancellation semantics unchanged. No CAS, rollback, automatic retry or crash-durable namespace guarantee. No editor application delivered here.
- SOURCE, evaluation, workspace run, debug and SOURCE/MODULE service publication tested as applicable. REPL grant admission and independent Entropy availability tested; successful asynchronous REPL publication is **not** claimed.

Pinned product sources: [launcher](https://github.com/guillermomolina/protos/blob/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5/src/main/java/com/guillermomolina/protos/cli/ProtosCli.java), [PROCESS_IO](https://github.com/guillermomolina/protos/blob/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5/spec/io/PROCESS_IO.md), [FILESYSTEM](https://github.com/guillermomolina/protos/blob/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5/spec/io/FILESYSTEM.md), [CLI guide](https://github.com/guillermomolina/protos/blob/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5/docs/guide/tools/cli.md), [I/O guide](https://github.com/guillermomolina/protos/blob/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5/docs/guide/library/io.md), [embedding guide](https://github.com/guillermomolina/protos/blob/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5/docs/guide/embedding/java.md), [Process I/O guide](https://github.com/guillermomolina/protos/blob/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5/docs/guide/11-process-io-filesystems-and-authority.md), [safe publication example](https://github.com/guillermomolina/protos/blob/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5/protos/examples/filesystem/safe-publication.protos), [temporary files tutorial](https://github.com/guillermomolina/protos/blob/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5/protos/tutorials/12-system-resources/12-temporary-files.protos), [CLI tests](https://github.com/guillermomolina/protos/blob/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5/src/test/java/com/guillermomolina/protos/cli/permissions/ProtosI210CliFilesystemAssuranceTest.java), [workspace tests](https://github.com/guillermomolina/protos/blob/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5/src/test/java/com/guillermomolina/protos/cli/ProtosWorkspaceRunCliTest.java), [debug tests](https://github.com/guillermomolina/protos/blob/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5/src/test/java/com/guillermomolina/protos/cli/ProtosLm009DPublicDebugCliTest.java), [Native harness](https://github.com/guillermomolina/protos/blob/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5/scripts/native-test.sh).

## Validation

Local results are maintainer-reported, not independently re-executed by the coordinator. Remote merge, source identity and CI were verified through GitHub.

| Gate | Result |
|---|---|
| I210 JVM R4 | 13/13, zero failures/errors/skips |
| JVM exhaustive focal R5 | 296/296, zero failures/errors/skips; exit 0 |
| Native production image | BUILD SUCCESS; exit 0 |
| Native regression suite R2 | PASS; exit 0; reinforced platform supported |
| Native Filesystem regression | PASS; zero failures; both workspace option-region cases and MODULE service succeeded |
| Native compilation | OPT_FAILED=0; FRAME_WITHOUT_BOXING_FAILURES=0; COMPILATION_FAILURES=0 |
| Final make check-all | Exit 0; 1,617/1,617 reported Protos conformance cases |
| Remote FULL PR CI | 30/30 successful jobs, exhaustive aggregate successful, identical tested/published tree |

Maintainer-local evidence in `target/i210-validation/`: `jvm-i210-r4.log`, `jvm-focal-r5.log`, `native-build.log`, `native-regressions-r2.log`, `check-all.log`. These logs are not attached repository artifacts. The initial JVM runs failed the asynchronous REPL test; R3 failed an inappropriate local-slot presence probe, corrected to use ordinary lexical lookup and specific SlotNotFound handling. Native R1 failed both workspace fixtures after reusing a SOURCE-style print call in MODULE; R2 used TextWriter with unchanged publication assertions. No additional production code was changed for the test corrections.

## Coordination and residual boundary

- I210 delivered, completed; no further review gate. D296 remains closed.
- [BUG057 #1496](https://github.com/guillermomolina/protos/issues/1496) independently tracks REPL Task progress and pending Future observation. Minimal reproduction did not use I210 grants. Subsequent [diagnostic evidence](https://github.com/guillermomolina/protos/issues/1496#issuecomment-7667549123) routes the unresolved design boundary to [D298 #1499](https://github.com/guillermomolina/protos/issues/1499). No fix or regression-introduction revision established; no new I210 dependency inferred.
- [TOOL019 #1465](https://github.com/guillermomolina/protos/issues/1465): I210 delivery prerequisite satisfied. [I211 #1493](https://github.com/guillermomolina/protos/issues/1493) remains the outstanding independent upstream delivery; do not start an alternate editor path. At readback TOOL019 native blocked-by contained closed D294, D296, D297 and I210; direct I211 edge was absent. BUG057 native blocked-by readback was empty despite its recorded D298 design gate. The connector does not expose native dependency mutations; no claim that prose establishes an edge. Live states and scheduling remain Issue-owned.
