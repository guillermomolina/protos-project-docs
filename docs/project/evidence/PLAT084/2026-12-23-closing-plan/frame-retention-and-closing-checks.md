# PLAT084 closing plan: frame retention (C3), rest and spread (C2), and closing checks (D1, D3)

**Date:** 2026-12-24

**Disposition:** C3 and the D1 test are integrated into `main` through [PR #1650](https://github.com/protoslang/protos/pull/1650) and [PR #1653](https://github.com/protoslang/protos/pull/1653). C2 is discarded. D3 closed PERF079 ([#1443](https://github.com/protoslang/protos/issues/1443)). PLAT084 ([#1366](https://github.com/protoslang/protos/issues/1366)) stays open. This record is evidence and follows the [closing plan record](cleanup-measurement-and-named-calls.md) and the [method selection record](method-selection.md), which it does not rewrite.

## 1. Identity

| Item | C3, frame retention | D1, closed Context test |
|---|---|---|
| Pull request | [#1650](https://github.com/protoslang/protos/pull/1650) | [#1653](https://github.com/protoslang/protos/pull/1653) |
| Integrated product | [`a742d4ea0f53d2e8c00ac71a0b106bbd3944df49`](https://github.com/protoslang/protos/commit/a742d4ea0f53d2e8c00ac71a0b106bbd3944df49), `0.4.346-SNAPSHOT` | [`5d5064b98d28e6b2aa2b3c14591cf96409acbb5e`](https://github.com/protoslang/protos/commit/5d5064b98d28e6b2aa2b3c14591cf96409acbb5e), `0.4.348-SNAPSHOT` |
| Validated head | `91d1e6d3e159db5d765af0f093c285a81b86b912` | `f7332e7f9590786e632bd84a705130941b322de5` |
| Finalized head | `a13ea593e9181fe7388338cff345d2bbbf2d55c4` | `f99322bc0b246bca3661b232cb32b7498508a9fc` |
| Tree, equal in the finalized head and in `main` | `36e8cdffebe8b10914be48832ede97b8c15d03ee` | `2f45c675e142d9b5058b093a3f6621efa1b1ae5d` |
| FULL CI | [51515485240](https://github.com/protoslang/protos/actions/runs/51515485240): 33/33 jobs | [51521206968](https://github.com/protoslang/protos/actions/runs/51521206968): 33/33 jobs |
| Acceptance CI | [51517729563](https://github.com/protoslang/protos/actions/runs/51517729563): success | [51524256502](https://github.com/protoslang/protos/actions/runs/51524256502): success |

Spec impact: none in either.

## 2. C3: frames kept after a call returns

**Problem.** When a function returned, its frame stayed alive whenever the call had published an internal activation. Many activations are published only to pass information to a callee, so ordinary calls paid for a materialized frame and a lexical view that nothing could read. In the phase B profile, keeping the frame on exit took 6.2 % of the parser samples and 1.6 % of the desktop samples.

**Change.** The frame is kept on exit only when the scope escaped: its Context exists, or a Closure or an object body captured its lexical environment. The answer comes from two existing fields of the activation; no state was added. It applies to normal and exceptional exit.

**Precedent.** GraalPy `vm-ee-25.6.5.1`, `ExecutionContext.CalleeContext.exitImpl`: every call has a `PFrame.Reference`, but the frame is materialized on exit only when `info.isEscaped()`. GraalPy stores that flag; Protos derives it from the fields that record the capture.

**Remaining part.** Activations are still published as before. Publishing the caller's activation for a callee took 2.7 % of the parser samples and 0.3 % of the desktop samples, below the 5 % threshold, so that part is not pursued.

### Measurements

GraalVM CE 25.6.5.1 on the JVM. Two runs per version in the order before, after, after, before. Before is `695e1a288`; after is the same revision with this change.

| Case | Before | After | Change |
|---|---:|---:|---:|
| Parser, sum of the medians of 80 cases, ms | 5644 / 5752 | 5185 / 5227 | −8.6 % |
| Parser, size 2048, ms | 3700 / 3724 | 3414 / 3352 | −8.9 % |
| Parser, size 512, ms | 1067 / 1087 | 1050 / 992 | −5.2 % |
| Parser, size 128, ms | 513 / 521 | 462 / 495 | −7.4 % |
| Parser, size 32, ms | 365 / 421 | 259 / 387 | too noisy |
| Desktop, last 80 key events, ms per event | 24.2 / 24.3 | 21.7 / 29.0 | inconclusive |

The parser workload is `protos/benchmarks/source/ParserRun.protos 5 2`, with the same checksum in the four runs. 61 of its 80 cases are faster. The small call benchmarks moved between −7 % and +5 %, except `arguments-spread`, which was too noisy to compare.

C4 was measured from the same base. The C3 and C4 improvements were measured separately, never together, and must not be added.

## 3. C2: rest and spread, discarded

The threshold is 5 % of a real workload, or 10 times the cost of the equivalent operation in common use. Phase B data at `34b978ee0`, as whole run / last 40 % of the run:

| Cost | Desktop | Parser |
|---|---:|---:|
| Rest parameters | 0.9 / 1.9 % | 0.0 / 0.0 % |
| Spread arguments | 2.5 / 5.0 % | 1.2 / 1.4 % |

The small benchmarks were 2 to 3 times slower than their equivalents: 59.0 / 65.6 ns against 20.6 / 18.3 ns for rest, and 50.5 / 51.3 ns against 27.5 / 28.4 ns for spread. Spread touches 5 % only in the last part of the desktop run, where the sampling margin is up to ±2.6 points. The owner approved discarding C2 on this basis.

## 4. D1: closed Contexts are released

The open question (N21) was whether code shared through an Engine can keep a closed Context alive.

- **Reading:** 48 specializations keep guest objects in their cached parameters, all guarded by the single-Context assumption. The inspected direct-call caches are weak, and the language-level caches hold no Context or guest object. The search covered certain types and cached parameters only, not ordinary node fields.
- **Test:** `ProtosClosedContextRetentionTest` runs a program with an imported module, an object, an Array, Closures and builtins, closes its Context and forces garbage collection. The language Context, the Prelude, the module context and four program values are released, both with only the Engine open and with another Context running the same code. Result: 2/2, with no production change.

## 5. D3: PERF079 resolved

PERF079 asked to stop resolving lexical-frame offsets for every view. [#1572](https://github.com/protoslang/protos/pull/1572) (`053e51e88b8dae66403a7ff3f25799f989dfda9d`) already caches them in each layout. The resolver appears in 0 of the 5,864 phase B CPU samples. The owner closed PERF079 without a further measurement; its [closure comment](https://github.com/protoslang/protos/issues/1443#issuecomment-8021917454) records the limits.

## 6. Limitations

- The `binary` parser cases are slower with C3 at size 128, about 14 to 16 ms against 10 to 11 ms. At size 512 they were slower in both runs, clearly in one of them. The cause was not investigated.
- Native Image performance, memory use and allocation were not measured.
- The integrated version was not measured: `main` advanced between the measured base and the integration.
- Two runs per version, on one machine. Raw logs are local and not published.
- The D1 test does not require its code to have been compiled, runs only on the JVM, and was not tried against a deliberate leak.

## 7. Local validation (maintainer-executed)

| Check | Result |
|---|---|
| C3 focal test classes, on `91d1e6d3e` | 220 run, 0 failures |
| C3 `make check-generated-bytecode-bci-pe`, on `91d1e6d3e` | PASS, baseline unchanged |
| C3 `make check-all`, on `695e1a288` plus the change | PASS, 1629/1629 Protos tests and 40/40 Java smoke tests; not repeated after merging `main` |
| D1 focal test classes, before the commit | 53 run, 0 failures |

`make check-all` was not run for D1, which only adds a Java test.

## 8. Lifecycle

PLAT084 stays OPEN / Ready, not Review. Of the closing plan, D2 (repeat the BUG058 [#1543](https://github.com/protoslang/protos/issues/1543) audit root that failed) and the final record and closure remain. The strict SYNC requirement is unchanged. No new decision, dependency, priority or milestone.
