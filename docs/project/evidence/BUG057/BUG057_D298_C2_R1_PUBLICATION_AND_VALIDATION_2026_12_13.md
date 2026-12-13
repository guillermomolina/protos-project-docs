# BUG057 / D298-C2-R1 — Persistent REPL Future progress and suspension

Date: 2026-12-13. Historical, non-normative implementation and closure evidence.

## Publication identity

- [BUG057 #1496](https://github.com/guillermomolina/protos/issues/1496), delivered by [PR #1504](https://github.com/guillermomolina/protos/pull/1504), merged 2026-12-13 10:25:29 UTC.
- PROTOS_REVISION: [a5e9e157f73d519949a0bbfe4d4f9139e90ce033](https://github.com/guillermomolina/protos/commit/a5e9e157f73d519949a0bbfe4d4f9139e90ce033), independently verified identical to main at closure inspection. PR head: `d370f296c1b82c4e00955a42c52e05bb454a7506`; base after rebase: `4895fea9d5c79114f4c595ff836b1f9db797d7d3` (I211).
- Authority: [D298 #1499](https://github.com/guillermomolina/protos/issues/1499) and the [ratified D298-C2-R1 record](https://github.com/guillermomolina/protos-project-docs/blob/a862ab13e23f6740cb8f5fb5ae2f01f7ca9d773b/docs/project/decisions/language/D298_C2_R1_PERSISTENT_REPL_ROOT_ACTOR_PROGRESS_AND_INPUT_AUTHORITY.md).
- [PR CI run 49096959324](https://github.com/guillermomolina/protos/actions/runs/49096959324): completed successfully; 30 returned job records all successful. The connector did not expose a separate aggregate check record or the tested root tree SHA; no independent tree-equality assertion is made.
- Development version remains 0.4.287-SNAPSHOT. [Implementation fragment](https://github.com/guillermomolina/protos/blob/a5e9e157f73d519949a0bbfe4d4f9139e90ce033/changelog/pending/BUG057.md) and [specification fragment](https://github.com/guillermomolina/protos/blob/a5e9e157f73d519949a0bbfe4d4f9139e90ce033/spec/changelog/pending/D298-C2-R1.md) are integrated. No release claimed.

## Delivered scope

- Q1: eligible Actor-local work in the existing root asynchronous scope progresses while the persistent CLI REPL awaits further command input. Returning a Future does not implicitly observe it.
- Q2: explicit pending Future observation suspends and resumes the same submitted unit via existing C-prime continuations, without an implicit Task or replay. Persistent lexical context, identity, Error recovery, output and serial Actor admission are preserved.
- R1: command input belongs exclusively to the persistent REPL editor. Guest `process.stdin()` and `process.stdinEncoding()` are unavailable; file and inline execution retain their existing stdin authority. Stdout, stderr and independent grants are unchanged.
- Termination invalidates suspended submitted units; root asynchronous scope cancellation and required cleanup retain their separate obligations. Task-free CLI print uses the canonical continuation observation and result projection.
- Standalone cooperative interruption (I211) remains independent. Standard embedding HOST-FUT-1 remains unchanged and is separately tracked by [D299 #1501](https://github.com/guillermomolina/protos/issues/1501).

Pinned normative and user-facing sources: [FUTURES_AND_TASKS](https://github.com/guillermomolina/protos/blob/a5e9e157f73d519949a0bbfe4d4f9139e90ce033/spec/concurrency/FUTURES_AND_TASKS.md), [ACTORS](https://github.com/guillermomolina/protos/blob/a5e9e157f73d519949a0bbfe4d4f9139e90ce033/spec/concurrency/ACTORS.md), [PROCESS_IO](https://github.com/guillermomolina/protos/blob/a5e9e157f73d519949a0bbfe4d4f9139e90ce033/spec/io/PROCESS_IO.md), [MODULES](https://github.com/guillermomolina/protos/blob/a5e9e157f73d519949a0bbfe4d4f9139e90ce033/spec/semantics/MODULES.md), [CLI guide](https://github.com/guillermomolina/protos/blob/a5e9e157f73d519949a0bbfe4d4f9139e90ce033/docs/guide/tools/cli.md), [structured concurrency guide](https://github.com/guillermomolina/protos/blob/a5e9e157f73d519949a0bbfe4d4f9139e90ce033/docs/guide/08-futures-and-structured-concurrency.md).

## Validation and integration history

Local evidence is maintainer-reported; GitHub merge, issue closure and CI results were independently re-read.

| Gate | Result |
|---|---|
| Pre-rebase joint JVM focal | 294/294 PASS |
| Pre-rebase stream/PTY and standalone controls | 22/22 PASS |
| Post-I211-rebase initial JVM focal | 391/393 PASS; two integration test failures |
| Post-rebase final JVM focal | 393/393 PASS, 17 suites, zero failures/errors/skips; production diff unchanged by the two test corrections |
| Rebuilt Native Image | PASS |
| BUG057 JVM and Native stream/PTY acceptance | 22/22 PASS, including standalone stdin controls |
| I211 JVM and Native executable scenarios | 32/32 PASS (12 JVM terminal cases completed after building the optional FFM provider) |
| Protos conformance | 1617/1617 PASS |
| Final local gate | make check-all exit 0 |
| Remote PR CI | success; 30/30 returned jobs successful |

The initial PTY harness used zero terminal geometry; setting 320 columns and 48 rows corrected prompt observation without production changes. After I211 moved main, a stash preserved the pending changes, and three explicit merge conflicts were resolved while retaining both contracts. The two post-rebase focal failures were a standalone-only source assertion and an I211 reflection fixture selecting the REPL session instead of the ordinary standalone session; both were corrected in tests, not production.

Review examined existing continuation reuse, admission, cancellation and ownership. Pinned external source comparisons supported several individual mechanisms, including interruptible safepoint admission and continuation without expression replay; complete external equivalence of the reservation and foreground-admission combination was not independently established in the retained review. The owner accepted completion after the final local gate and merged the PR. This record does not convert the passing tests into a claim of exhaustive architectural correspondence or change the project's architectural rules.

The first defective revision remains unidentified. The repair does not resolve D299 or redefine the standard embedding contract. BUG057 was closed by the merged PR; no unrelated work is closed by this record.
