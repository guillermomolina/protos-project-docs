# PERF085: inline cache entries survive a caller request — publication and measurements

**Date:** 2026-12-24

**Disposition:** integrated into `main` through [PR #1663](https://github.com/protoslang/protos/pull/1663). This is a partial result: the acceptance of [PERF085 #1576](https://github.com/protoslang/protos/issues/1576) is not met and the Issue stays open. This record is evidence, not approval.

It was written after integration. The measurements and local validation are taken from the Pull Request description; the raw logs were not available for a new check. The later change to the same call entry has its [own record](2026-12-24-shared-target-call-entry.md).

## 1. Identity

| Item | Value |
|---|---|
| Integrated product | [`59a2ddf377170e8124e38d7e4ae494b3d603e44f`](https://github.com/protoslang/protos/commit/59a2ddf377170e8124e38d7e4ae494b3d603e44f), `0.4.354-SNAPSHOT` |
| Parent on `main` | `d74a8217bc7f2685e19ef115b849c817a9050157` |
| Substantive head | `521caeae25529048c93d645995ffb1c6f86f0f74` |
| Finalized head | `806c7d19be439f1aec95817e757e89347658a944` |
| Validated prospective commit | `225fb7abd3fa12f2abfc7d0c9b0858bf8e36068a` |
| Common tree of the validated, finalized and integrated revisions | `414e55fca0a33c40c96c1b16c06297b7b5b756d1` |
| FULL validation of the substantive head | [CI 51543082199](https://github.com/protoslang/protos/actions/runs/51543082199): 33 of 33 jobs successful |
| Acceptance of the finalized head | [CI 51546420121](https://github.com/protoslang/protos/actions/runs/51546420121): `protos-pr-exhaustive` successful, verdict `ACCEPTED` |
| Measured "before" version | `a742d4ea0f53d2e8c00ac71a0b106bbd3944df49` |

The other suite jobs of the acceptance run were skipped and are not new test executions.

## 2. Cause

A function may ask its callers for their exact activation. Each call site made its inline cache entry depend on that request staying unchanged.

1. A function could ask for the first time during its first call from a site.
2. The entry that the site had just created then died, and only the next call renewed it.
3. A caller compiled in between was compiled as if that call had never run. Its code was discarded on reaching the call.

## 3. Integrated change

- Inline cache entries no longer depend on the request. Call sites read the current request on every call.
- Compiled callers still depend on it through the existing `Assumption`, and are invalidated when it changes.
- A compilation that races with a new request is retried.

Spec impact: none. No class, node or operation was added.

Precedent, from GraalPy: `PRootNode.getCallerFlags` and `IndirectCallData.CallerFlagsAssumptionSet` keep the request behind an assumption that guards only compiled readers. The entries of `CallDispatchers.FunctionCachedCallNode` depend on the code of the function, not on its caller flags.

## 4. Measurements

GraalVM CE 25.6.5.1, JVM mode, default compiler options with compilation tracing, **two processes at a time**. The inputs are three lines of Protos repeated to about 268 KB for the lexer (20 rounds) and 134 KB for the parser (5 rounds). Two values are two runs; the parser has one run per version.

| Measure | Before | After |
|---|---:|---:|
| Lexer: discarded compilations of the main `Scanner` function, per run | 2 / 2 | 0 / 0 |
| Lexer: rounds 5 to 8, sum | 4.5 / 4.6 s | 1.7 / 1.7 s |
| Lexer: all rounds | 18.7 / 18.2 s | 15.3 / 15.4 s |
| Parser: discarded compilations of the main `Scanner` function | 1 | 0 |
| Parser: all rounds | 16.0 s | 15.9 s |

- The gain is in warm-up. Steady lexer rounds take about 0.35 s in both versions.
- No total improvement is claimed for the parser.

## 5. Local validation

| Check | Result |
|---|---|
| New regression test in `ProtosI115BDeferredCallerTest`: the entry survives a request made during the first call, for a function and for a method | PASS; not run against the old code |
| Ten focal classes for call dispatch and caller requests | PASS |
| `make check-all` | PASS |

The first focal run failed only in the new test, which looked for the call node in the wrong place. The test was corrected and its class passed again (73 tests).

## 6. Limitations

- The "before" version does not contain [PR #1652](https://github.com/protoslang/protos/pull/1652), another PERF085 change integrated between it and this one.
- Few runs, synthetic inputs and one machine. The integrated revision was not measured.
- Other discarded compilations remain in `ArrayBuilder`, `ParserEngine` and `ParserCursor`. They have other causes.
- Not measured: small inputs, Native Image and interpreter throughput.

## 7. Lifecycle

PERF085 stays OPEN / Ready. No new decision, dependency, priority or milestone.
