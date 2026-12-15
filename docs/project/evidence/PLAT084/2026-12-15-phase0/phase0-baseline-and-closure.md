# PLAT084 — Phase 0 baseline and closure proposal

**Date:** 2026-12-15

**Scope:** research only; no production edits, version changes, branch creation, issue mutation or full test suite.

**Disposition:** baseline acquisition complete; closure proposed with explicit limitations and pre-existing strict compilation failure. Phase 1 requires approval. This is not a certification of a green product or of all causal hypotheses.

## 1. Immutable identity

| Component | Revision / version |
|---|---|
| Product `main` | `aea615670e90a4367202c060276f34240d24eeee` |
| Benchmark harness | `b2fe3a05502613cf9bf524ebcd472fb2e8c1b1fb` |
| Product version | `0.4.296-SNAPSHOT` |
| GraalVM / Truffle | CE 25.6.5.1+2.1 / 25.6.5.1 |
| Java / Maven | 25.0.5.1 / 3.9.9 |
| Truffle/Graal source | `db58d6521e3030e12eb3a26bfb1a92f0123c6de9` |
| GraalPy | 25.6.5.1 / `8315e7d6ba8203d81e1c444400f2644b2793e406` |
| GraalJS stable | 25.6.5.1 / `0d3eadf1b4d495a8860f0cc28a120d6ae694b922` |
| TruffleRuby | 40.0.0, separate GraalVM 25.3.4.1 toolchain / `9c129173b0a6ee918ad60952f9216df99af4634b` |
| FastR reference | `f9d9199e51b371f076b19456933ee395d28360bf` |
| GraalJS development Bytecode DSL reference | `9d3df3bf885faf268185587bb6c1de268c46fa91` |
| Pkl reference | `fd141d3d8636cc4e1216a07dd572b07d7907bfd2` |
| CPU | Intel Xeon Platinum 8362, 16 logical CPUs; measurements pinned to CPU 0 |
| Product build | Oracle Linux 10.3, x86-64 devcontainer |

Product identity and clean working tree were checked at acquisition and after the batches. Java compilation regenerated the module (563 sources, 27.260 s); `make toolchain` passed with zero drift. The 65 generated sources are backed by the post-build manifest, not by a detached earlier source archive. The native analysis was run against the package prepared by the BCI/PE gate. The supplied artifacts are not a native executable runtime acceptance run.

The previous experimental branch `plat084-caller-demand-convergence` at `8febd8fbf8121299a90c756898cca65792b5078f` is historical evidence only. The previous report used `1713ca1038cce5ae70138b6ab81d333f66cfc816`; original research used `72c15ee12a68aafcd237cb15abd7de191305567b`. Do not cherry-pick or treat the experimental branch as a new base. Recheck current main and affected sources before any future implementation.

## 2. Evidence manifest

Archives below are the supplied local evidence, with SHA-256 calculated from their received bytes. The archive identity does not imply every assertion in its contents is independently verified. Raw graphs omitted from compact archives remain on the execution host.

| Batch | Archive | SHA-256 |
|---|---|---|
| 1: toolchain/generated | `plat084-phase0-aea615670e90-20261215T080338277976917Z.tar.gz` | `7660ec055ac8c4f0d92c3689afb6c0758e8523c5d7b08d38fcbb04d52fddc7d0` |
| 2: timing/correctness | `plat084-phase0-aea615670e90-20261215T080708862367042Z.tar.gz` | `9d744fc628e82123d7881fde6afdb989b94c634b72820d1c7e28c96f9e59153e` |
| 3: rejected setup | `plat084-phase0-graphs-aea615670e90-20261215T083215098865572Z-compact.tar.gz` | `70a1f7369925f836136ddf25a9f39e44abbc5169b83c0eff788feaf759eff59c` |
| 3-R1: graphs | `plat084-phase0-graphs-r1-aea615670e90-20261215T083405722496225Z-compact.tar.gz` | `0c2575f731b237854cab6149fae3fe3a6d1cc3492029498fbf239946181831f1` |
| 4: isolation | `plat084-phase0-compilation-isolation-aea615670e90-20261215T095335043944496Z.tar.gz` | `66c4214005708aae7e73b54b23e1360e67ae06b02f3afbfa8ad8602a988760ce` |
| 5: extended diagnostics | `plat084-phase0-mature-aea615670e90-20261215T103257961258113Z.tar.gz` | `38c631c142f415674f99bee2a5b900c3956948fe4063dff18ef4c48506ab8308` |
| 6: BCI/PE | `plat084-phase0-strict-aea615670e90-20261215T105612401231730Z-compact.tar.gz` | `535be0339d39d6934cc1825f97e759b3642e313f9ace21ac8bf9de89d636fa64` |
| 6-R1: native/strict | `plat084-phase0-strict-r1-aea615670e90-20261215T110451494291119Z-compact.tar.gz` | `0952fa7f0c728cc2ab4e9648afb38a6b95df64d707cb3ccbfdcb7f969151bfb0` |

Earlier strict attempt executed in the benchmark checkout was correctly rejected by identity checks. Batch 3 initially pre-created a log inside the harness-owned output directory and all captures were rejected; its corrected run kept logs outside those directories. Batch 4 used a zero-length warmup for four synchronous diagnostic runs, which violates diagnostic completeness even though the recorded compiler events are usable. Batch 6 first used a report path outside the Native Image gate's required directory and an overbroad test-source selection. Batch 6-R1 corrected both setup errors. The final orchestration exit is not the strict gate result; the latter is recorded separately in `truffle-status.json` and `truffle/gate-report.json`.

## 3. Generated-code inventory and structural findings

See [generated-code-inventory.md](generated-code-inventory.md) for all 65 paths, sizes, line counts, hashes, lexical pattern counts and selected generated entry points. Total 13,207,607 bytes and 221,475 lines; `ProtosBytecodeRootNodeGen.java` alone is 11,566,747 bytes / 196,174 lines. 64 files are identical before and after the rebuild; the numeric selection generated class differs. The root generator output itself is identical, despite a source change to the original root. A line count is not a PE graph measurement.

| Area | Demonstrated structural evidence | Limit |
|---|---|---|
| Local tags | Cached variants `setCachedLocalTagInternal` at generated lines 16123 and 25924: write tag, report replacement, replace and invalidate `stableTagsAssumption_`. The setter call paths include StoreLocal slow paths, typed/generic accessors and `setLocalValueImpl`. | Does not establish which binding changed in the historical candidate. Do not bypass standard invalidation. |
| Primitives | `boxingEliminationTypes = {long.class, double.class}` at current root line 173. Generated `specializeSlotTag` at 16322/26123 has Long/Double branches; other values use object representation. | Boolean objects need not allocate per operation. Actual surviving allocations are unproven. |
| Captures | Current root lines 1102–1225; generated CreateCell, LoadCapturedCell, LoadCell, StoreCell, StoreCellFromLocal, CaptureClosureCells. Cells and cell arrays remain; generic object-valued load/store. | A frame-based replacement is not yet demonstrated equivalent, especially for dynamic binding presence and P. |
| Dispatch | Generated `FunctionDirectInvokeNodeGen` / `FunctionIndirectInvokeNodeGen` at 2179 / 2304 in `ProtosFunctionCallDispatchersFactory.java`; original classes at 1620 / 1689; effective builtin root check at 1649. | Separate dispatch paths are structural evidence, not proof of duplicate work on all calls. |
| Lexical selection | `ProtosLexicalSelectionNode.java` cached/shared owner reads at 262/371; generated owner specializations exist. Compiler emits sharing warnings. | Cache sharing must be measured and preserve state ownership. |
| Continuation | `ContinuationRootNodeImpl` at 164102; execute at 164117. Generated resume carries parent frame and input, validates frame descriptor, reconciles tags, and handles frame restoration and virtual execution. | Confirm which custom recovery paths can be removed without changing semantics. |
| Callback | `ResetInlineCallbackLocals` at generated 165199; original inline callback support around 1375–1505; closure and loop histograms exercise cell and reset operations. | Neither operation frequency nor source size proves allocation or performance causality. |
| BCI/OSR | Two cached dispatches, generated OSR entries at 15834/25633, BCI guard records 558 transitions, 556 proven and 2 dynamic. | BCI proof is not proof of all compilation modes or all roots. |
| Reparse/splitting | Generated `cloneUninitialized` and `reparse` paths; `BytecodeRootNodesImpl` at 163509; `Builder` at 40268. | Cross-root accessor, split, reparse and retained-frame behavior must be established experimentally in Phase 1. |
| Numeric selection | PERF080 current original frozen primitive methods at 96/105; generated calls at 81/82 and 112–127, among others. | Do not assume recognition or dynamic dispatch overhead was eliminated globally. |

The per-file lexical index is a navigation aid, not a proof of every guard, specialization transition, allocation or boundary. A complete semantic audit of every generated path has not been certified. The remaining relevant paths are assigned to the corresponding viability/implementation subphases in the reconciliation matrix.

## 4. Quantitative baseline

### 4.1 Correctness and reference measurements

Seven workloads × four languages: 28 correctness runs and 28 valid reference timing records. Reference policy: one invocation per sample; 60 warmup and 10 steady samples for these workloads; cold is the first guest invocation after setup, not process startup. The harness selects the minimum observed steady sample; medians and MAD below are complementary statistics. Protos uses canonical surface, peers executable-value. Ruby has a distinct toolchain. These numbers characterize the supplied run, not a confidence interval across fresh JVMs.

| Workload | Language | Cold ms | Steady minimum µs | Steady median µs | MAD µs | Maximum µs |
|---|---|---:|---:|---:|---:|---:|
| method-call | protos | 446.727 | 26.782 | 35.645 | 3.388 | 45.257 |
| method-call | python | 108.277 | 29.338 | 36.025 | 6.094 | 258.324 |
| method-call | js | 233.476 | 26.809 | 29.698 | 1.373 | 42.259 |
| method-call | ruby | 10.828 | 20.415 | 21.560 | 0.870 | 35.625 |
| bubble-sort | protos | 331.475 | 41.052 | 45.721 | 2.385 | 71.876 |
| bubble-sort | python | 145.957 | 24.892 | 26.369 | 1.385 | 2901.874 |
| bubble-sort | js | 131.935 | 34.185 | 34.850 | 0.428 | 35.486 |
| bubble-sort | ruby | 34.587 | 16.976 | 18.002 | 0.420 | 6620.430 |
| array-iteration-callback | protos | 130.553 | 358.067 | 391.229 | 19.933 | 4356.073 |
| array-iteration-callback | python | 31.834 | 481.236 | 747.238 | 209.472 | 4230.292 |
| array-iteration-callback | js | 48.146 | 355.158 | 365.048 | 9.466 | 6350.145 |
| array-iteration-callback | ruby | 1.568 | 667.676 | 3525.276 | 2776.969 | 6544.269 |
| array-iteration-for | protos | 140.463 | 372.342 | 405.935 | 32.618 | 6864.995 |
| array-iteration-for | python | 36.411 | 396.335 | 417.483 | 13.441 | 9259.617 |
| array-iteration-for | js | 36.068 | 278.172 | 286.874 | 7.963 | 6806.116 |
| array-iteration-for | ruby | 7.122 | 256.212 | 2321.392 | 2053.488 | 6653.965 |
| integer-mixing-loop | protos | 942.944 | 346.928 | 603.365 | 188.311 | 3380.489 |
| integer-mixing-loop | python | 487.602 | 540.353 | 586.702 | 26.553 | 6567.304 |
| integer-mixing-loop | js | 613.725 | 5174.099 | 7370.012 | 2189.987 | 16964.218 |
| integer-mixing-loop | ruby | 262.330 | 168.747 | 180.972 | 7.974 | 201.741 |
| integer-mixing-loop-staged | protos | 890.559 | 504.116 | 578.983 | 72.389 | 9266.337 |
| integer-mixing-loop-staged | python | 438.287 | 192.595 | 212.206 | 17.962 | 373.332 |
| integer-mixing-loop-staged | js | 644.025 | 5180.814 | 5277.822 | 72.165 | 8084.797 |
| integer-mixing-loop-staged | ruby | 275.330 | 285.393 | 315.870 | 15.176 | 857.154 |
| integer-mixing-closure | protos | 1265.269 | 2423.624 | 8513.479 | 136.426 | 12667.012 |
| integer-mixing-closure | python | 449.719 | 273.346 | 330.474 | 27.172 | 12037.618 |
| integer-mixing-closure | js | 727.923 | 11769.958 | 17499.195 | 2749.304 | 27360.626 |
| integer-mixing-closure | ruby | 323.282 | 200.287 | 224.274 | 8.226 | 6501.427 |

### 4.2 Extended diagnostics (not reference-eligible)

The 12 valid diagnostics have 2,000 warmup + 100 steady invocations each. Background profile retains natural thresholds/OSR; synchronous profile disables OSR and uses fixed thresholds 100/1000. Both enable detailed compilation tracing; no IGV dump. CPU 0. The number of calls alone does not establish JIT maturity. All values below are µs per invocation.

| Workload | Language | Profile | Median | MAD | Min | Max | Last 50 median |
|---|---|---|---:|---:|---:|---:|---:|
| integer-mixing-closure | protos | natural-background | 313.771 | 15.002 | 290.578 | 11145.612 | 314.356 |
| integer-mixing-closure | python | natural-background | 282.777 | 10.103 | 232.497 | 373.527 | 279.928 |
| integer-mixing-closure | protos | sync-fixed | 275.897 | 8.095 | 257.729 | 2642.644 | 276.803 |
| integer-mixing-closure | python | sync-fixed | 247.173 | 10.245 | 215.105 | 320.041 | 246.433 |
| integer-mixing-loop | protos | natural-background | 68.356 | 3.862 | 58.597 | 2675.694 | 66.266 |
| integer-mixing-loop | python | natural-background | 49.754 | 0.658 | 48.524 | 118.869 | 49.969 |
| integer-mixing-loop | protos | sync-fixed | 49.999 | 0.468 | 48.471 | 60.416 | 49.880 |
| integer-mixing-loop | python | sync-fixed | 50.210 | 0.710 | 47.937 | 74.306 | 50.005 |
| integer-mixing-loop-staged | protos | natural-background | 157.927 | 12.492 | 130.185 | 7680.917 | 156.196 |
| integer-mixing-loop-staged | python | natural-background | 182.449 | 10.805 | 135.975 | 278.188 | 182.272 |
| integer-mixing-loop-staged | protos | sync-fixed | 66.037 | 1.226 | 60.393 | 104.247 | 65.576 |
| integer-mixing-loop-staged | python | sync-fixed | 151.683 | 8.400 | 106.692 | 205.314 | 143.043 |

Closure reference median 8.513479 ms; extended background 0.313771 ms; synchronous 0.275898 ms. This is not a code improvement: the same product runs under different conditions. The synchronous loop is essentially at parity with GraalPy, the staged loop is faster in that profile, and closure is 11.62% slower. Within each language closure is 5.52× the loop in Protos and 4.92× in GraalPy; closure-related cost is not exclusive to Protos.

### 4.3 Bytecode and graph capture

8/8 bytecode captures; 16/16 cold graph captures, analyses and summaries, covering four workloads (bubble-sort, loop, staged, closure), Protos and GraalPy, both tiers, all observed compiled roots. Cold capture uses synchronous compilation, fixed thresholds, OSR disabled, TraceNodeExpansion and IGV dumps. It has no reference timing eligibility and no interpreted-root coverage guarantee. The inner closure `a074d09a43f74814` was absent from successful compiled-root census in both Protos dump captures. Raw trace shows OOM (`Required array length 1275068416 + 1275068416 is too large`). The outer closure `974e8cb0a7a051e8` is available. The capture PASS is not a compilation PASS for the missing root.

| Workload | Protos bytecode count | GraalPy bytecode count |
|---|---:|---:|
| Loop | 172.466 M | 92.561 M |
| Staged | 177.430 M | 125.708 M |
| Closure | 176.758 M | 108.178 M |
| Bubble sort | 12.447 M | 7.077 M |

The inner closure accounts for 175,355,392 of 176,758,092 Protos counted operations (99.21%); `LoadCell` 16,547,840; `CreateCell` and `StoreCell` 1,654,784 each; `ResetInlineCallbackLocals` 1,654,784. The ordinary loop also has 14,970,624 LoadCell operations. GraalPy closure uses LoadCell as well (13,238,272 in rounds). Counts are instrumented execution totals, not equivalent instruction costs or allocation rates.

### 4.4 Compilation isolation and structural cost

With no dump, the inner closure compiles in both tiers. The experiment with expansion but no dump also succeeds. The OOM is strongly associated with dumping; no exact stack attribution yet. Do not treat it as an intrinsic failure of the closure. The synchronous and expansion diagnostic runs with warmup=0 retained usable compilation logs but are not admitted as complete diagnostic measurements. Extended diagnostics repair that configuration.

| Synchronous Tier 2 | Protos | GraalPy |
|---|---:|---:|
| Inner closure compile time | 202 ms | 48 ms |
| Inner closure trace IR counters | 1,302 / 2,427 | 361 / 742 |
| Inner closure code bytes | 13,507 | 4,598 |
| Outer function compile time | 1,121 ms | 89 ms |
| Outer function trace IR counters | 1,549 / 13,158 | 589 / 1,933 |
| Outer function code bytes | 71,561 | 9,638 |

Two inlining occurrences of the inner closure are reported inside the outer Protos root. Redundancy is a hypothesis, not an established semantic equivalence. The outer Tier 2 code is 7.42× the Python code size and takes 12.60× the compilation time in this diagnostic. The inner closure reaches Tier 2 in extended background runs, but outer closure Tier 2 and Polyglot adapter Tier 1 are cancelled when the engine closes. Do not claim complete background maturity.

In the six extended Protos diagnostics, the trace has 23 completed compilations and no recorded invalidations/deoptimizations/failures; GraalPy has 82 completions, 10 invalidations, 26 deoptimizations, no recorded failures. Scope includes setup/adapter roots; counts are not efficiency scores. No `local tags updated` in these Protos traces; this does not refute historical local-tag invalidations or invalidations in other strict runs. BCI proof run and strict run do contain other deoptimizations.

### 4.5 Memory scope

The extended diagnostics record thread CPU, context switches and GC sample deltas. They do not establish heap retention, per-binding allocation rate, post-escape allocation survival, or a full memory profile. Selected PE graph node/alloc counts are available for captured compiled units; the missing inner closure graph is not silently replaced by the outer graph. Retention and allocations are explicit Phase 1/implementation acceptance dimensions, not measured improvements in Phase 0.

## 5. Final validation baseline

| Gate | Result |
|---|---|
| Toolchain | PASS, drift 0 |
| Java compile | PASS |
| BCI/PE static | PASS, 558 transitions / 556 proven / 2 dynamic / 0 risk / 0 unknown |
| BCI/PE real compilation | PASS, 18 completed compilations, no permanent failures |
| Native gate tool tests | PASS, 128 tests |
| Native runtime compilation analysis | PASS, strict inventory and call tree complete |
| Native blocklist / neverPartOfCompilation | 0 / 0 |
| Runtime compilation candidates | 4,437 |
| Focal case plan | 12 admitted files, 0 rejected, 81 cases |
| Strict synchronous | FAIL; 6 completed compilations, 2 primary failure records, exit 255 |
| Strict background | FAIL; 23 completed compilations, 2 primary failure records, 198 shutdown cascade records, exit 255 |
| Semantic completion under strict gate | NOT ESTABLISHED; no final Test Tool summary in either mode |

The native strict phase completed in a Maven build of 42.833 s. No diagnostic graph phase was needed. No full guest suite was executed. `truffle-status.json` records actual gate exit 1 despite outer orchestration exit 0.

### 5.1 New primary strict failure: recognition dispatch

Current source: [ProtosStandardRecognition.java:39–95](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/protocols/values/ProtosStandardRecognition.java#L39-L95). `Body` stores an owner and `Predicate<Object> member`; `recognize` checks owner and count, then invokes `member.test(value)` at line 64. `RecognizesNode.doRecognizes` at 84–95 calls it using frame arguments. Generated `ProtosStandardRecognitionFactory.java:79` reaches it. Trace: `ProtosBuiltinCallRootNode.executeBody:195`, `execute:135`.

Both modes fail on `Partial evaluation could not inline the virtual runtime call Interface to HotSpotMethod<Predicate.test(Object)>`. The first attempt and retry are two recorded failures, not two independent defects. The gate classifies the 198 background cascade failures as shutdown consequences. No PE constant or other permanent primary failure was reported before abort; that is not proof that no other failure exists. Root identity is process-local (id 613 in both), not a globally stable semantic root. The source and runtime stack establish the cause of the warning, not yet the exact predicate identities or complete reason devirtualization fails after profile change. It must be handled as a pre-existing acceptance defect, not as evidence of new PLAT084 production regression.

A resolution must preserve exact owner, arity, error and shared-executable/context semantics. Identify the actual predicates and installation paths, and an exact equivalent upstream language method/annotation/behavior before any Java modification. Prefer standard DSL specialization on the appropriate stable executable identity or Protos-level recognition when viable; do not approve either implementation without proof. Do not silence the warning, relax `TreatPerformanceWarningsAsErrors=all`, or move arbitrary work behind a boundary merely to pass. Re-run both strict modes on the identical 81-case selection, plus focal recognition and ownership checks once changed. New finding F01 is an evidence label only, not a production identifier or issue creation.

## 6. Causal adjudication

| Claim | Classification and consequence |
|---|---|
| Inner closure is inherently uncompileable | Refuted for this baseline without dump. |
| OOM is an IGV-related diagnostic issue | Strongly supported by isolation; exact stack cause unknown. Do not change runtime to compensate for instrumentation. |
| Reference closure median is mature code performance | Refuted as an unconditional statement; extended runs differ substantially without code changes. |
| Protos compilation and code expansion cost exceeds GraalPy for closure | Demonstrated in specified synchronous diagnostic. |
| Two inlining occurrences are redundant and removable | Unproven; inspect caller/activation dispatch and root identities. |
| Cells alone cause closure penalty | Not established; GraalPy also uses cells, ordinary Protos loop uses cells; measure surviving allocations. |
| Boolean local unboxing is absent | Structural fact for generated local representation; benefit is a viability question. |
| `local tags updated` explains current benchmark timings | Not supported by extended traces; historical observations still require separate causal attribution. |
| Strict warning is a real pre-existing failure | Demonstrated in both strict modes and exact source path. |
| Historical A–E regression caused by a specific change | Not established. Historical report records closure +698.46%, loop +26.76%, staged +0.65%, method-call +3.59%, bubble-sort -1.06%, callback +7.08%. Its raw artifacts have not been independently revalidated here. Different revisions, warmup, roots and scopes preclude direct causal attribution. Preserve historical branch; compare new slices only against an appropriate immediate baseline. |

## 7. Phase 1 preparation and acceptance matrix

Do not start a parallel production backend. Phase 1 is test-only viability with exact upstream precedent. Maintain Protos-first, long/double/boolean guest primitives, existing Bytecode DSL infrastructure, stable root and engine sharing semantics, independent Context/Actor state, and P projection rules. No pre-I115 fallback, issue names in production identifiers, or upstream language names in production comments. No new permanent diagnostic harness. Preserve errors, suspension, return-home, dynamic binding and message semantics.

| Subphase | Required experiment / acceptance |
|---|---|
| 1A Materialized local instructions | Standard nested roots use LoadLocalMaterialized/StoreLocalMaterialized on original owner slot; both closures and owner observe mutations before and after owner returns. |
| 1B MaterializedLocalAccessor | Read/write/clear/presence on correct owner slot; no invalid access outside owning root/group. |
| 1C Primitive profiles | Demonstrate long/double/boolean behavior, tag transition/invalidation and no new permanent warning. Compare standard primitive path vs existing cell path; no guest int. |
| 1D Transitive capture | Three nesting levels, multiple instances, dynamic removal/recreation, nearer owner establishment, no stale binding selection. |
| 1E Reparse/split | Retain correct binding and local identities, effective targets and assumptions after reparse/split; no cross-instance or cross-context leakage. |
| 1F Continuations | Suspend/resume owner and child; verify frame descriptor, tags, input and retained owner identity; cancellation and nonlocal return preserved. |
| 1G Observable contexts | Read/write/remove/recreate through exposed Context, including current/ancestor/late bindings; no duplicated authority. |
| 1H P projection | Projected closure must not reach original storage or forbidden dynamic state; shared executable can operate with independent projected state. |
| 1I Retention | Measure retention and allocations for one vs many captures and escaped frames; compare to current cell representation, no unjustified memory growth. |
| F01 strict recognition defect | Read current predicates, find verified upstream precedent, propose isolated correction for approval; both strict modes complete the same focal plan without warning, new failures or policy changes. Do not silently include unrelated production changes in a test-only phase. |

For all later phases compare correctness first, then both cold and extended timing with identical configuration, compilation lifecycle, code size and PE metrics, memory/retention where relevant, and ownership/isolation. Use minimum and median/MAD; no arbitrary percentage acceptance thresholds. Rerun if change is within observed variability or inconsistent. Do not accept new reproducible regressions, semantic failures, persistent deoptimizations, unexplained IR growth, state leakage, or unverified production Java. Preserve measured strict failure as baseline debt until demonstrably fixed; no candidate acceptance with a hidden or skipped strict gate. Native global analysis and BCI/PE must remain passing. Full validation and version update remain deferred to the authorized final integration phase.

See [divergence-reconciliation.md](divergence-reconciliation.md) for D1–D12, N01–N22 and additional findings, with source anchors and remaining proof obligations. The historical research provides the pinned upstream references, not a claim that the proposed changes are already verified on the new product baseline.

## 8. Reproduction and closure

Use `make toolchain`, `make compile`; preserve `target/generated-sources`, compiler status and post-build hashes. On the host, use the existing benchmark repository at the pinned revision and the matching clean product checkout. For each of the seven cases: `make correctness CASE=<case> LANGUAGE=all TEMPERATURE=hot PROTOS_REPO=<product> PROTOS_VERSION=0.4.296-SNAPSHOT OUTPUT=<clean-results-path>`; after correctness `make measure CASE=<case> LANGUAGE=all STAGE=reference PROFILE=none TEMPERATURE=both` with the same product/version and output identity. Use pinned runtime images from the identity log. For each of four structural cases and each of Protos/Python: `make bytecode-capture ... BYTECODE_CALLS=100 CPU=0`, `make cold-capture ... TIER=1|2 COMPILATION_ROOT=all RETAIN_RECOMPILED_TIERS=1 WARMUP_CALLS=0 INVOCATIONS=2000 CPU=0`, then `cold-analyze KEEP_GRAPHS=1` and `cold-summarize` on the same output. Keep external logs outside the harness-owned output directory. The precise diagnostic JVM options and raw traces are in Batch 4 and 5 archives; use the existing `harness/measure_protos.py --diagnostic --warmup 2000 --steady 100 --sample-calls 1 --cpu 0` with those options via `benchmark.run_container`, no dump. The zero-warmup diagnostic must not be used for complete samples.

Run `make check-native-runtime-compilation` at its default native report paths when a fresh complete gate is needed; its BCI/PE prerequisite has already passed in this baseline. The final native direct command and analysis report are preserved. For focal strict gate, `python3 tools/truffle_compilation_gate.py check --artifacts <target-path> --report <target-path>/gate-report.json -- --jobs 1` followed by the exact twelve admitted `--file` arguments from Batch 6-R1; check the authoritative plan first using the packaged JVM CLI and `--list-cases`. The report, not outer shell status alone, determines PASS/FAIL.

Closure recommendation: accept the acquired reproducible baseline and explicitly recorded failures/limitations, without claiming exhaustive causal or memory proof. No further baseline batch is necessary for the decision to begin viability work. Remaining uncertainty is tracked per item, not erased. The 81 strict cases did not complete; the baseline is not green. The formal closure and Phase 1 authorization remain with the project owner. No issue or repository status has been modified.

Historical reference: [runtime architecture convergence research](https://github.com/guillermomolina/protos-project-docs/blob/b9d72cf2a89a303142c5b5a9c12c6e91dad711e1/docs/project/evidence/PLAT084/2026-12-15-runtime-architecture-convergence-research.md).
