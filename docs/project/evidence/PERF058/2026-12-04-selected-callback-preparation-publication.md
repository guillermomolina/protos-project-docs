# PERF058 — Selected callback preparation publication and evidence

Date: 2026-12-04.

## Publication

- Work item: [PERF058 #1287](https://github.com/guillermomolina/protos/issues/1287).
- PROTOS_REVISION: [907e5b8329cc0fa3048b02acb49ad3e73935b4c2](https://github.com/guillermomolina/protos/commit/907e5b8329cc0fa3048b02acb49ad3e73935b4c2).
- Source version: 0.4.284-SNAPSHOT; no distributed release asserted.
- Commit: PERF058: Prepare selected callback execution plans during compilation.

The published change modifies ProtosSelectedCallbackPlan.java, CanonicalToBytecodeLowerer.java, adds ProtosPerf058SelectedCallbackPreparationTest.java, and advances pom.xml and CHANGELOG.md. It prepares standalone selected callback code during compilation, removes the first-materialization synchronization and semantic lowering, and shares the selected-plan identity map across standalone child compilers of a compilation unit and builder replay. Fresh Closure creation remains deferred, with invocation captures by reference. Existing specialized operations, root grouping, ABI and Context ownership are preserved; no new production Java class, operation or normative specification change. The new test retains the required license notice.

The release-aligned precedent is GraalPy 25.6.5.1 [RootNodeCompiler.emitMakeFunction](https://github.com/oracle/graalpython/blob/graal-25.6.5.1/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/compiler/bytecode_dsl/RootNodeCompiler.java#L4799-L4846), compileRootNode (lines 528–621) and shared compiler context; [BytecodeDSLCodeUnit](https://github.com/oracle/graalpython/blob/graal-25.6.5.1/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/bytecode_dsl/BytecodeDSLCodeUnit.java) separates prepared code from runtime function instances. RootNodeCompiler documents legitimate AST/compiler retention via BytecodeParser replay. This does not imply identical memory costs or identical capture/default semantics.

## Validation

Maintainer-supplied focal results: initial 140 tests across PERF025 inline preparation and lazy activation, PERF026B1, PERF045, PERF058, PERF013 and PERF053: 139 passed, one new fixture failed because it did not enter the intended inline path. Test-only fixture correction reused the existing context-observer form; final PERF058 rerun 9/9, zero failures/errors/skips, BUILD SUCCESS. The other 131 passed unchanged; cumulative 140/140, not a single all-green run. The nested preparation test requires two distinct plans for two definitions across the reachable standalone groups, including replay. Maintainer confirmed clean git diff --check, all local tests passing and push. Full integrated transcript was not supplied; no independent local execution is claimed. Remote [CI run 47344846455](https://github.com/guillermomolina/protos/actions/runs/47344846455) was pending at inspection.

## Targeted comparative JVM probe

Baseline [3ec91f914328067144e6dacdf3a05a8b1472a96c](https://github.com/guillermomolina/protos/commit/3ec91f914328067144e6dacdf3a05a8b1472a96c), candidate pre-publication working tree corresponding to the published production delta. Baseline compiled only the two original production classes into an isolated classpath overlay; class origins confirmed. Same remaining runtime and generated DSL classes. GraalVM CE 25.6.5.1, JDK 25.0.5.1, 256 MiB initial / 1024 MiB maximum heap, 32 warmup iterations and 128 samples per scenario, one JVM per scenario. All four scenarios returned expected value 8 and PASS. No benchmark rerun.

| Scenario | Lowering median / p90 (us) | First execution median / p90 (us) | Bootstrap (ms) | Estimated heap delta per retained root compiled / executed (B) |
| --- | ---: | ---: | ---: | ---: |
| Baseline Boolean | 495.705 / 805.550 | 172.290 / 271.799 | 504.692 | 19969.8 / 22407.4 |
| Candidate Boolean | 470.205 / 572.160 | 158.580 / 220.030 | 520.700 | 28552.8 / 30999.8 |
| Baseline custom | 529.785 / 748.490 | 442.484 / 582.790 | 446.639 | 20032.0 / 34028.3 |
| Candidate custom | 452.055 / 585.229 | 316.805 / 441.060 | 495.166 | 28754.6 / 34419.3 |

One holder per scenario. Prepared count before/after execution: baseline Boolean 0/0; candidate Boolean 1/1; baseline custom 0/1; candidate custom 1/1. This is direct evidence of moving semantic preparation out of first materialization.

First-execution median changes: Boolean -8.0%, custom -28.4%. Estimated post-execution heap delta per retained root: Boolean +38.3%, custom +1.1%; pre-execution +43.0% and +43.5%. Heap estimates use heap-used differences after three explicit GC requests per phase and retained root reachability, not exact retained-object sizes. First execution includes program execution, not solely materialization. Bootstrap and lowering timings are noisy single-process comparisons; no causal application-wide speedup, memory regression estimate, Native Image timing or steady-state throughput claim. The changelog correctly makes no established general performance claim; this record preserves the bounded probe observations.

## Disposition and remaining scope

Maintainer accepted final validation and published the selected-callback slice after discussing the memory tradeoff. Close the published work without a review holding state; the original broader goal is not fully achieved. Direct/indirect canonical AST and binding analysis retention, supported DSL replay, cross-Context reconstruction and code-only metadata separation remain unchanged. Preserve these as deferred follow-up requirements coordinated with [PLAT083 #1241](https://github.com/guillermomolina/protos/issues/1241) and [I190 #1249](https://github.com/guillermomolina/protos/issues/1249), rather than duplicating their serialization infrastructure. Existing decision and technical ratification gates remain in force; this record neither approves a new architecture nor declares broader runtime AST elimination complete. Reassess independently schedulable general runtime work after the code representation gate; retain the memory tradeoff as an explicit acceptance input.
