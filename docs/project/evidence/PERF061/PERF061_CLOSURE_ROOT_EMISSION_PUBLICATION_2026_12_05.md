# PERF061 — Closure root emission and recursive bytecode expansion

Date: 2026-12-05.

## Publication and custody

- Work item: [PERF061 #1294](https://github.com/guillermomolina/protos/issues/1294).
- [Merged PR #1298](https://github.com/guillermomolina/protos/pull/1298), merged at 07:37:18 UTC.
- PROTOS_REVISION: [6ed554617458cd80acb09b743aa42d5a2b4631ea](https://github.com/guillermomolina/protos/commit/6ed554617458cd80acb09b743aa42d5a2b4631ea).
- Final PR head: 2594de2b0a36a528e0a06a7cc54080a872be9270; merge first parent/base: 2abb86aae25e41b03cfc82102f40f85c07a7b5cf.
- PR head and integrated main commit have the same tree: cdde903e3485de7accfdc9b7b331983d723d7b70.
- Source version: 0.4.286-SNAPSHOT. No public binary release asserted.

Three product files changed (+876/-13): CanonicalToBytecodeLowerer.java, ProtosPerf061ClosureRootEmissionTest.java, and changelog/pending/PERF061.md. No version advance, consolidated changelog or normative specification change. The new test carries the required source license notice.

## Mechanism and constraints

The previous bytecodeClosurePlan reuse guard included currentInlineClosureCallBody. Repeated encounters outside inline bodies could emit a new nested root and recursively lower its descendants, then return an already-existing cell. The published change removes only that extra guard condition, preserving the existing identity set, plan-cell map, pending publication before lowering, freeze after create, and first-emission replay in the original order. Each definition emits once per group parse; subsequent references reuse its cell. Fresh Closure instances, lexical captures, mutable slots, defaults, non-local return homes, receiver/method homes, suspension and specialized I115 paths remain unchanged.

Pinned Truffle 25.6.5.1 [BuilderElement local allocation](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.dsl.processor/src/com/oracle/truffle/dsl/processor/bytecode/generator/BuilderElement.java#L1182-L1208) and [unsigned-short local encoding](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.dsl.processor/src/com/oracle/truffle/dsl/processor/bytecode/generator/BuilderElement.java#L974-L1003) explain the group-wide serialization limit. Prior implementation review inspected the release-aligned GraalPy [compileRootNode and code-unit reuse](https://github.com/oracle/graalpython/blob/graal-25.6.5.1/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/compiler/bytecode_dsl/RootNodeCompiler.java#L528-L596) and emitMakeFunction (lines 4832–4888): separation of prepared code from fresh instances, not an identical physical-root guard. The functional precedent for once-per-definition-per-parse emission was [TrufflePascal PascalBytecodeCompiler.lower](https://github.com/d45h71/TrufflePascal/blob/fcae9007500369dd194c7e09c932fd4807d64fa8/language/src/main/java/org/trufflepascal/bytecode/PascalBytecodeCompiler.java#L26-L122), with a unique routine per symbol and one emission per routine in the builder callback. This is equivalent behavior, not a literal guard implementation; no new planning infrastructure was copied or introduced. The change is an ordinary compiler method, with no new DSL annotations or operations.

## Structural evidence

Maintainer-executed local Scanner test on the main-based candidate before publication:

| Metric | Principal group |
| --- | ---: |
| Physical roots | 67 |
| Plan-cell operands | 84 |
| Unique cells / canonical definitions | 66 / 66 |
| Referenced roots / entry-reachable roots | 66 / 67 |
| Visible local ranges / distinct offsets / distinct indices | 1277 / 1277 / 1277 |
| Instructions | 9151 |
| Roots outside observed entry-reachable graph | 0 |

Generated serializer replay PASS for the principal group and all four independent selected-callback groups. The latter each contain one root, with respectively 9/6/6/6 distinct local indices and 43/34/24/24 instructions, zero roots outside the observed graph.

Historical diagnostic on rebased i190-b 29a246ed8 used a different, 428-line Scanner source (main Scanner was 281 lines at investigation). It reported 5888 physical roots, 68338 locals, 472213 instructions, 5805 roots outside the observed graph, and overflow at unsigned-short local ID 65536 during serializer traversal. See [PLAT083 root graph evidence](https://github.com/guillermomolina/protos/issues/1241#issuecomment-7431829706). These counts are not an identical-input BEFORE/AFTER comparison; do not claim a measured reduction percentage, runtime speedup, or proof of arbitrary dead code. The graph follows explicit observed root/plan/cell references; local indices are not exact serialized local-allocation event counts. Serializer callbacks use placeholder bytes, not a reconstructible artifact.

## Acceptance

- Initial clean test invocation: 13 of 14 passed; the sole failure was a Boolean fixture that did not actually repeat a plan-cell operand. The test-only correction retained Boolean structural and semantic checks and required repeated references in Scanner and nested fixtures at depths 1–4. A prior unclean invocation failed during JUnit extension discovery due to a stale branch-specific provider registration; clean compilation resolved it.
- Final owner-executed focal selection: 782 tests, 0 failures, 0 errors, 1 skipped (781 passed); final make check-all PASS and clean git diff --check reported. Coverage includes repeated nested control/Closure emission, distinct definitions, source/tag reparse and serializer replay identity, captures, defaults, ReturnHome, method home, custom receivers, suspension, Context isolation, and specialized paths. No new cancellation-specific fixture; existing regression coverage retained. No independent rerun or timing benchmark claimed.
- [Final pull_request CI 47492771852](https://github.com/guillermomolina/protos/actions/runs/47492771852): completed success, 07:11:29–07:32:34 UTC (21m05s); [protos-pr-exhaustive](https://github.com/guillermomolina/protos/actions/runs/47492771852/job/145594600988) success. All 20 reported jobs succeeded, including prepare, compilerability, four Java parallel partitions, Java serial, Core and all-libraries plans and eight suite shards, foreign providers, Native Image and aggregate. Earlier PR runs are superseded by this final head. The integrated tree equals the final PR-head tree. [Post-merge push CI 47494977008](https://github.com/guillermomolina/protos/actions/runs/47494977008) in progress at inspection; no post-merge success asserted.

## Disposition

PERF061 is integrated and the leaf issue was automatically closed by the merged PR. Retain closure for the independently published general compiler fix. [PLAT083 #1241](https://github.com/guillermomolina/protos/issues/1241) and [I190 #1249](https://github.com/guillermomolina/protos/issues/1249) remain open: integrate the fix into i190-b and repeat the real Scanner and inventory traversal on that exact source revision; full bootstrap artifact reconstruction and deserialization remain separate gates. The historical i190-b overflow is not yet independently revalidated on that branch. No new decision or release asserted.
