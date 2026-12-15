# PLAT084 — Phase 1 viability, evidence and research closure

Date: 2026-12-15. Formal owner: [PLAT084 #1366](https://github.com/guillermomolina/protos/issues/1366). Research-only checkpoint; no product publication or new performance result. Maintainer explicitly accepted the Phase 1 Batch 10C hybrid-storage proposal in the active conversation ("ok acepto la propuesta.") and authorized bounded direct project-record publication. The selected architecture and revised phase routing are in [the durable decision](../../../decisions/platform/PLAT084_HYBRID_LEXICAL_STORAGE_RATIFIED_2026_12_15.md).

## Identity and provenance

- Product baseline: [aea615670e90a4367202c060276f34240d24eeee](https://github.com/guillermomolina/protos/commit/aea615670e90a4367202c060276f34240d24eeee), 0.4.296-SNAPSHOT, GraalVM CE 25.6.5.1+2.1 / Java 25.0.5.1.
- [GraalPy 8315e7d6ba8203d81e1c444400f2644b2793e406](https://github.com/oracle/graalpython/tree/8315e7d6ba8203d81e1c444400f2644b2793e406); [Truffle db58d6521e3030e12eb3a26bfb1a92f0123c6de9](https://github.com/oracle/graal/tree/db58d6521e3030e12eb3a26bfb1a92f0123c6de9); [benchmarks b2fe3a05502613cf9bf524ebcd472fb2e8c1b1fb](https://github.com/guillermomolina/protos-benchmarks/commit/b2fe3a05502613cf9bf524ebcd472fb2e8c1b1fb).
- Phase 0: [baseline](../2026-12-15-phase0/phase0-baseline-and-closure.md), [divergence reconciliation](../2026-12-15-phase0/divergence-reconciliation.md), [earlier comparative research](../2026-12-15-runtime-architecture-convergence-research.md). Historical A–E candidate is comparison evidence, not an implementation base.
- Evidence provenance: owner-executed local commands and supplied logs/extracts; no agent-run product build or test. No production Java, POM or CHANGELOG changes reported by the protected-file checks. Fixtures and archive remain local to the human executor and are not asserted committed, pushed, or downloadable from this documentation repository.

## Coverage and final replay

| Batch | Subject | Historical checkpoints |
| --- | --- | ---: |
| 1 | Materialized operations and profiles | 256/256 |
| 2 | JIT invalidation/recompilation | 15/15 |
| 3 | Compiled accessors and continuations | 24/24 |
| 4 | Transitive captures | 30/30 |
| 5 | Liveness, block scoping, descriptors | 168/168 |
| 6 | Splitting, reparse, serialization | 34/34 |
| 6-R1 | Writes to split owners | 24/24 |
| 7A | Presence and lexical selection | 27/27 |
| 8A-R1 | Discarded captures and shared code | 24/24 |
| 9A-R1 | Retained frames and ABI | 168/168 |
| 9B | Split-frame retention | 72/72 |
| 9C | Production capture retention | 13/13 |
| 9D-R1 | Production P transfer retention | 24/24 |
| 9E | Control and unwind | 56/56 |
| 9E-R1 | Retention root isolation, additional | 24/24 |
| 9F-R1 | Compiled storage transitions | 60/60 |
| Total | Heterogeneous semantic and diagnostic checkpoints | 1019/1019 |

Previous production regressions: 236/236 (74 JVM + 37 guest conformance + 125 JVM). These are not added to the 1019 checkpoints. Replays, repeated observations and reused markers do not add independent coverage. Final consolidated replay: 90/90 separate experimental processes, 13/13 added production focal methods, 25/25 regenerated and historical Java source hashes matched. Seven templates plus five common Java sources regenerate exactly the original 25 sources. No new full-suite or Native execution acceptance claimed in Phase 1.

## Findings and falsifications

- Materialized local instructions and typed/generic accessors are viable for genuine enclosing frames; clear removes presence while preserving the profile. Scope-dependent offsets, descriptor checks, reparse and serialization matter. A semantic PASS does not prove isolation of specialization state.
- Batch 6-R1: original Long profile / clone Double profile, both owners and continuations compiled. A Double write to the clone frame updates the original's profile and invalidates the original and its continuation while the clone remains valid. A Long write can leave the clone initially valid, with generalization/invalidation on resume. This is a demonstrated adverse property of the tested accessor/owner combination, not a claim that Truffle is defective. Do not repair with private clone registries or disabled splitting.
- Standard materialized access retains the real frame, ABI arguments, receiver/home/caller tokens and unrelated root locals in the synthetic tests. Block scoping cleared block locals, but root locals survived. Four measured JIT completed stack continuations retained an outer-frame slot edge versus twelve paths without that edge (eight interpreted and four warmup); outer referents collected after holder release. This is conditional retention, not a permanent leak.
- Batch 9A-R1: 12/12 processes, 168 checkpoints, 832 alive and 572 collection observations, zero inconclusive. The actual frame argument array can differ from the input array under compilation (20 distinct of 120 observed identities). The corrected probe checks element identity and observes the actual array; original 9A failure is retained, not counted as coverage. Truffle OptimizedCallTarget injectArgumentsProfile/castArgumentsImpl can allocate a new array.
- Batch 9B: 4/4 processes, 72 checkpoints; genuine original/clone roots can share a descriptor but have independent activations and continuations. 216 collection and 152 alive observations, no inconclusive; discarded peers and dropped holders collected. Descriptor identity is not executable identity.
- Batch 9C: direct and transitive capture cells have no owner and unused argument/local inputs collect while the closure lives. Observed Context attaches the owner; frame, argument array and unused inputs remain reachable. Remove/recreate preserves cell identity and old value can remain in arguments. 3/3 tests, 13 checkpoints, 16 alive, 24 collected, one inconclusive. Structural edge to old argument is stronger than an inconclusive GC observation.
- Batch 9D-R1: 4/4 tests, 24 checkpoints, 8 projection boundaries and 8 rematerializers. Forty-two monitored source referents and four discarded peer projections collected while the selected projection lived; 16 selected holder referents survived then collected. 108 collection observations include repeats, no inconclusive. New P root/cells are distinct; discarded cells absent; source receiver and homes absent from projected closure; code definition shared. This is real capture/materialize transfer seam evidence, not full cross-Engine rematerializer execution or proof of every heap path.
- Batch 9E: 4/4 tests, 8 scenarios, 56 checkpoints; normal/non-local return, suspension during cleanup, cancellation, superseding return, cleanup exactly once, late wake and expired return rejection. Original GC observations: 64 alive, 16 collected, 88 inconclusive with fixture roots live. R1 adds 24 checkpoints and 64 structural edges: module-to-Task, Task-to-Future, Future-to-Task and Future-to-module present 8/8; observed cell owner-to-Task 4/4; ReturnHome-to-Task, live-task registry membership and published suspension absent 8/8. All 108 monitored referents collected after dropping module/domain while polyglot Context remained open; all 116 collected after closing it, no final inconclusive. No permanent leak shown; necessity of every module-lifetime edge remains open.
- Batch 9F-R1: 2/2 tests, 6 scenarios, 60 checkpoints, 35 valid Tier 2 and 35 cached/uncompiled verifications. Type sequence Long, Double, Boolean, Object, guest null, Long; independent activations and cell identity preserved. Five sampled validity losses and five recoveries: two writer argument profiles, two reader uncommon-trap/return-profile paths and one observed-local owner invalidated directly by Context assignment with reason validRootAssumption local tags updated. Seven trace events are not seven independent sampled losses. No repeated loss on subsequent types in this matrix. Physical final representation and broad performance causality not established. Cached and explicit Tier 2 JVM execution are not natural-tier throughput benchmarks.
- Baseline control, Context and projection behavior cannot be treated as acceptance of a hypothetical replacement architecture. Reject the general frame-only candidate rather than implement it solely to prove these remaining obligations.

## Exact production precedents

GraalPy release-aligned source links:
- [PFunction.closure](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/builtins/objects/function/PFunction.java#L69-L105): final PCell array, no declaration-frame capture requirement for ordinary free variables.
- [PCell](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/builtins/objects/cell/PCell.java#L51-L100): Object ref and effectivelyFinal assumption; no activation owner field. Do not add assumptions automatically.
- [CreateCells, InitFreeVars, LoadCell, StoreCell, ClearCell, MakeCellArray](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/bytecode_dsl/PBytecodeDSLRootNode.java#L3820-L3945): standard DSL locals hold cells; compare operand versus constant accessor forms before edits.
- [RootNodeCompiler.setUpFrame/copyArguments](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/compiler/bytecode_dsl/RootNodeCompiler.java#L1910-L2036): contiguous regular/cell/free locals, clear the regular captured-parameter local; clear copied argument slots specifically for generators/coroutines. [ClearArguments](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/bytecode_dsl/PBytecodeDSLRootNode.java#L1673-L1683).
- [MaterializeFrameNode](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/frame/MaterializeFrameNode.java#L194-L234), [PFrameLocalsProxy](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/builtins/objects/frame/PFrameLocalsProxy.java#L47-L65), [proxy access](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/builtins/objects/frame/FrameLocalsProxyBuiltins.java#L123-L139), [proxy mutation](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/builtins/objects/frame/FrameLocalsProxyBuiltins.java#L257-L265). Python proxy rejects declared-local removal; Protos must preserve removal/recreation.
- [MaterializedLocalAccessor.setDouble](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.api.bytecode/src/com/oracle/truffle/api/bytecode/MaterializedLocalAccessor.java#L282-L289) resolves declaring bytecode through group/rootIndex; [BytecodeFrame](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.api.bytecode/src/com/oracle/truffle/api/bytecode/BytecodeFrame.java#L65-L140) documents non-copied frame limitations with block scoping. Both GraalPy and Protos disable block scoping; do not globally enable it.
- Earlier pinned Ruby/JS/FastR alternatives and dynamic-lookup evidence remain in the comparative research. Frame-based capture is a real secondary-language alternative, not a reason to override GraalPy precedence or ignore the Phase 1 negative results.

## Archive inventory and closure evidence

Owner reported final consolidation and replay directory identities:
- target/plat084-phase1-consolidation-20261215T153628Z
- target/plat084-phase1-replay/20261215T153628601122Z
- target/plat084-phase1-storage-transitions-r1-20261215T152816Z; Maven log SHA-256 1ec13b2026f651243d7cee6a5398b3023959f5b3d44ba35c270ed02a2026e5b1.
- target/plat084-phase1-control-retention-r1-20261215T151522Z; Maven log SHA-256 aa54a7eab032f99c01b8265ce0c50895dd2281c7cb77fc24aef75819861dddd6.
- Verified archive: target/plat084-phase1-consolidation-20261215T153628Z-historical-evidence-verified.tar.gz; SHA-256 816f3638602ced79e01d49578ebfc2a734729e2bbe9a2d9a3e484756006c7355; 8,669,165 bytes; 595 files / 76,155,664 uncompressed bytes. Member hashes verified sequentially; 34 reproducible directories and one previous archive excluded. Earlier archive preserved. External suffixes .inventory.json and .sha256 identify inventory and checksum. The first archive verification failed after successful replay; corrected 10A-R1 canonical relative-path and sequential member verification succeeded without rerunning tests.
- Final owner output: FINAL_EXPERIMENTAL_REPLAY=90/90; FINAL_PRODUCTION_FOCAL_REPLAY=13/13; ALL_ARCHIVE_MEMBER_HASHES_VERIFIED=YES; ARCHIVE_VERIFIED=YES; PRODUCTION_JAVA_CHANGES=0; BATCH10A_R1_COMPLETED=YES.

The raw archive and local fixtures are not present in this publication; only their owner-reported identity and results are recorded. No claim of independent archive inspection or product commit. Preserve these files locally until an authorized publication mechanism transfers them.

## Remaining proof and disposition

Research complete for bounded selection; frame-only alternative rejected. The hybrid baseline is not a new fully accepted implementation. F01 remains unresolved: both unchanged strict focal modes failed in Phase 0 at ProtosStandardRecognition.Body.recognize:64, virtual Predicate.test(Object); 81 selected cases did not complete. Repair with exact precedent and rerun both modes without weakening the gate before candidate acceptance. F02 boolean boxing and F03 dump-associated OOM remain separate measured/diagnostic obligations. No broad performance, Native candidate, complete rematerializer, cross-engine, or full heap proof claimed. Preserve PLAT084-C and PLAT083-C+; no new dependencies or scheduling priorities. PLAT084 remains open/Ready, not Review; Phase 2 Prelude/execution state is next, subject to the normal bounded implementation authorization.
