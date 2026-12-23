# PERF086 — Prelude reads in object bodies

**Date:** 2026-12-23

**Disposition:** integrated into `main` through [PR #1628](https://github.com/protoslang/protos/pull/1628). [PERF086 #1606](https://github.com/protoslang/protos/issues/1606) stays open until its owner decides on closure. This record is evidence, not approval.

It addresses the slower case in section 9 of the [final measurements](2026-12-23-desktop-library-changes-and-final-measurements.md).

## 1. Identity

| Item | PR #1628 |
|---|---|
| Integrated product | [`4584dc90`](https://github.com/protoslang/protos/commit/4584dc90edaa413f898a3b713060f9108a151cff), `0.4.335-SNAPSHOT` |
| Parent on `main` | `d84640ec436f79d8846c2952e1101c01bbc7258c` |
| Implementation commit | `aa134f8e9269bc5d69af35868116076f9566845c`, on `457745d23fb193e6b3963f6080a2ae6846c6aa2b` |
| Substantive head, after merging `main` | `05979705bc667dadf8905bb063a694f177d6e7da` |
| Finalized head | `2687567871ec2dd29f1cc06cd04ba38b5df44246` |
| Finalized tree, equal to the integrated tree | `a9b5166ebbf87780c8522b08dd6312a92f6a6757` |
| FULL validation of the substantive head | [CI 51372027342](https://github.com/protoslang/protos/actions/runs/51372027342): 33 of 33 jobs successful |
| CI of the finalized head | [CI 51375011587](https://github.com/protoslang/protos/actions/runs/51375011587): 2 jobs successful, the rest skipped |

Skipped jobs are not new test executions.

## 2. Integrated change

A prelude name read inside an object body, as in `{ held: Array }`, took the general lookup by name. `LoadMemberOrGlobal` now reads the member of the object under construction, then the module binding, then the scopes outside the module, each through a cached property node. Live lexical selection still completes every other case.

This is the second [ratified extension of PLAT088](../../decisions/platform/PLAT088_B_MEMBER_OR_ENCLOSING_READ_RATIFIED_2026_12_23.md). Lookup order and Errors are unchanged. Spec impact: none.

## 3. Measurements

- **Before:** [`6796275f`](https://github.com/protoslang/protos/commit/6796275f90bbae4fb83ca4c43962d8aefee88497), the final version of the previous record. **After:** the sources of the implementation commit, built before they were committed.
- GraalVM CE 25.6.5.1, Linux x86_64, AMD Ryzen 7 3700X. Order: before, after, after, before.

Nanoseconds to create one object in a loop; each cell gives the averages of the two runs, lower first.

| Object | JVM before | JVM after | Native before | Native after |
|---|---:|---:|---:|---:|
| `{ held: PRELUDE_NAME }` | 160.5, 175.4 | 29.8, 29.8 | 312.1, 315.6 | 30.0, 30.6 |
| `{ held: MODULE_NAME }` | 25.0, 25.5 | 26.8, 27.7 | 26.2, 28.3 | 25.9, 29.0 |
| `{ held: parameter }` | 28.5, 29.3 | 26.7, 27.2 | 24.6, 25.6 | 27.4, 27.8 |

**Two cases are slightly slower,** by about 2 to 3 ns: module names on the JVM and parameters in Native. The parameter case does not use the changed read. The cause of either difference was not established.

The desktop workload shows no difference. Over the last 80 of 240 frames, a key press took 28.0 and 27.6 ms before, and 27.9 and 27.7 ms after. This used a 117x27 terminal, one row more than the previous record. Frames 81 to 160 varied more, in one run of each version. The desktop was measured only on the JVM.

## 4. Local validation

| Check | On `457745d2`, before the merge | On the substantive head |
|---|---|---|
| Focal tests | 550 run, 0 failures | 550 run, 0 failures |
| `make check-all` | PASS, 1628/1628 | PASS, 1629/1629 |

Six focal tests are new. They cover lookup order, creation and removal of a shadowing module binding, module-level bodies, library module initializers, contributed and inherited members, an observed `context`, and rematerialized analysis.

## 5. Limitations

- One machine. The raw logs are local and not published.
- The measurements were not repeated after merging #1624 and #1626.
- Startup, compiled size, memory and bubble-sort were not measured again for this change.
