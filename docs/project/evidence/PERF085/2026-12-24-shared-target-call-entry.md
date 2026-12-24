# PERF085: cheaper entry check for calls that share a target — publication and measurements

**Date:** 2026-12-24

**Disposition:** integrated into `main` through [PR #1669](https://github.com/protoslang/protos/pull/1669). This is a partial result: the acceptance of [PERF085 #1576](https://github.com/protoslang/protos/issues/1576) is not met and the Issue stays open. This record is evidence, not approval. It follows the [discarded compilations and member reads record](2026-12-23-discarded-code-and-member-reads.md).

## 1. Identity

| Item | Value |
|---|---|
| Integrated product | [`dfb65865864e8205e278844dc944673a42585272`](https://github.com/protoslang/protos/commit/dfb65865864e8205e278844dc944673a42585272), `0.4.356-SNAPSHOT` |
| Parent on `main` | `e794db15aea0c5e2d00b4f3721a9310f7e45d524` |
| Substantive head | `baa3c3179b8f2917528d0d1f2546aabadae0f54e` |
| Finalized head | `42b990682637e2acb4c6e332b3eedfd3fcd51ab3` |
| Common tree of the finalized and integrated revisions | `e7a9ea0c82bdf361fde55637f173babe153d476b` |
| FULL validation of the substantive head | [CI 51573669203](https://github.com/protoslang/protos/actions/runs/51573669203): 33 of 33 jobs successful |
| Acceptance of the finalized head | [CI 51576129377](https://github.com/protoslang/protos/actions/runs/51576129377): `protos-pr-exhaustive` successful |
| Measured base | `59a2ddf377170e8124e38d7e4ae494b3d603e44f` |
| Measured candidate | The same base plus the change, later committed as `b68bd74e58b5477959d7a5649361f675e34d8036` |

The other suite jobs of the acceptance run were skipped and are not new test executions.

## 2. Integrated change

When different Closures share the same code, `FunctionCachedCallNode.callFunctionCachedCt` caches their call target. Before the change, each call read the language and the lowering phase from the Closure's execution plan before comparing the target.

- A hit now compares the plan's own target with the cached one first.
- The language and phase of the plan are checked when the entry is created.
- The phase can change later, so it is still checked on every call, on the cached root.

Spec impact: none. No class or specialization was added.

### Why the check is still safe

These points were established by reading the code at the measured base:

1. A plan takes its target from its own root, and production lowering creates both for one language. Equal targets therefore imply the same language. Truffle does not allow one call site to run under two language instances.
2. A plan from another language, or of an inadmissible phase, never creates an entry here and still reaches `callFunctionCachedTemplate`.
3. An entry whose cached root stops being admissible no longer matches.
4. A deferred plan is not prepared inside a guard.

### Precedent

- GraalPy at `8315e7d6ba8203d81e1c444400f2644b2793e406`, `CallDispatchers.FunctionCachedCallNode.callFunctionCachedCt`: the guard is `callee.getCode().getRootNode() == rootNode`.
- TruffleRuby, `CallInternalMethodNode.callCached`, read on its default branch: `method.getCallTarget() == cachedCallTarget`, with a further guard on the cached method.

## 3. Measurements

### 3.1 Method

- GraalVM CE 25.6.5.1 (`25.0.5.1+2-jvmci-25.6-b29`), JVM mode, default compiler options, AMD Ryzen 7 3700X, 16 logical CPUs.
- One process at a time, alternating which version ran first. Both versions read the same `protos/lib`.
- The lexer and parser programs run 20 rounds per process over three lines of Protos, repeated 4,096 times for the lexer and 2,048 times for the parser. The JSON program parses one large document once.
- "Steady" is the median of rounds 11 to 20 of each process. Tables give the median across processes. `p` comes from an exact two-sided permutation test on the difference of means.

### 3.2 Decision rule

A first batch of five processes per version favored the candidate, but the ranges overlapped. A rule was then fixed for a second batch of ten: keep the change if steady time improves with p < 0.05 in the lexer or the parser, and no program regresses with p < 0.05 in steady rounds, start or total.

One attempt at the second batch was stopped because the machine was busy. It was discarded without reading its times.

### 3.3 Second batch, ten processes per version

| Program | Measure | Before | After | Change | p |
|---|---|---:|---:|---:|---:|
| Lexer | steady | 364 ms | 341 ms | −6.4 % | 0.0006 |
| Parser | steady | 531 ms | 504 ms | −5.1 % | 0.0001 |
| Lexer | all 20 rounds | 12,410 ms | 11,947 ms | −3.7 % | 0.049 |
| Parser | all 20 rounds | 17,476 ms | 16,472 ms | −5.7 % | 0.009 |
| Lexer | first 2 rounds | 4,798 ms | 4,665 ms | −2.8 % | 0.65 |
| Parser | first 2 rounds | 7,053 ms | 6,556 ms | −7.0 % | 0.48 |
| JSON | one parse | 9,649 ms | 7,352 ms | inconclusive | 0.11 |

Steady time of each process, in run order:

| Program | Version | Processes (ms) |
|---|---|---|
| Lexer | Before | 364 / 369 / 365 / 333 / 369 / 373 / 356 / 344 / 378 / 362 |
| Lexer | After | 353 / 342 / 323 / 326 / 341 / 344 / 338 / 342 / 341 / 338 |
| Parser | Before | 530 / 521 / 532 / 515 / 535 / 516 / 525 / 565 / 532 / 535 |
| Parser | After | 504 / 509 / 491 / 493 / 494 / 493 / 513 / 519 / 504 / 518 |

### 3.4 First batch, five processes per version

| Program | Measure | Before | After | Change | p |
|---|---|---:|---:|---:|---:|
| Lexer | steady | 355 ms | 340 ms | −4.2 % | 0.19 |
| Parser | steady | 523 ms | 505 ms | −3.5 % | 0.06 |
| Parser | first 2 rounds | 6,672 ms | 7,153 ms | +7.2 % | 0.22 |

The slower start of the parser did not repeat in the second batch.

### 3.5 JSON

Both versions alternate between about 7 s and 10 s per process, so no improvement is claimed. Rejected OSR entries are a known source of slow runs in this root; the cause was not checked in these runs.

## 4. Local validation

| Check | Result |
|---|---|
| Nine focal classes: call dispatch, executable ownership, deferred plans | 284 tests, 0 failures, 1 skipped (`ProtosPerf038ICompilationGraphTest`, opt-in) |
| `make check-all` | PASS, 1629 Protos tests, 0 failures |

No test was added: behavior does not change, and the existing classes cover this entry.

## 5. Limitations

- The integrated revision was not measured. Its parent also contains [PR #1668](https://github.com/protoslang/protos/pull/1668).
- Synthetic inputs and one machine. The raw logs are local and not published.
- Not measured: Native Image, interpreter throughput, small inputs and compiled code size.

## 6. Lifecycle

PERF085 stays OPEN / Ready. This change does not resolve the rejected OSR entries, the size of the JSON `parse` root or the other pending items of the previous record. No new decision, dependency, priority or milestone.
