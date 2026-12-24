# PLAT084 closing plan: method selection (C4)

**Date:** 2026-12-24

**Disposition:** integrated into `main` through [PR #1646](https://github.com/protoslang/protos/pull/1646). PLAT084 ([#1366](https://github.com/protoslang/protos/issues/1366)) stays open. This record is evidence and follows the [closing plan record](cleanup-measurement-and-named-calls.md), which it does not rewrite.

## 1. Identity

| Item | Value |
|---|---|
| Integrated product | [`9d4121fc8c4b6c02db233638e7d232f9a2d4d9da`](https://github.com/protoslang/protos/commit/9d4121fc8c4b6c02db233638e7d232f9a2d4d9da), `0.4.344-SNAPSHOT` |
| Validated head | `8633c787de78b94dac1f47ef4cfd779ea64a4eee` |
| Finalized head | `bc369f32f18df04a28e99f352f4265dfc0be68bd` |
| Tree, equal in the finalized head and in `main` | `52a17e24beadc80aa329e6cf53ed09743d4d3a2b` |
| FULL CI | [51508053158](https://github.com/protoslang/protos/actions/runs/51508053158): 33/33 jobs |
| Acceptance CI | [51510612370](https://github.com/protoslang/protos/actions/runs/51510612370): success |
| Local commit | `3f1b46cdc852e2247ccdd07a38f989bf98efe688`, on `695e1a288` |

Spec impact: none.

## 2. Problem

A call site reused the method it had selected only for ordinary objects, Bytes, numbers, Strings, Booleans and null. A method call on an Array, a Map, a Closure or another object with its own Java representation repeated the complete lookup every time. So did `[]`, `[]=` and `size` when their direct Array, Bytes and String paths did not apply, as with a Map.

CPU samples of the phase B recordings that contain the complete lookup, by origin:

| Origin | Desktop | Parser |
|---|---:|---:|
| Method calls on represented objects | 28 | 146 |
| `[]`, `[]=` and `size` without a direct path | 8 | 144 |
| Ordinary objects beyond the cache limits | 0 | 42 |

## 3. Integrated changes

- The cached entries that existed for Bytes admit any object that keeps its slots in its own Shape. No entry was added.
- Each entry also checks the exact class, because a Map and an ordinary object can have the same Shape.
- Foreign projections, large Integers and the sealed families keep the complete lookup.
- The generic path of the indexed operations selects through the same cached node.

**Precedent**

- GraalJS `vm-ee-25.6.5.1` (`0d3eadf1b4d4`): `PropertyCacheNode` checks the Shape for every object kind, and `IsJSObjectNode.isObjectCached` has the same exact-class guard. A GraalJS Shape identifies the class of the object through its dynamic type. A Protos Shape does not, so the class is checked separately.
- GraalPy `vm-ee-25.6.5.1`: `BinarySubscript.doOther` completes a subscript through cached lookup and call nodes, and `PyObjectGetItem` excludes its cached entries from uncached execution.

## 4. Measurements

GraalVM CE 25.6.5.1 on the JVM. Two runs per version in the order before, after, after, before. Before is `695e1a288`; after is the same revision with this change.

| Case | Before | After | Change |
|---|---:|---:|---:|
| `Map.at`, ns per iteration with the loop | 197 / 205 | 120 / 102 | −45 % |
| Parser, sum of the medians of 80 cases, ms | 5653 / 5793 | 5009 / 4893 | −13 % |
| Parser, size 2048, ms | 3729 / 3798 | 3258 / 3154 | −15 % |
| Parser, size 512, ms | 1060 / 1085 | 954 / 948 | −11 % |
| Parser, size 128, ms | 485 / 513 | 506 / 484 | −1 % |
| Parser, size 32, ms | 379 / 398 | 291 / 308 | −23 % |
| Desktop, last 80 key events, ms per event | 22.2 / 22.3 | 20.1 / 24.2 | inconclusive |

The parser workload is `protos/benchmarks/source/ParserRun.protos 5 2`, with the same checksum in the four runs. 61 of its 80 cases are faster, including all 20 of size 2048. The other small benchmarks moved between −7 % and +5 %.

## 5. Limitations

- Some small parser cases are slower: `sequences` at sizes 32 and 128 by 15 % to 32 %, and `mixed` at size 128 by 22 % and 35 %. The cause was not established.
- The desktop result does not show an improvement or a regression.
- Native Image performance was not measured.
- The integrated version was not measured: `main` advanced between the measured base and the integration.
- Two runs per version, on one machine. Raw logs are local and not published.
- `Map.at` still selects and calls a method. Array and Bytes read directly.

## 6. Local validation (maintainer-executed)

| Check | Result |
|---|---|
| Focal test classes | 280 run, 0 failures |
| `make check-generated-bytecode-bci-pe` | PASS; only three entry names changed in the baseline |
| `make check-all` | PASS, 1629/1629 Protos tests and 40/40 Java smoke tests |

## 7. Lifecycle

PLAT084 stays OPEN / Ready, not Review. C3 is the next step of the closing plan. No new decision, dependency, priority or milestone.
