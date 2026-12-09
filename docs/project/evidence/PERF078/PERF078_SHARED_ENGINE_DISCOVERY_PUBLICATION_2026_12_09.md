# PERF078 — Shared Engine ownership during Test Tool discovery

Publication evidence, 2026-12-09. Non-normative; live coordination remains in the product repository.

## Publication identity

- [PERF078 #1429](https://github.com/guillermomolina/protos/issues/1429).
- [PR #1431](https://github.com/guillermomolina/protos/pull/1431), merged 2026-12-09 07:28:13 UTC.
- PROTOS_REVISION: [e59cdf750d4715aa9e4deb3c14985329fc5653f2](https://github.com/guillermomolina/protos/commit/e59cdf750d4715aa9e4deb3c14985329fc5653f2).
- Measured implementation commit: [e4c839db75a00343a876d68754573a702b4bc260](https://github.com/guillermomolina/protos/commit/e4c839db75a00343a876d68754573a702b4bc260); measurements preceded the commit, on the owner's working-tree candidate.
- Final validated PR head: [33ee4f0946606edeb3e55e6ab9c0b941db287971](https://github.com/guillermomolina/protos/commit/33ee4f0946606edeb3e55e6ab9c0b941db287971).
- Tested and published Git tree SHA: `5c598a004fb3fd7ac4177dfc20465439c1790fb7` (both commit trees independently read).
- Measurement baseline: [f706f6b9725f87493138831e60461f1d77c61202](https://github.com/guillermomolina/protos/commit/f706f6b9725f87493138831e60461f1d77c61202), Protos 0.4.286-SNAPSHOT, GraalVM 25.6.5.1.
- Owner-supplied candidate patch SHA-256: `ea5cd5cb003ea6f6f8eff1bb3ddd14e20322724ca8e3ea3bc455bf64ad0e9df3`.
- Recorded baseline/candidate unshaded JAR SHA-256: `9922f4eb7705e6cb9d2dda312d041919e20812aebced7b6709983d93f30eab50` / `d2374c69b55314724cc2c39ca6d255bd691725566cf380b2bd5f1b2b715d12c4`. These hashes identify the archived checksum entries, not independent proof of the launcher-selected shaded artifact.
- The final PR correction changes only one source-string assertion in ProtosA4B3ModuleProcessHostingTest. No production difference between the two PR commits. No per-PR version bump; pending fragment changelog/pending/PERF078.md.

## Engineering result

The initial diagnosis arose in [I190's experimental frontend JFR](https://github.com/guillermomolina/protos/issues/1249#issuecomment-7510407555). The redundant parsing was then independently confirmed on main with the Java recognizers still present. The optimization is independent of the experimental frontend and applies the already integrated [PLAT084 #1366](https://github.com/guillermomolina/protos/issues/1366) executable ownership policy.

Discovery now receives the invocation's existing RuntimeHost. Declaration/bootstrap, private helper imports and projection use explicitly selected, short-lived Contexts on its Engine. Independent per-source Prelude, numeric factory and module/activation state are preserved; the Contexts themselves are not pooled. The existing Context accounting and deterministic closure mechanism covers discovery. The projection Source is retained per installation. Existing admitted-source and ordinary Truffle source caching are reused; no additional cache, Engine, Java class or dispatch infrastructure is introduced. Ordinary hosted Process and deliberately unhosted harness routes remain intact; no discovery fallback to the implicit Engine route. Repository and external-project resolver policies remain distinct and converge on the same hosting mechanism.

Six production classes changed: ProtosPolyglotRuntimeHost, ProtosCanonicalInitialModuleExecution, ProtosModuleRuntime, ProtosTestLogicalCaseDiscoveryFacility, ProtosTestToolAsyncExecutionScope and ProtosCli. No lexer/parser, lowering, Bytecode DSL, guest primitive, normative specification or Core library changes. Per-source Context consolidation is not part of this slice.

Verified hosting, initialization, executable sharing and Source-reuse precedents are pinned to GraalPy revision `8315e7d6ba8203d81e1c444400f2644b2793e406`: [launcher multi-Context Engine selection](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python.shell/src/com/oracle/graal/python/shell/GraalPythonMain.java#L918-L924), [ContextInitSharedEngineBenchmark lifecycle](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python.benchmarks/java/com/oracle/graal/python/benchmarks/jmh/ContextInitSharedEngineBenchmark.java#L68-L92), [explicit Context selection](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python.test.integration/src/com/oracle/graal/python/test/integration/engine/SharedEngineMultithreadingTestBase.java#L134-L153), [Source reuse](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python.benchmarks/java/com/oracle/graal/python/benchmarks/JavaBenchmarkDriver.java#L149-L248), [module initialization and execution](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/builtins/Python3Core.java#L1381-L1388). Protos-specific signature changes route to existing operations, not a new module algorithm.

## Controlled workload and observations

Owner-provided archives: perf078-baseline.tar.gz, perf078-source-cache.tar.gz, perf078-candidate.tar.gz. The commands were `PROTOS_REPOSITORY_TEST_SCOPE=core bin/protos test --list-cases` and `PROTOS_REPOSITORY_TEST_SCOPE=core bin/protos test --jobs 8`, timed by /usr/bin/time -v. Separate JFR and source-cache-detail runs used the same listing workload. The archive comparison was performed independently; the original baseline directory was no longer present for the owner's candidate cmp command. All five candidate plans and the archived baseline plans are byte-identical (568738 bytes): SHA-256 `bfa99df2c7ee4d1d6067d11076f24b26b911123dd90d65cae035e38d05e65da2`. 1614 Cases, 220 source associations with Cases, 17 Core groups.

| Metric | Baseline | Candidate | Change |
| --- | ---: | ---: | ---: |
| Uninstrumented discovery wall time (s), individual runs | 17.98, 20.29 | 13.19, 13.72, 13.94 | All candidate runs faster |
| Discovery mean wall time (s) | 19.135 | 13.6167 | -28.8% |
| Core with 8 jobs wall time (s) | 28.58 | 20.99 | -26.6% |
| Core user / system time (s) | 262.42 / 8.93 | 229.25 / 8.56 | Lower |
| Core maximum RSS (KiB) | 1716148 | 1784032 | +4.0% |
| Traced discovery wall time (s) | 16.77 | 12.90 | -23.1% |
| JFR discovery wall time (s) | 18.53 | 13.27 | -28.4% |
| Engines observed parsing sources | 662 | 2 | -660 |
| Source-cache misses (source parse events) | 3248 | 388 | -88.1% |
| Exclusive / shared parse events | 3132 / 116 | 45 / 343 | |
| Truffle-reported cumulative parse time (ms) | 5047 | 2088 | -58.6% |
| Source-cache evictions | 74 | 1 | |
| Source-cache hits observed | 0 | 219 | Projection reuse |
| JFR estimated weighted allocations (GiB) | 4.89 | 2.19 | -55.3% |
| JFR GC events | 42 | 21 | |
| JFR Truffle machine-compilation events | 148 | 154 | Not source parse events |

Baseline trace: 13 repeated source-name/hash keys each parsed across 220 Engines; 2847 redundant candidates among those keys. Candidate trace has no repeated source-name/hash key among its 388 misses. The 219 projection hits use the same CallTarget. Trace Engine IDs count only Engines with observable events, not every creation; names are truncated and hashes are 32-bit, so the trace is not a collision-proof identity test. Physical identity is separately covered by the focused tests. The Protos-owned admitted-source cache can satisfy requests without a Truffle trace hit. ParseTime is cumulative, not a measured wall-time partition. The two remaining observed Engines are the session and the bootstrap Engine; no claim that bootstrap state itself is shared.

JFR stack-based estimates are inclusive, overlapping, and sampled, with many truncated stacks; the reduction in estimated lowering allocation share from 49.12% to 13.78% is consistent with avoided redundant work, not an exact allocation accounting. Native/JVM machine compilation is not the same metric as source parsing. Peak discovery RSS averaged approximately 7.3% higher; attribution to retained executable state is plausible but not established. Measurements are sequential, not randomized or interleaved, with two baseline and three candidate uninstrumented listing runs; the complete Core comparison is one run per revision. No general throughput or installed Native speedup is asserted.

## Validation and correction history

| Check | Result | Provenance |
| --- | --- | --- |
| Focused Java tests | 329/329 across initial clean and corrected runs | Owner Maven logs; one test-only activation reuse correction |
| Physical shared executable identity and independent host/layer boundaries | 24/24 | ProtosSharedEngineExecutableOwnershipTest |
| Canonical initial module execution | 9/9 | ProtosCanonicalInitialModuleExecutionTest |
| Discovery facility | 10/10 | ProtosTestLogicalCaseDiscoveryFacilityTest after correction |
| Local Java smoke | 40/40 | Owner make check-all |
| Core | 1614/1614 | Owner candidate and make check-all |
| Local make check-all | PASS, exit 0 | Owner terminal; static guards and native runtime compilation analysis passed |
| Initial PR FULL run | FAIL: 18/20 jobs, one stale structural assertion and dependent aggregate | [Run 48248038390](https://github.com/guillermomolina/protos/actions/runs/48248038390) |
| Final PR FULL run | PASS: 20/20 jobs | [Run 48250326796](https://github.com/guillermomolina/protos/actions/runs/48250326796) |
| Required exhaustive aggregate | PASS | [Job 148124703174](https://github.com/guillermomolina/protos/actions/runs/48250326796/job/148124703174) |
| Native Image | PASS | [Job 148120290634](https://github.com/guillermomolina/protos/actions/runs/48250326796/job/148120290634) |

The first local incremental run hit duplicate optional Core resources during Engine startup; a clean build removed that failure. The remaining focal error was a test reusing an activation already bound to another Task, corrected by using a fresh activation of the same Prelude. The first remote run failed solely because an existing architecture guard matched the old two-argument module execution signature; the correction updated the expected three-argument call without weakening the remaining guard or changing production. The final candidate passed the complete remote gate.

Coverage includes exact helper CallTarget reuse, source identity/invalidation, Context caller restoration, independent numeric factories and mutable imported module/Closure state, cyclic initial publication, failure/cancellation behavior through existing routes, authority-free discovery and deterministic closure, external project and repository discovery, exact Case plan/selection/sharding and execution regressions. Independent per-Case execution and some public CLI authority/state cases rely on existing tests and facility coverage rather than new dedicated CLI cases.

## Disposition

PERF078 is independently integrated and its measured main performance objective is satisfied. No new normative decision, follow-up implementation slice, or Context consolidation is required for closure. I190 remains open/blocked under its own existing decision and performance gates. The published improvement is available for human-executed synchronization of the experimental branch; its residual intrinsic frontend cost must be measured independently after synchronization. No I190 acceptance, merge, or release is implied.
