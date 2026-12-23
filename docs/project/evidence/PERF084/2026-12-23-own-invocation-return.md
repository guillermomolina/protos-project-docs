# PERF084: direct return for a caret that leaves its own invocation — publication and measurements

**Date:** 2026-12-23

**Disposition:** one change integrated into `main` through [PR #1624](https://github.com/protoslang/protos/pull/1624). This is a partial result: the acceptance of [PERF084 #1560](https://github.com/protoslang/protos/issues/1560) is not met and the Issue stays open. This record is evidence, not approval. It follows the [direct source-send record](PERF084_DIRECT_SEND_PROJECTION_2026_12_21.md).

## 1. Identity

| Item | Value |
|---|---|
| Integrated product | [`9008e3af1dfd2ef2c46e8b5b6d0448a42ba8674a`](https://github.com/protoslang/protos/commit/9008e3af1dfd2ef2c46e8b5b6d0448a42ba8674a), `0.4.333-SNAPSHOT` |
| Parent on `main` | `457745d23fb193e6b3963f6080a2ae6846c6aa2b` |
| Substantive head | `412ffcd36318787f93f34bee8ce1521d3b296f43` |
| Finalized head | `f5e78011df2e9e251c9d18fa5168905246ddffb3` |
| Common tree of the finalized and integrated revisions | `a551e0225d971620c718661d67232c35513b5f64` |
| FULL validation of the substantive head | [CI 51336314318](https://github.com/protoslang/protos/actions/runs/51336314318): 33 of 33 jobs successful |
| Acceptance of the finalized head | [CI 51339258895](https://github.com/protoslang/protos/actions/runs/51339258895): `protos-pr-exhaustive` successful |

The other suite jobs of the acceptance run were skipped and are not new test executions.

## 2. Problem and change

Every `^value` threw an internal control-flow exception that the caller caught. That included `if(value < 128) { ^value }`, where the `if` body already runs inside the same root and the value only has to leave that root.

- **New operation `ReturnsFromCurrentInvocation`.** It tests that the running invocation owns its return home, and that the home is active and belongs to the executing Task.
- **Lowering.** Both sites that lower a `^` emit an ordinary Bytecode DSL `Return` behind that test, followed by the unchanged `RaiseNonLocalReturn`. Returns to an outer invocation and `InvalidReturn` still use the exception.

Precedent: GraalPy `vm-ee-25.6.5.1` (`8315e7d6ba82`), `RootNodeCompiler.visit(StmtTy.Return)`, emits `Return` at any depth inside its function. The run-time ownership test has no counterpart there; it repeats the conditions that `RaiseNonLocalReturn` already checks.

Spec impact: none.

## 3. Measurements

GraalVM CE 25.6.5.1, Native Image, one machine (AMD Ryzen 7 3700X). The "before" executable was built from `c6e6c3c03142ae9304e372128594ac7744e1bd15`. The figures were not repeated on the integrated revision.

### 3.1 Parsing a large file

Two parses of `CHANGELOG.md` (about 450 KB) with `std:markdown` in each process. Six pairs per configuration, with the order reversed in every pair. CPU use before each run was between 1 % and 15 %.

| Median, ms | Before | After | Change |
|---|---:|---:|---:|
| First parse, default configuration | 2,901 | 2,621 | −9.7 % |
| Second parse, default configuration | 1,700 | 1,583 | −6.9 % |
| First parse, guest compilation off | 3,460 | 3,032 | −12.4 % |
| Second parse, guest compilation off | 2,871 | 2,595 | −9.6 % |

The changed executable was faster in all six pairs of every row.

### 3.2 A single call in a loop

Guest compilation off, ns per iteration including the loop, four rounds in one run per version:

| | Before | After |
|---|---:|---:|
| Call that returns its last value | 290–310 | 364–427 |
| Same call that leaves with `^` | 780–785 | 366–435 |

The "after" run was noisy, as the unchanged ordinary call shows. The supported conclusion is that a `^` now costs about the same as an ordinary return.

## 4. Local validation

| Check | Result |
|---|---|
| Ten focal Java classes: returns, `ensure`, cancellation, inline callbacks | 149 tests, all passing |
| `make test-protos` | 1,629 passed, 0 failed |
| `make check-all` on `457745d23` | PASS |

New coverage: a Java test that an owned return leaves the root without a transfer and closes its home, and conformance cases for `^` inside a loop, an argument and an object body, and for returning a Closure that captures locals.

## 5. Follow-up evaluated and not pursued

Skipping the preparation of the return home when no other function can use it was sized and rejected.

- **Little to gain.** Preparing and closing the home appears in under 1 % of 2,579 JVM interpreter samples, or 2.5 % when ambiguous frames are counted. The samples predate this change. It accounts for about 6 % of the graph nodes in the measured Tier 1 compilations, which is code size and not time.
- **Risk.** When the receiver of an `if` or `while` is not the standard one, its body becomes a real Closure whose `^` needs that home. A correct solution needs a home created on demand, which changes the call protocol.

A breakdown of the warmed-up part of the same JVM profile (575 samples, so approximate) shows no other single dominant cost: about 22 % in instruction dispatch, 16 to 20 % in calls, and the rest spread over many operations.

## 6. Limitations

- One document, one parser and one machine. The raw logs are local and not published.
- Not measured with this change: JVM timings, compiled code size, I115/bubble-sort, and the five `protos-benchmarks` workloads that the acceptance of PERF084 requires.
- The first parse still takes about 2.6 s in Native Image, mostly interpreter time.

## 7. Lifecycle

PERF084 stays OPEN / Ready. Outstanding: matched and retained interpreter-only and compiled timing for the five workloads, and resolution of the remaining per-iteration gap or an evidence-backed conclusion on it. No new decision, dependency, priority or milestone.
