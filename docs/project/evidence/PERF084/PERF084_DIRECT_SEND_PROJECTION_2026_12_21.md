# PERF084 — Direct source-send cache across standard publication

Date: 2026-12-21. Historical evidence for a published implementation slice and
the preceding cold-call diagnosis. This is not final PERF084 acceptance,
normative authority, or a claim of measured speedup for this slice.

## Exact publication and validation identities

- Owning issue: [PERF084 #1560](https://github.com/guillermomolina/protos/issues/1560).
- [PR #1568](https://github.com/guillermomolina/protos/pull/1568), merged into main
  on 2026-12-21 at 06:30:12 UTC.
- PROTOS_REVISION: [e028ec0b30431d8887256fbeab308681ceb8a579](https://github.com/guillermomolina/protos/commit/e028ec0b30431d8887256fbeab308681ceb8a579),
  POM `0.4.306-SNAPSHOT`, implementation changelog 0.4.306.
- Base: [05e0b4b3d4b20953c9d76ba04784c09a71351a49](https://github.com/guillermomolina/protos/commit/05e0b4b3d4b20953c9d76ba04784c09a71351a49).
- Substantive head: [8327cda381c9198b818f5ff395953af36a978395](https://github.com/guillermomolina/protos/commit/8327cda381c9198b818f5ff395953af36a978395).
- Finalized head: [de358e24d92b3dc7fddbdbe83f4aa10804be9190](https://github.com/guillermomolina/protos/commit/de358e24d92b3dc7fddbdbe83f4aa10804be9190).
- The finalized head and integrated revision have the same Git tree,
  `5f057ff227fdfb5b66fb7b0b48f81d1a35347fde`.
- Substantive-head [CI 50730311300](https://github.com/guillermomolina/protos/actions/runs/50730311300):
  33/33 jobs successful, including `integration-acceptance`,
  `protos-pr-validation`, Native build and Native regressions.
- Finalized-head [CI 50743331849](https://github.com/guillermomolina/protos/actions/runs/50743331849):
  `protos-pr-exhaustive` successful; the ordinary suite jobs were skipped
  in this finalization run, not reported as newly executed tests.

The preceding integrated numeric-selection slice remains documented in the
[2026-12-20 evidence at project-record revision be4f8282](https://github.com/guillermomolina/protos-project-docs/blob/be4f828282a5efd083a0808c31fd724d04645917/docs/project/evidence/PERF084/PERF084_NUMERIC_SELECTION_PRELUDE_AND_INTERPRETER_ATTRIBUTION_2026_12_20.md)
([PR #1561](https://github.com/guillermomolina/protos/pull/1561)).
Its diagnostic interpreter-only integer-loop result was 58.7 to 53.9
microseconds per call (-8.3%); that result does not measure PR #1568.

## Diagnosis and published change

The first host-evaluated program in a process can be lowered before Core
publishes the standard Object. Its prepared execution plan is then inadmissible
in the current publication phase and execution uses a projected root.
Before this change, `ProtosFunctionCallDispatchers.singleContextTargetOrNull`
rejected the same-language plan from the earlier phase instead of resolving
the target it actually executes. Consequently, the raw source-method SEND
could not install its identity-keyed direct cache, and repeated sends at
that site took the generic source-send dispatcher for the lifetime of the
process.

The PR reports a diagnostic harness run of `method-call` in the canonical
host embedding shape (`Context`, `protos.CoreRoot`, `eval`, `run.execute()`):

- The prepared plans were lowered before standard publication and inadmissible
  at execution time; the standard Object was frozen.
- `run` executed a different, projected root at the cached interpreter tier.
- The `receiver.identity(i)` SEND had zero `callDirectSourceSend` entries;
  only the generic source-send specialization was active.

In
[`ProtosFunctionCallDispatchers.java`](https://github.com/guillermomolina/protos/blob/e028ec0b30431d8887256fbeab308681ceb8a579/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFunctionCallDispatchers.java),
`singleContextTargetOrNull` now resolves the current-phase effective plan
through `ProtosLanguage.effectiveExecutionPlan(plan)` for a prepared,
same-language but phase-inadmissible plan, and returns its activation target.
The projection is the same shared executable the Closure already executes.
Resolution happens when installing the cache entry, not on each send; those
cache specializations exclude uncached execution. The callee-phase guard
remains in force. Deferred, foreign and published-template plans continue
through the language-aware dispatcher. Multi-context mode is unchanged.

This restores a direct path rather than introducing a new runtime mechanism.
The PR cites the lazy effective-target materialization of
`CallInternalMethodNode.callCached` / `InternalMethod.getCallTarget()` in
TruffleRuby and Protos' existing `FunctionCachedCallNode.callFunctionCached`
cache precedent. This is the precedent reported by the PR.

No observable or specification change. The affected scope is the first
program in the process: programs and modules lowered after standard
publication already ran their prepared plan.

## Cold first-call evidence preceding the patch

The related [issue diagnosis](https://github.com/guillermomolina/protos/issues/1560#issuecomment-7901261843)
and [raw diagnostic archive](https://github.com/guillermomolina/protos-benchmarks/tree/a6fa7be5836af3dd392cb153820fd883eec2eeda/results/experiments/cold-first-call-2026-12-21)
pin the product to the pre-patch base
`05e0b4b3d4b20953c9d76ba04784c09a71351a49`; recorded benchmark revision
`014ba808a5f7ccafb8a5a8a4aa2ad7406b26dbdb`, GraalVM CE 25.6.5.1,
AMD Ryzen 7 3700X, two CPU cores, correctness PASS and HOST_LOAD=IDLE.
The archive includes class-load logs, JFR recordings, metadata and analysis.

- First `run.execute()` after host setup: 181.5 ms median reference sample;
  pre-initializing JFR yields a diagnostic median of 105.0 ms.
- Roughly 60-75 ms was attributable to initialization of Truffle's first JFR
  compilation event (107 JFR classes loaded).
- Among 136 cold-call execution samples, 73% had an interpreted HotSpot
  top frame, 88% were inclusive in the cached bytecode loop, and 33% were
  inclusive in the source send and its callee path. These are sample
  proportions, not wall-clock percentages or precise time attribution.

This diagnosis motivated the direct-send investigation. It is not a
post-patch timing result. JFR pre-initialization shifts work and diagnostic
flags are not reference-eligible. One workload and three short captures
cannot establish general performance parity.

## Regression and validation

The new
[`ProtosPerf084DirectSendProjectionTest`](https://github.com/guillermomolina/protos/blob/e028ec0b30431d8887256fbeab308681ceb8a579/src/test/java/com/guillermomolina/protos/execution/compiler/dispatch/ProtosPerf084DirectSendProjectionTest.java)
executes a 1,000-iteration loop with a source send three times and verifies the
result (499500), the effective root, one direct cache entry, the admissible
callee target and its identity. It exercises the projection case in a fresh
JVM and tolerates the already-published case in a shared JVM.

Maintainer-reported local checks in PR #1568:

- Focal JUnit: new regression, `ProtosPerf038ITerminalMethodSendTest`, and
  `ProtosSharedEngineExecutableOwnershipTest`: 86 tests, 0 failures.
- Fresh JVM regression: 1/1 PASS.
- `make check-all`: PASS.
- Local Native and matched interpreter/compiled timing not run. Native
  correctness validation is independently evidenced by the FULL CI run above;
  Native timing is not.

## Resulting state

PERF084 #1560 remains open and ready for further investigation, not Review.
Two bounded improvements are integrated, but the original interpreter gap
is not resolved. Retained matched before/after interpreter-only and compiled
reference results for all five acceptance workloads remain outstanding,
including measurement of the effect of this direct-send fix. Native timing
for this slice is likewise unmeasured. No quantitative speedup for #1568 or
closure of #1560 is claimed. PLAT086 and PLAT084 remain independently governed;
this publication does not select or ratify another suspension architecture.
