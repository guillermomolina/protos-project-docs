# BUG048 — CI fixture reconciliation and I190-A architecture witness

Date: 2026-12-03. Non-normative, revision-bound follow-up evidence.

- Owning issue: [BUG048 #1255](https://github.com/guillermomolina/protos/issues/1255).
- Related implementation: [I190 #1249](https://github.com/guillermomolina/protos/issues/1249), slice A only.
- Original repair: [11e7b764597fa7387bc9297fe96efaa2db419342](https://github.com/guillermomolina/protos/commit/11e7b764597fa7387bc9297fe96efaa2db419342), 0.4.268-SNAPSHOT; [original evidence](https://github.com/guillermomolina/protos-project-docs/blob/1334839bc7f5b0f0d37f85155841ab2c73b76daa/docs/project/evidence/BUG048/2026-12-03-factory-method-return-homes.md).
- PROTOS_REVISION: [f385d69c33bd70fbb363c3a566b2cbaba10b598e](https://github.com/guillermomolina/protos/commit/f385d69c33bd70fbb363c3a566b2cbaba10b598e), 0.4.269-SNAPSHOT (POM and changelog verified).

## Failure and repair

[CI run 47061249232](https://github.com/guillermomolina/protos/actions/runs/47061249232) on the original repair failed in all four Java parallel partitions: 2, 3, 6 and 2 failures respectively, 13 of 7272 tests executed (with 26 skips). Native Image, compilerability, Java serial, all Protos Core and library partitions, and foreign tests passed.

Twelve failures were attributable to old test assumptions about the return home of a Closure invoked as a method. The remaining failure was the architecture source assertion left stale by [I190-A publication](https://github.com/guillermomolina/protos/commit/1b60de7e2ad851ed512d89eb833f20ecf21c56d3): public parse now uses context-selected compileFor rather than calling compileBytecode directly.

The published delta consists of nine Java test files and version/changelog metadata. No production Java, specification, lowering, optimizer or runtime changes. The tests retain actual escaping ordinary lexical Closure returns, identity checks, failure accounting, suspension and no-replay checks. Indexed tests additionally distinguish the locally consumed method return and the indexed assignment RHS result. The architecture assertion checks the context-selected compiler entry and common Bytecode tail, while retaining the RootTask Bytecode-only checks. No test was removed.

## Human-executed focal validation

| Class | Passed |
| --- | ---: |
| ProtosI115IndexedOperationTest | 66/66 |
| ProtosI145AConstructProtocolTest | 36/36 |
| ProtosPerf045RangeEachInlineTest | 79/79 |
| ProtosPerf038EResidualCallGraphTest | 9/9 |
| ProtosPerf006Plat029TextReaderCallbackTest | 7/7 |
| ProtosPerf006Plat029TextWriterCallbackTest | 10/10 |
| ProtosPerf006Plat031BufferedReaderCPrimeTest | 18/18 |
| ProtosPerf006Plat031BufferedWriterCPrimeTest | 9/9 |
| ProtosPerf006B6BFinalConformanceArchitectureTest | 6/6 |

Maven BUILD SUCCESS: 240 tests, zero failures, errors or skips; 42.011 seconds, finished 2026-12-03T08:38:11Z. JUnit parallel classes, fixed parallelism 2, same-thread methods. Pre-publication test delta: nine files, 87 insertions and 26 deletions; git diff --check clean. The final make check / make test-java-parallel outputs were not separately supplied; no additional local validation is inferred from the push.

The maintainer confirmed the follow-up push. The exact commit and matching metadata were independently verified. [Replacement CI run 47070491851](https://github.com/guillermomolina/protos/actions/runs/47070491851) was in progress at the evidence checkpoint; no green CI conclusion is claimed yet.

BUG048 remains closed completed per the maintainer's explicit closure instruction. The I190-A architecture witness is reconciled; I190's separate slice B remains outside this repair and its existing lifecycle is unchanged. No new issue, public release, benchmark repetition or Graal graph parity is claimed.
