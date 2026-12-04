# PLAT083 — I190-B bootstrap performance regression and partial reopening

Date: 2026-12-04. Owner explicitly authorized reopening PLAT083 and updating I190 and this evidence record after reviewing the reproduced performance problem. This is diagnostic evidence and scope for renewed investigation, not ratification of a replacement candidate.

## Provenance and custody

- [PLAT083 #1241](https://github.com/guillermomolina/protos/issues/1241) and [I190 #1249](https://github.com/guillermomolina/protos/issues/1249).
- Historical [B ratification](../../decisions/platform/PLAT083_SELF_HOSTED_FRONTEND_RATIFIED_2026_12_03.md), exact decision revision 0da57395aa72aae262e479bac5a27509c15ef3f2. Preserve the historical decision; the owner has reopened only the bootstrap representation/preparation and potential code reuse question. C and C+ are not approved.
- Remote product main inspected at 194f2e5ac82273d90a6c205fe00d7ccc632c4e63 and remote i190-b at 923ba03232a34e96277a2531426f5a19327b35ea. Measurements below are owner-executed local i190-b, reported 0.4.274-SNAPSHOT, GraalVM CE 25.6.5.1 / Java 25.0.5.1. Exact local HEAD and dirty-tree digest were not supplied; do not attribute measurement identity to the remote commit or assert product publication.
- Local artifacts (not uploaded to either repository): target/i190-a/suite-profile.jfr, suite-heap-histogram.txt, suite-thread-dump.txt, truffle-executor-bytecode.txt, truffle-compilation-task-bytecode.txt, FrontendCostProbe.java and frontend-cost-probe.jfr. Owner supplied terminal extracts; no agent execution of product tests or benchmarks.

## Observed regression

The Java phase of make test was still active after 1:59:02 (fork PID 522371, cumulative CPU 1161%, RSS 9526668 KiB). Reported completed classes include ProtosFormatterToolBootstrapTest (59 tests, zero failures/errors, 3063 s), ProtosComplexArithmeticTest (10, zero failures/errors, 1257 s), ProtosI115IndexedOperationTest (66, 1030.5 s). Earlier focused functional, differential and native guards passed as reported, but final suite acceptance is not established. Do not rerun them absent changed preconditions. No claim of full-suite failure in correctness or final termination.

Thirty-second suite JFR window starting 09:00:36 UTC: 1183 Truffle Compilation events (1131 tier 1, 52 tier 2; 1123 success, 60 unsuccessful), 927 distinct engine/root pairs, 160.760 aggregate elapsed compiler seconds across six workers (not CPU seconds), 789 events on engine 9028 (66.7%); 416 Truffle deoptimization events. Source and sourceHash were n/a, so semantic root duplication is not established by those fields. Last periodic statistics: 189084 compiledMethods, 12489 bailouts, 2332 invalidations, 3878937192 cumulative generated code bytes, total compilation time PT10H1M53.594S. These are cumulative, not resident machine code size. Allocation samples contain a very large MatchSink weight; first-sample/cumulative attribution can distort mid-process recordings, so do not interpret 686.6 GiB weighted total as actual allocation during the window. Histogram -all includes unreachable objects; neither task counts nor arrays prove retention. Observed swap I/O was zero, and storage wait was zero; no evidence that swap was the main bottleneck.

Installed truffle-runtime 25.6.5.1 javap confirms BackgroundCompileQueue.TruffleThreadPoolExecutor.getAllTargets snapshots allTargets with Set.toArray then extractTargets walks it and filters by engine; flush cancels matching live targets. newTaskFor adds wrappers; remove and afterExecute remove them. CompilationTask.cancel marks cancellation, cancels a not-started Future when appropriate, and resets the target's task reference. Weak targets can be skipped. This is a plausible amplification of close cost under backlog, not proof of a Truffle leak. Do not modify or bypass the executor.

## Minimal public Polyglot reproducer

Three independent Context.newBuilder("protos") instances, explicit CoreRoot protos/lib/core, no shared Engine, with ordinary compilation enabled. Each context initializes, parses and executes Source "1 + 2" and then distinct Source "2 + 3", verifies 3 and 5, and closes. Fresh JVM, JFR profile settings. Not a proposal to reuse test contexts. Reported FRONTEND_COST_PROBE=PASS.

| Phase (ms) | Round 1 | Round 2 | Round 3 |
| --- | ---: | ---: | ---: |
| BUILD | 344.917 | 0.950 | 0.770 |
| INITIALIZE | 9.205 | 0.237 | 0.318 |
| FIRST_PARSE | 3890.838 | 1257.305 | 1145.410 |
| FIRST_EXECUTE | 3016.451 | 1895.995 | 1919.836 |
| SECOND_PARSE | 3.382 | 2.232 | 1.849 |
| SECOND_EXECUTE | 0.261 | 0.164 | 0.138 |
| CLOSE | 5.162 | 0.863 | 0.845 |

380 Truffle compilation events, engines 1/2/3: 136/121/123, 345 tier 1 and 35 tier 2, 336 successful and 44 unsuccessful, 250 distinct engine/root pairs. Thus the large fixed per-context cost is reproducible without prolonged queue accumulation or JUnit parallelism. Timing includes full phase work, not per-method attribution. Previous-frontend baseline remains to be established: local target JARs 0.4.271, 0.4.273, 0.4.274-SNAPSHOT exist, but their contents and suitability have not yet been verified. No relative pre-cutover speedup/regression factor is claimed.

## Source and prior-art findings

At inspected i190-b, ProtosCompilerFrontend.initialize/bootstrapEntered creates a confined inner Context, admits exact seed, bootstraps local Core, loads Parser/Lexer/Frontend. ProtosSourceCompiler.compileSurface canonicalizes, analyzes bindings and lowers to the existing backend. ProtosHostEvalRootNode.execute enters embeddedProcessForHostEntry; ProtosEmbeddedProcess.bootstrap invokes ordinary Core bootstrap for application state. Two distinct guest states are necessary; redundant preparation of executable code may not be. Separate the costs of frontend preparation, application Core startup, actual parsing, and optimizing compilation. Exact-byte Object admission must not weaken CoreRoot compatibility.

Installed truffle-api 25.6.5.1 exposes GenerateBytecode.enableSerialization and BytecodeSerializer/BytecodeDeserializer callbacks. ProtosBytecodeRootNode already sets enableSerialization=true. CanonicalToBytecodeLowerer emits complex constants, including CanonicalClosure, execution plans, ProtosSelectedCallbackPlan and the standard Object root. Serialization compatibility is not established; audit actual operands, identities, root groups, runtime references, instrumentation and reparse semantics. No arbitrary Java or guest heap serialization.

GraalPy prior art at the PLAT083-pinned commit 8315e7d6ba8203d81e1c444400f2644b2793e406:

- [MarshalModuleBuiltins.java](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/builtins/modules/MarshalModuleBuiltins.java): PBytecodeDSLSerializer.serialize (@TruffleBoundary) delegates to a fresh Marshal per callback; explicit typed writeObject/writeComplexObject and readObject, reference tracking scoped to Marshal, writeBytecodeDSLCodeUnit/readBytecodeDSLCodeUnit, BytecodeSupplier.createRootNode invokes generated deserialize. No generic Java object serialization.
- [BytecodeDSLCodeUnit.java](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/bytecode_dsl/BytecodeDSLCodeUnit.java): createRootNode (@TruffleBoundary) reconstructs for a supplied language and sets metadata; explicitly does not cache the root within a code unit shared across engines.
- [PBytecodeDSLRootNode.java](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/bytecode_dsl/PBytecodeDSLRootNode.java): enableSerialization, createSerializedBytecode, MakeFunction single/multi-context specializations; nested code index refers to constants, runtime function obtains globals and closure cells from execution.
- [PythonLanguage.java](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/PythonLanguage.java): ContextPolicy.SHARED, areOptionsCompatible, initializeMultipleContexts, cacheBytecodeTarget, cacheSourceTarget, cacheFrozenTarget. These are concrete research precedents, not blanket authorization for production Java changes; exact installed-version API and equivalent Protos behavior must still be verified. SHARED does not permit automatic cross-Engine root sharing.

## Owner-authorized partial reopening scope

Compare B (current Surface seed) against C (existing alternative in the original decision study: serialized Bytecode DSL seed) and C+ (C plus compatible-context code reuse using verified Truffle/GraalPy mechanisms). Include strongest B improvements and deferral/rollback as counterarguments; do not preselect C/C+. Assess whether serialized code actually saves canonicalization, analysis and lowering, including generated builder replay costs; it does not persist optimized machine code. Determine independent Engine behavior, frontend Core and application Core costs, artifact compatibility, stable source identity, closure code/activation separation, native distribution and cold/warm performance. Establish measurable acceptance relative to a verified pre-cutover baseline before approval. Use the existing decision packet discipline (GITHUB010/GITHUB021); require explicit owner approval of the replacement and every changed invariant, durable ratification, and only then continue architecture-changing production implementation.

Preserve all unaffected PLAT083 decisions and I190-B work: single Protos lexer/parser, no Java recognition fallback, existing Surface projection and one backend, private owner-local process-free frontend and isolated guest state, cancellation/authority and CoreRoot semantics, I115 optimized hot paths, long/double/boolean guest primitives. No global mutable parser/lock, actor messaging, JSON, extra thread, arbitrary persisted heap, or sharing live guest modules. No production Java change without exact method/annotation/behavior precedent in another Truffle language, preferably GraalPy. Do not infer approval of a general cache or serialization format. Retain generated Surface seed as a potential build input; no destructive branch changes.

I190-A publication remains valid, I190-B local branch retained, final publication blocked on the renewed architecture decision and performance acceptance. No new PLAT/D/PERF/I or separate slice. No version/changelog bump, product commit, tests or benchmarks executed for this documentation update. Historical ratification stays intact.
