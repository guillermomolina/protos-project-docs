# BUG044 — Deep recursive Closure calls and the host stack: publication and closure

Historical, non-normative implementation evidence for [BUG044 #1225](https://github.com/protoslang/protos/issues/1225). It follows the [partial stack overhead reduction of 2026-11-28](2026-11-28-partial-stack-overhead-reduction.md).

## Decision

On 2026-12-25 the project owner approved 64 MiB as the permanent guest call-stack budget ([record](https://github.com/protoslang/protos/issues/1225#issuecomment-8059609348)). This replaces three earlier conditions of the Issue: the 16 MiB target, the temporary status of the 64 MiB value, and the prohibition on a permanent increase. The 10,000-call requirement did not change.

## Publication

- [PR #1723](https://github.com/protoslang/protos/pull/1723): merged 2026-12-25 09:49:12 UTC.
- Substantive commit and validated head: [`3c1fddd3288440a1ee6d9f0da88142a0fd9ee5c5`](https://github.com/protoslang/protos/commit/3c1fddd3288440a1ee6d9f0da88142a0fd9ee5c5).
- Finalized head: [`b99f73d1315079257f0f5a3856e42370e4b47f00`](https://github.com/protoslang/protos/commit/b99f73d1315079257f0f5a3856e42370e4b47f00).
- Integrated revision: [`28bd5a2b97fa237199cc0d3e58253bac66deb667`](https://github.com/protoslang/protos/commit/28bd5a2b97fa237199cc0d3e58253bac66deb667), 0.4.369-SNAPSHOT. Its tree, `ae813cd807b4a4946d0a0cf505c36aba3f31b662`, is identical to the finalized head's tree.

The PR changes a source comment and `protos/benchmarks/README.md`, which no longer call the budget temporary. The value itself was already 64 MiB since [PR #1316](https://github.com/protoslang/protos/pull/1316). No executable code, specification, test or benchmark workload changed.

## Cause

Each guest call uses several host frames, and those frames are large until the optimizing host compiler has processed the interpreter. With 16 MiB, 10,000 calls have 1,677 bytes each. The 2026-11-28 investigation measured 2,624 bytes per call in C1 code, so completion depended on compilation timing. That explains the intermittent failure.

[oracle/graal#15311](https://github.com/oracle/graal/issues/15311) was closed without a change. Its guidance was to keep the path from operation to call direct and to use root-specialized entry points; the latter were removed from Protos by [BUG054 #1445](https://github.com/protoslang/protos/issues/1445).

## Measurement

Workload: `protos/benchmarks/micro/closure-call.protos`, varying only the recursion depth, with a 64 MiB budget. Each cell is five separate processes run by the maintainer.

| Mode | 10,000 | 15,000 | 20,000 | 25,000 |
|---|---|---|---|---|
| JVM, normal | 5/5 | 5/5 | 5/5 | 5/5 |
| JVM, `engine.Compilation=false` | 5/5 | 5/5 | 5/5 | 5/5 |
| JVM, `engine.Compilation=false` and `-XX:TieredStopAtLevel=1` | 5/5 | 5/5 | 0/5 | 0/5 |
| Native Image | 5/5 | not run | 5/5 | not run |

All ten failures are `StackOverflowError`. The C1-only limit is between 15,000 and 20,000 calls, which means about 3,350 to 4,470 bytes per call, or 32 to 43 MiB for 10,000 calls.

The JVM rows used a local 0.4.364-SNAPSHOT build of the BUG071 branch. The Native row used a build of the BUG044 changes on [`f3ba3b2f5fb56ac85f22e6712c3ad1a9b86606b6`](https://github.com/protoslang/protos/commit/f3ba3b2f5fb56ac85f22e6712c3ad1a9b86606b6).

## Validation

- `make check-all`: PASS. Java smoke 40/40 and Protos 1629/1629, including the unchanged 10,000-deep regression.
- `make build-native`: PASS.
- [FULL CI 51757904498](https://github.com/protoslang/protos/actions/runs/51757904498) on the validated head: success, 33 of 33 jobs, first attempt.
- [Exhaustive acceptance 51765208700](https://github.com/protoslang/protos/actions/runs/51765208700) on the finalized head: success.

Local programs and tests were run by the maintainer.

## Limits

- 64 MiB is not a claimed minimum, and recursion is still bounded. A Closure that uses more stack per call reaches the limit at a smaller depth.
- Embedded hosted execution runs on the caller's thread, so its depth depends on the stack of that thread and not on this budget.
- The overflow traces go through `callSourceOverflow`, `CallNode` and `callFunctionCachedCt`, not through `callCachedClosure`. Code reading suggests that the CLI's explicit `Engine` puts the language in multi-context mode, which disables the single-context caches. This was not confirmed and its cost was not measured. It is not part of this closure.
