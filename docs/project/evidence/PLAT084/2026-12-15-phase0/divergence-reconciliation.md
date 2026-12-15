# Divergence reconciliation — Phase 0

Current baseline `aea615670e90a4367202c060276f34240d24eeee`; historical D/N definitions preserved. Source anchors identify the current areas, not necessarily every consumer. Upstream links below are inherited from the pinned research references; their use for a specific new Java change still requires re-verification of method, annotation and behavior. No production change is authorized by this matrix.

For each record, structural evidence, compilation/performance consequence and memory uncertainty are separated. Unless a specific metric is given, performance and memory attribution is **not established**. Acceptance requires correctness and no unexplained regression on the immediate baseline, plus the relevant ownership and compilation gates.

## D1 — Demand registration

**Protos source:** [caller](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java#L548-L676), [reader](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosReadCallerFrameNode.java#L89-L209).

**Upstream reference:** [pr](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/PRootNode.java#L107-L140).

**Generated/runtime evidence:** Generated caller branches; no per-demand trace in Batch 5.

**Behavior and compilation/performance status:** Reformulated; unnecessary demand transport is a structural cost candidate, not causal proof.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Enumerate residual demands, installation and invalidation; measure allocation/materialization.

**Responsible phase:** 2,7A.

**Acceptance:** Only semantically necessary demands remain; no new deoptimization.

## D2 — Propagation across roots

**Protos source:** [caller](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java#L548-L676), [dispatch](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFunctionCallDispatchers.java#L1620-L1802).

**Upstream reference:** [pr](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/PRootNode.java#L107-L140), [pc](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/call/CallDispatchers.java#L109-L136).

**Generated/runtime evidence:** No complete propagation mapping from generated inventory.

**Behavior and compilation/performance status:** Open; cross-root cost not isolated.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Prove exact caller flag propagation on ordinary/builtin/indirect calls.

**Responsible phase:** 3,7A.

**Acceptance:** Correct propagation across roots and splits with minimal demand.

## D3 — Multiple Prelude authorities

**Protos source:** [prelude](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFrameArguments.java#L1145-L1305), [args](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFrameArguments.java#L880-L953).

**Upstream reference:** [pg](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/call/CallDispatchers.java#L340-L375), [js](https://github.com/oracle/graaljs/blob/0d3eadf1b4d495a8860f0cc28a120d6ae694b922/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/runtime/builtins/JSFunctionObject.java#L77-L110).

**Generated/runtime evidence:** Generated calls delegate to original helpers; no per-source cost attribution.

**Behavior and compilation/performance status:** Structural; effective installation state is retrieved through several routes.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Trace bootstrap, host, builtins, P and contexts; test effective reference.

**Responsible phase:** 2A–2D.

**Acceptance:** Single effective Prelude per invocation; preserve installation semantics.

## D4 — Interpreter/compiled recovery differences

**Protos source:** [reader](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosReadCallerFrameNode.java#L89-L209), [args](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFrameArguments.java#L880-L953).

**Upstream reference:** [pg](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/call/CallDispatchers.java#L340-L375), [access](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.api.bytecode/src/com/oracle/truffle/api/bytecode/MaterializedLocalAccessor.java#L50-L325).

**Generated/runtime evidence:** Cached/uncached paths exist; no complete behavioral diff.

**Behavior and compilation/performance status:** Structural in prior report; cost and necessity not established.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Identify semantic vs unnecessary recovery distinctions.

**Responsible phase:** 2,7B.

**Acceptance:** Equivalent interpreter/compiled results without parallel recovery mechanisms.

## D5 — READ_WRITE frame recovery

**Protos source:** [reader](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosReadCallerFrameNode.java#L89-L209).

**Upstream reference:** [access](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.api.bytecode/src/com/oracle/truffle/api/bytecode/MaterializedLocalAccessor.java#L50-L325), [tag](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/compiler/src/jdk.graal.compiler.test/src/jdk/graal/compiler/truffle/test/BytecodeDSLCompilationTest.java#L837-L975).

**Generated/runtime evidence:** Original reader line 108 uses READ_WRITE; generated continuations already have frame handling.

**Behavior and compilation/performance status:** Structural; can force materialization/deoptimization but frequency unmeasured.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Prove exact accesses needing mutation vs observation.

**Responsible phase:** 7B.

**Acceptance:** No unnecessary physical frame recovery; preserve all frame mutations.

## D6 — Argument-array identity used in recovery

**Protos source:** [reader](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosReadCallerFrameNode.java#L89-L209), [resume](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFrameArguments.java#L650-L710).

**Upstream reference:** [access](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.api.bytecode/src/com/oracle/truffle/api/bytecode/MaterializedLocalAccessor.java#L50-L325), [cont](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.api.bytecode/src/com/oracle/truffle/api/bytecode/ContinuationResult.java).

**Generated/runtime evidence:** Continuation parent frame/input are generated; custom identity logic in original helper.

**Behavior and compilation/performance status:** Structural prior evidence; not implicated by current timing directly.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Validate owner, continuation, split and identity rules.

**Responsible phase:** 4,7B–7C.

**Acceptance:** Recovery follows standard frame/continuation contract, no artificial identity dependency.

## D7 — Original/effective call target

**Protos source:** [dispatch](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFunctionCallDispatchers.java#L1620-L1802).

**Upstream reference:** [pc](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/call/CallDispatchers.java#L109-L136), [rbc](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/main/java/org/truffleruby/language/yield/CallBlockNode.java#L70-L116).

**Generated/runtime evidence:** Generated direct and indirect nodes 2179/2304 in dispatcher factory.

**Behavior and compilation/performance status:** Structural; original helper checks effective builtin root; no measured causal cost.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Verify target guards, split and caller preparation under stable identity.

**Responsible phase:** 3A.

**Acceptance:** Use effective target where required; preserve guard and split semantics.

## D8 — CallerNeeds across clones

**Protos source:** [caller](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java#L548-L676), [dispatch](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFunctionCallDispatchers.java#L1620-L1802).

**Upstream reference:** [pr](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/PRootNode.java#L107-L140).

**Generated/runtime evidence:** Generated cloneUninitialized exists; no direct proof of caller flag sharing topology.

**Behavior and compilation/performance status:** Open/reconsidered; upstream splits may hold independent assumptions.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Establish owner and lifetime of remaining demands before change.

**Responsible phase:** 3D,7A.

**Acceptance:** Correct independent split assumptions and no contamination.

## D9 — Uncached executing root

**Protos source:** [caller](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java#L548-L676), [lowerer](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/lowering/CanonicalToBytecodeLowerer.java#L770-L971).

**Upstream reference:** [pc](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/call/CallDispatchers.java#L109-L136), [tag](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/compiler/src/jdk.graal.compiler.test/src/jdk/graal/compiler/truffle/test/BytecodeDSLCompilationTest.java#L837-L975).

**Generated/runtime evidence:** Generated uncached classes 26233/29625.

**Behavior and compilation/performance status:** Open; existence of uncached path is not a defect.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Map source-root authority and transitions to cached dispatch.

**Responsible phase:** 3,7A.

**Acceptance:** Same semantics and correct effective executable in all tiers.

## D10 — Prelude capture

**Protos source:** [prelude](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFrameArguments.java#L1145-L1305), [closure](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/runtime/lexical/ProtosClosureValue.java#L744-L782).

**Upstream reference:** [pg](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/call/CallDispatchers.java#L340-L375), [js](https://github.com/oracle/graaljs/blob/0d3eadf1b4d495a8860f0cc28a120d6ae694b922/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/runtime/builtins/JSFunctionObject.java#L77-L110), [r](https://github.com/oracle/fastr/blob/f9d9199e51b371f076b19456933ee395d28360bf/com.oracle.truffle.r.runtime/src/com/oracle/truffle/r/runtime/data/RFunction.java#L65-L85).

**Generated/runtime evidence:** Generated operation access is mediated by source helpers.

**Behavior and compilation/performance status:** Reformulated as effective function/invocation state.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Prove all roots, host and P ownership and absence of retention leakage.

**Responsible phase:** 2B.

**Acceptance:** No physical caller traversal solely for effective Prelude.

## D11 — Indirect invocation and continuation recovery

**Protos source:** [dispatch](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFunctionCallDispatchers.java#L1620-L1802), [resume](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFrameArguments.java#L650-L710), [continuation](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java#L10811-L11084).

**Upstream reference:** [pc](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/call/CallDispatchers.java#L109-L136), [rbc](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/main/java/org/truffleruby/language/yield/CallBlockNode.java#L70-L116), [cont](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.api.bytecode/src/com/oracle/truffle/api/bytecode/ContinuationResult.java).

**Generated/runtime evidence:** Generated continuation root 164102; dispatcher direct/indirect factories.

**Behavior and compilation/performance status:** Complexity established; duplicate work not fully attributed.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Compare common preparation and standard resume protocol under suspension.

**Responsible phase:** 3C,7C.

**Acceptance:** Common correct preparation and no redundant resume path.

## D12 — Reference vs activation materialization

**Protos source:** [args](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFrameArguments.java#L880-L953), [view](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeLexicalFrameView.java#L175-L390), [reader](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosReadCallerFrameNode.java#L89-L209).

**Upstream reference:** [access](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.api.bytecode/src/com/oracle/truffle/api/bytecode/MaterializedLocalAccessor.java#L50-L325), [rb](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/main/java/org/truffleruby/language/methods/BlockDefinitionNode.java#L63-L88), [r](https://github.com/oracle/fastr/blob/f9d9199e51b371f076b19456933ee395d28360bf/com.oracle.truffle.r.runtime/src/com/oracle/truffle/r/runtime/data/RFunction.java#L65-L85).

**Generated/runtime evidence:** Generated virtual and materialized frame mechanisms; object cell representation.

**Behavior and compilation/performance status:** Reformulated; frame virtualization/retention is unproven.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Measure allocations and actual frame retention with owner alive/dead.

**Responsible phase:** 1,4,7.

**Acceptance:** Correct capture and context semantics with fewer unnecessary materializations.

## N01 — Independent capture cells

**Protos source:** [cells](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java#L1102-L1225), [lexical](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/lowering/CanonicalBindingAnalyzer.java#L472-L496).

**Upstream reference:** [rb](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/main/java/org/truffleruby/language/methods/BlockDefinitionNode.java#L63-L88), [read](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/main/java/org/truffleruby/language/locals/ReadDeclarationVariableNode.java), [write](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/main/java/org/truffleruby/language/locals/WriteDeclarationVariableNode.java), [access](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.api.bytecode/src/com/oracle/truffle/api/bytecode/MaterializedLocalAccessor.java#L50-L325).

**Generated/runtime evidence:** CreateCell 164807 and LoadCell 164872; closure histogram counts.

**Behavior and compilation/performance status:** Demonstrated structure and execution; causal performance/memory effect not isolated.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Test direct original owner slot and dynamic presence.

**Responsible phase:** 1,4.

**Acceptance:** One physical authority with all aliasing and lifetime semantics preserved.

## N02 — Captured cell arrays

**Protos source:** [cells](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java#L1102-L1225), [closure](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/runtime/lexical/ProtosClosureValue.java#L744-L782).

**Upstream reference:** [rb](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/main/java/org/truffleruby/language/methods/BlockDefinitionNode.java#L63-L88), [jsframe](https://github.com/oracle/graaljs/blob/0d3eadf1b4d495a8860f0cc28a120d6ae694b922/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/nodes/function/JSFunctionExpressionNode.java#L150-L193).

**Generated/runtime evidence:** CaptureClosureCells 164981, LoadCapturedCell 164838.

**Behavior and compilation/performance status:** Structural; array allocation/retention not measured.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Test declaration-frame chains and P projection.

**Responsible phase:** 1D,1H,4.

**Acceptance:** No unnecessary arrays or leakage; transitive mutations correct.

## N03 — Captured primitives through object-valued cells

**Protos source:** [cells](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java#L1102-L1225), [boolean](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java#L163-L179).

**Upstream reference:** [access](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.api.bytecode/src/com/oracle/truffle/api/bytecode/MaterializedLocalAccessor.java#L50-L325), [sl](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.sl/src/com/oracle/truffle/sl/bytecode/SLBytecodeRootNode.java#L104-L130).

**Generated/runtime evidence:** LoadCell/StoreCell generic Object; long/double local specialization.

**Behavior and compilation/performance status:** Demonstrated representation gap; PE-surviving boxing not quantified.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Measure primitive profile and actual boxing.

**Responsible phase:** 1C,4.

**Acceptance:** Standard typed access where valid; no arbitrary conversion or guest int.

## N04 — Activation materialization to retrieve lexical environment

**Protos source:** [args](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFrameArguments.java#L880-L953), [reader](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosReadCallerFrameNode.java#L89-L209).

**Upstream reference:** [rb](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/main/java/org/truffleruby/language/methods/BlockDefinitionNode.java#L63-L88), [r](https://github.com/oracle/fastr/blob/f9d9199e51b371f076b19456933ee395d28360bf/com.oracle.truffle.r.runtime/src/com/oracle/truffle/r/runtime/data/RFunction.java#L65-L85), [access](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.api.bytecode/src/com/oracle/truffle/api/bytecode/MaterializedLocalAccessor.java#L50-L325).

**Generated/runtime evidence:** Generated frame/continuation mechanism; custom activation in source.

**Behavior and compilation/performance status:** Structural; recursive materialization is possible, runtime frequency unknown.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Prove captured declaration environment access and lifecycle.

**Responsible phase:** 1,2,4.

**Acceptance:** No unnecessary activation materialization; preserve guest observable context.

## N05 — Multiple lexical authorities and transfers

**Protos source:** [view](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeLexicalFrameView.java#L175-L390), [context](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/runtime/values/ProtosExecutionContextValue.java#L24-L110), [cells](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java#L1102-L1225).

**Upstream reference:** [r](https://github.com/oracle/fastr/blob/f9d9199e51b371f076b19456933ee395d28360bf/com.oracle.truffle.r.runtime/src/com/oracle/truffle/r/runtime/data/RFunction.java#L65-L85), [access](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.api.bytecode/src/com/oracle/truffle/api/bytecode/MaterializedLocalAccessor.java#L50-L325).

**Generated/runtime evidence:** Cell and frame operations in generated root.

**Behavior and compilation/performance status:** Structural prior evidence; observed authority transitions not enumerated.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Track removal/recreation, nearest binding, publication and mutation.

**Responsible phase:** 4,5.

**Acceptance:** Exactly one live storage authority per binding.

## N06 — Dynamic context property caches

**Protos source:** [context](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/runtime/values/ProtosExecutionContextValue.java#L24-L110), [select](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosLexicalSelectionNode.java#L245-L390).

**Upstream reference:** [jslookup](https://github.com/oracle/graaljs/blob/0d3eadf1b4d495a8860f0cc28a120d6ae694b922/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/nodes/access/HasPropertyCacheNode.java#L89-L197).

**Generated/runtime evidence:** Generated cached/shared owner specializations.

**Behavior and compilation/performance status:** Candidate gap; cache benefit not measured.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Compare ordinary property caches with live context semantics.

**Responsible phase:** 5B.

**Acceptance:** Correct dynamic lookup/write, no stale caches or context leakage.

## N07 — Lexical selection coupled to activation

**Protos source:** [select](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosLexicalSelectionNode.java#L245-L390), [view](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeLexicalFrameView.java#L175-L390), [args](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFrameArguments.java#L880-L953).

**Upstream reference:** [r](https://github.com/oracle/fastr/blob/f9d9199e51b371f076b19456933ee395d28360bf/com.oracle.truffle.r.runtime/src/com/oracle/truffle/r/runtime/data/RFunction.java#L65-L85), [jslookup](https://github.com/oracle/graaljs/blob/0d3eadf1b4d495a8860f0cc28a120d6ae694b922/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/nodes/access/HasPropertyCacheNode.java#L89-L197).

**Generated/runtime evidence:** Generated lexical selection owner paths; sharing warnings.

**Behavior and compilation/performance status:** Structural candidate; independent costs not measured.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Test lookup without redundant activation and invalidation.

**Responsible phase:** 5C.

**Acceptance:** Stable dynamic binding resolution independent of unnecessary activation.

## N08 — Manual inline callback activation simulation

**Protos source:** [callbacks](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java#L1375-L1505), [cells](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java#L1102-L1225).

**Upstream reference:** [jsiter](https://github.com/oracle/graaljs/blob/0d3eadf1b4d495a8860f0cc28a120d6ae694b922/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/nodes/function/IterationScopeNode.java#L69-L118), [jsblock](https://github.com/oracle/graaljs/blob/0d3eadf1b4d495a8860f0cc28a120d6ae694b922/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/nodes/function/BlockScopeNode.java#L151-L280), [rb](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/main/java/org/truffleruby/language/methods/BlockDefinitionNode.java#L63-L88).

**Generated/runtime evidence:** ResetInlineCallbackLocals 165199; callback and cell histograms.

**Behavior and compilation/performance status:** Demonstrated operations, no proof every simulated activation is necessary or avoidable.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Test independent owner frame, escape, iteration and nonlocal control.

**Responsible phase:** 6.

**Acceptance:** Preserve callback semantics and eliminate only proven redundant simulation.

## N09 — Binding detachment before inline reuse

**Protos source:** [callbacks](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java#L1375-L1505), [view](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeLexicalFrameView.java#L175-L390).

**Upstream reference:** [jsiter](https://github.com/oracle/graaljs/blob/0d3eadf1b4d495a8860f0cc28a120d6ae694b922/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/nodes/function/IterationScopeNode.java#L69-L118), [jsblock](https://github.com/oracle/graaljs/blob/0d3eadf1b4d495a8860f0cc28a120d6ae694b922/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/nodes/function/BlockScopeNode.java#L151-L280).

**Generated/runtime evidence:** ResetInlineCallbackLocals and source detach.

**Behavior and compilation/performance status:** Structural; retention and copy counts unmeasured.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Verify escape and fresh/reused scope lifetime.

**Responsible phase:** 6.

**Acceptance:** No aliasing between reused regions; retained captures remain correct.

## N10 — Multiple Prelude authorities

**Protos source:** [prelude](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFrameArguments.java#L1145-L1305), [args](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFrameArguments.java#L880-L953).

**Upstream reference:** [pg](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/call/CallDispatchers.java#L340-L375), [js](https://github.com/oracle/graaljs/blob/0d3eadf1b4d495a8860f0cc28a120d6ae694b922/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/runtime/builtins/JSFunctionObject.java#L77-L110).

**Generated/runtime evidence:** Source helpers invoked by generated operations.

**Behavior and compilation/performance status:** Same structural issue as D3; cost unisolated.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Full producer/consumer authority map.

**Responsible phase:** 2.

**Acceptance:** One effective reference; all bootstrap and context paths correct.

## N11 — Prelude via caller demand

**Protos source:** [caller](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java#L548-L676), [prelude](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFrameArguments.java#L1145-L1305), [unsupported](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/numeric/ProtosNumericOperationSupport.java#L120-L134).

**Upstream reference:** [pg](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/call/CallDispatchers.java#L340-L375), [pr](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/PRootNode.java#L107-L140).

**Generated/runtime evidence:** Generated paths reach demand/recognition helpers.

**Behavior and compilation/performance status:** Structural; exact error and caller paths remain to separate.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Separate error creation from dynamic handler selection.

**Responsible phase:** 2C,7A.

**Acceptance:** No demand solely to obtain effective Prelude; handlers correct.

## N12 — Argument header with alternate meanings

**Protos source:** [header](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFrameArguments.java#L1690-L1738), [args](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFrameArguments.java#L880-L953).

**Upstream reference:** [pg](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/call/CallDispatchers.java#L340-L375), [jscall](https://github.com/oracle/graaljs/blob/0d3eadf1b4d495a8860f0cc28a120d6ae694b922/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/nodes/function/JSFunctionCallNode.java#L1027-L1125).

**Generated/runtime evidence:** Original hasCompactHeader at 1717; no direct matching generated method.

**Behavior and compilation/performance status:** Structural; branching/array allocation survival unmeasured.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Compare stable slot meanings, setup and PE survival.

**Responsible phase:** 3B.

**Acceptance:** Stable argument semantics without new duplicate header or state.

## N13 — Caller demands for non-caller state

**Protos source:** [caller](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java#L548-L676), [unsupported](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/numeric/ProtosNumericOperationSupport.java#L120-L134), [args](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFrameArguments.java#L880-L953).

**Upstream reference:** [pr](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/PRootNode.java#L107-L140), [pg](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/call/CallDispatchers.java#L340-L375).

**Generated/runtime evidence:** No direct demand attribution from generated logs.

**Behavior and compilation/performance status:** Supported structurally, not performance attribution.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Inventory each NEEDS_EXACT_ACTIVATION consumer.

**Responsible phase:** 2,7A.

**Acceptance:** Only necessary dynamic caller data transported.

## N14 — Argument identity in frame recovery

**Protos source:** [reader](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosReadCallerFrameNode.java#L89-L209), [resume](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFrameArguments.java#L650-L710).

**Upstream reference:** [access](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.api.bytecode/src/com/oracle/truffle/api/bytecode/MaterializedLocalAccessor.java#L50-L325), [cont](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.api.bytecode/src/com/oracle/truffle/api/bytecode/ContinuationResult.java).

**Generated/runtime evidence:** Generated standard resume frame descriptor and frame identity.

**Behavior and compilation/performance status:** Same structural area as D6; source behavior and cost need tests.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Verify identity across split, reparse and suspension.

**Responsible phase:** 7B,7C.

**Acceptance:** Correct frame recovery via standard APIs and stable semantics.

## N15 — Original target vs effective target

**Protos source:** [dispatch](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFunctionCallDispatchers.java#L1620-L1802).

**Upstream reference:** [pc](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/call/CallDispatchers.java#L109-L136).

**Generated/runtime evidence:** Dispatcher factory direct/indirect generated classes.

**Behavior and compilation/performance status:** Same structural issue as D7; causal cost open.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Inspect PIC guards and effective target preparation.

**Responsible phase:** 3A.

**Acceptance:** Correct effective executable through split and polymorphism.

## N16 — Stack inspection during continuation recovery

**Protos source:** [reader](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosReadCallerFrameNode.java#L89-L209), [resume](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFrameArguments.java#L650-L710), [continuation](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java#L10811-L11084).

**Upstream reference:** [cont](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.api.bytecode/src/com/oracle/truffle/api/bytecode/ContinuationResult.java), [ct](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/compiler/src/jdk.graal.compiler.test/src/jdk/graal/compiler/truffle/test/BytecodeDSLCompilationTest.java#L1385-L1476).

**Generated/runtime evidence:** ContinuationRootNodeImpl 164102; native resume protocol.

**Behavior and compilation/performance status:** Structural opportunity; no demonstrated safe deletion.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Prove nested suspension, resume, cancellation, frame identity.

**Responsible phase:** 1F,7C.

**Acceptance:** No redundant continuation machinery, preserve all semantics.

## N17 — ReturnHome and result representation

**Protos source:** [return](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/runtime/control/ProtosReturnHome.java#L33-L80), [continuation](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java#L10811-L11084).

**Upstream reference:** [return](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/main/java/org/truffleruby/language/control/FrameOnStackMarker.java), [cont](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.api.bytecode/src/com/oracle/truffle/api/bytecode/ContinuationResult.java).

**Generated/runtime evidence:** Continuation and return paths in root; no complete specific trace.

**Behavior and compilation/performance status:** Structural prior evidence; causal and memory effects unknown.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Test nonlocal return, invalid home and suspended owner.

**Responsible phase:** 7D.

**Acceptance:** Correct ReturnHome identity and control flow without unnecessary representation.

## N18 — Complex recognition of standard numeric operations

**Protos source:** [numeric](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/numeric/ProtosNumericSelectionNode.java#L70-L140), [unsupported](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/numeric/ProtosNumericOperationSupport.java#L120-L134), [recognition](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/protocols/values/ProtosStandardRecognition.java#L39-L95).

**Upstream reference:** [rbc](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/main/java/org/truffleruby/language/yield/CallBlockNode.java#L70-L116).

**Generated/runtime evidence:** NumericSelection generated frozen branches; new strict warning in separate recognition path.

**Behavior and compilation/performance status:** PERF080 changed numeric selection; closure residual cost not attributed to numeric recognition.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Inspect remaining guards and exact predicates; upstream equivalent per change.

**Responsible phase:** 8, F01.

**Acceptance:** Preserve redefinable messages and frozen standard semantics; strict gate green.

## N19 — Duplicate direct/indirect preparation

**Protos source:** [dispatch](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFunctionCallDispatchers.java#L1620-L1802).

**Upstream reference:** [pc](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/call/CallDispatchers.java#L109-L136), [rbc](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/main/java/org/truffleruby/language/yield/CallBlockNode.java#L70-L116).

**Generated/runtime evidence:** Generated separate invoke classes.

**Behavior and compilation/performance status:** Structural; duplicate hot work unproven.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Trace preparation and argument identity for direct/indirect.

**Responsible phase:** 3C.

**Acceptance:** Common semantics, no extra allocations or hidden fallback.

## N20 — Possible excessive lowering expansion

**Protos source:** [lowerer](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/lowering/CanonicalToBytecodeLowerer.java#L770-L971), [cells](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java#L1102-L1225), [callbacks](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java#L1375-L1505), [dispatch](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFunctionCallDispatchers.java#L1620-L1802).

**Upstream reference:** [jsdsl](https://github.com/oracle/graaljs/blob/9d3df3bf885faf268185587bb6c1de268c46fa91/graal-js/src/com.oracle.truffle.js.parser/src/com/oracle/truffle/js/parser/BytecodeFactory.java#L819-L889), [pc](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/call/CallDispatchers.java#L109-L136).

**Generated/runtime evidence:** Generated root 196,174 lines; closure outer Tier 2 IR 1549/13158 and 71,561 B; two inlining occurrences.

**Behavior and compilation/performance status:** Expansion cost demonstrated; attribution to lowering vs dispatch or other cause unknown.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Trace edges and PE surviving nodes, compare isolated changes.

**Responsible phase:** 3,4,6,8.

**Acceptance:** Reduce justified expansion and compilation cost without semantic regression.

## N21 — Context-dependent state retained in shared specialization

**Protos source:** [select](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosLexicalSelectionNode.java#L245-L390), [closure](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/runtime/lexical/ProtosClosureValue.java#L744-L782), [dispatch](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFunctionCallDispatchers.java#L1620-L1802).

**Upstream reference:** [pg](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/call/CallDispatchers.java#L340-L375), [jscall](https://github.com/oracle/graaljs/blob/0d3eadf1b4d495a8860f0cc28a120d6ae694b922/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/nodes/function/JSFunctionCallNode.java#L1027-L1125).

**Generated/runtime evidence:** Cached/shared selection classes exist; no proof of cross-context retention.

**Behavior and compilation/performance status:** Risk to investigate; no demonstrated leak in these batches.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Multi-context, actor and P ownership/retention tests.

**Responsible phase:** 1H,1I,3,4,9.

**Acceptance:** Independent guest state, shared compatible executable, no leak.

## N22 — Materialization, quickening and local profiles

**Protos source:** [cells](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java#L1102-L1225), [callbacks](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java#L1375-L1505), [boolean](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java#L163-L179).

**Upstream reference:** [tag](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/compiler/src/jdk.graal.compiler.test/src/jdk/graal/compiler/truffle/test/BytecodeDSLCompilationTest.java#L837-L975), [ct](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/compiler/src/jdk.graal.compiler.test/src/jdk/graal/compiler/truffle/test/BytecodeDSLCompilationTest.java#L1385-L1476), [access](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.api.bytecode/src/com/oracle/truffle/api/bytecode/MaterializedLocalAccessor.java#L50-L325).

**Generated/runtime evidence:** setCachedLocalTagInternal 16123/25924, stableTagsAssumption; 0 such events in extended Protos diagnostics.

**Behavior and compilation/performance status:** Mechanism demonstrated; historical invalidation causality open.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Trace concrete owner/local tag changes and continuation reconciliation.

**Responsible phase:** 1C,1E,1F,4,6,7.

**Acceptance:** Standard tag invariants and no new persistent deopt.

## F01 — Strict recognition virtual Predicate.test

**Protos source:** [recognition](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/protocols/values/ProtosStandardRecognition.java#L39-L95).

**Upstream reference:** No exact production-change precedent established yet; obtain before implementing..

**Generated/runtime evidence:** RecognizesNodeGen.execute:79; source Body.recognize:64; same warning both modes.

**Behavior and compilation/performance status:** Demonstrated strict failure before semantic completion. Not a new candidate regression.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Identify predicates, owner profiles and exact upstream language equivalent; memory/runtime benefit unmeasured.

**Responsible phase:** Isolated correction before candidate acceptance.

**Acceptance:** Both strict modes pass the same 81 cases without warning suppression; recognition and ownership semantics unchanged.

## F02 — Boolean boxing elimination gap

**Protos source:** [boolean](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java#L163-L179).

**Upstream reference:** [sl](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.sl/src/com/oracle/truffle/sl/bytecode/SLBytecodeRootNode.java#L104-L130), [access](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.api.bytecode/src/com/oracle/truffle/api/bytecode/MaterializedLocalAccessor.java#L50-L325).

**Generated/runtime evidence:** specializeSlotTag 16322/26123; no LOAD_LOCAL_BOOLEAN.

**Behavior and compilation/performance status:** Structural difference; no surviving allocation/benefit proof.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Viability with standard DSL and actual workloads; check generated tags and PE.

**Responsible phase:** 1C,8F.

**Acceptance:** Valid boolean representation with measurable benefit or simplification, no guest int.

## F03 — Dump-associated closure OOM

**Protos source:** [lowerer](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/lowering/CanonicalToBytecodeLowerer.java#L770-L971), [dispatch](https://github.com/guillermomolina/protos/blob/aea615670e90a4367202c060276f34240d24eeee/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFunctionCallDispatchers.java#L1620-L1802).

**Upstream reference:** No exact production-change precedent established yet; obtain before implementing..

**Generated/runtime evidence:** Inner root missing from dump captures but compiles without dump.

**Behavior and compilation/performance status:** Strong association; exact stack not established, not proven product defect.

**Memory:** No isolated retained-heap or allocation-rate attribution established for this record; check surviving allocations and retention where relevant.

**Pending evidence:** Only investigate dump stack if future graph need requires it; no runtime workaround.

**Responsible phase:** Diagnostic evidence limitation.

**Acceptance:** Do not count unavailable graph as compiled; retain no-dump trace and mark coverage gap.

## Additional exact reference anchors from historical report

The following links preserve the original source citations. Product links there refer to the prior revision; current source anchors above refer to the fixed baseline. Not all upstream behavior has been rerun in Phase 0.

- [PRootNode.java#L107-L140](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/PRootNode.java#L107-L140)
- [CallDispatchers.java#L340-L375](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/call/CallDispatchers.java#L340-L375)
- [JSFunctionObject.java#L77-L110](https://github.com/oracle/graaljs/blob/0d3eadf1b4d495a8860f0cc28a120d6ae694b922/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/runtime/builtins/JSFunctionObject.java#L77-L110)
- [CallDispatchers.java#L109-L136](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/call/CallDispatchers.java#L109-L136)
- [CallBlockNode.java#L70-L116](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/main/java/org/truffleruby/language/yield/CallBlockNode.java#L70-L116)
- [JSFunctionCallNode.java#L1027-L1125](https://github.com/oracle/graaljs/blob/0d3eadf1b4d495a8860f0cc28a120d6ae694b922/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/nodes/function/JSFunctionCallNode.java#L1027-L1125)
- [FunctionExpressionNode.java#L66-L84](https://github.com/oracle/fastr/blob/f9d9199e51b371f076b19456933ee395d28360bf/com.oracle.truffle.r.nodes/src/com/oracle/truffle/r/nodes/function/FunctionExpressionNode.java#L66-L84)
- [RFunction.java#L65-L85](https://github.com/oracle/fastr/blob/f9d9199e51b371f076b19456933ee395d28360bf/com.oracle.truffle.r.runtime/src/com/oracle/truffle/r/runtime/data/RFunction.java#L65-L85)
- [REnvTruffleFrameAccess.java#L108-L194](https://github.com/oracle/fastr/blob/f9d9199e51b371f076b19456933ee395d28360bf/com.oracle.truffle.r.runtime/src/com/oracle/truffle/r/runtime/env/frame/REnvTruffleFrameAccess.java#L108-L194)
- [ReadVariableNode.java#L280-L344](https://github.com/oracle/fastr/blob/f9d9199e51b371f076b19456933ee395d28360bf/com.oracle.truffle.r.nodes/src/com/oracle/truffle/r/nodes/access/variables/ReadVariableNode.java#L280-L344)
- [ReadVariableNode.java#L656-L805](https://github.com/oracle/fastr/blob/f9d9199e51b371f076b19456933ee395d28360bf/com.oracle.truffle.r.nodes/src/com/oracle/truffle/r/nodes/access/variables/ReadVariableNode.java#L656-L805)
- [FrameSlotChangeMonitor.java#L403-L465](https://github.com/oracle/fastr/blob/f9d9199e51b371f076b19456933ee395d28360bf/com.oracle.truffle.r.runtime/src/com/oracle/truffle/r/runtime/env/frame/FrameSlotChangeMonitor.java#L403-L465)
- [FrameSlotChangeMonitor.java#L678-L695](https://github.com/oracle/fastr/blob/f9d9199e51b371f076b19456933ee395d28360bf/com.oracle.truffle.r.runtime/src/com/oracle/truffle/r/runtime/env/frame/FrameSlotChangeMonitor.java#L678-L695)
- [FrameSlotChangeMonitor.java#L1261-L1281](https://github.com/oracle/fastr/blob/f9d9199e51b371f076b19456933ee395d28360bf/com.oracle.truffle.r.runtime/src/com/oracle/truffle/r/runtime/env/frame/FrameSlotChangeMonitor.java#L1261-L1281)
- [BlockDefinitionNode.java#L63-L88](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/main/java/org/truffleruby/language/methods/BlockDefinitionNode.java#L63-L88)
- [RubyProc.java#L43-L58](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/main/java/org/truffleruby/core/proc/RubyProc.java#L43-L58)
- [ReadDeclarationVariableNode.java](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/main/java/org/truffleruby/language/locals/ReadDeclarationVariableNode.java)
- [WriteDeclarationVariableNode.java](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/main/java/org/truffleruby/language/locals/WriteDeclarationVariableNode.java)
- [FrameOnStackMarker.java](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/main/java/org/truffleruby/language/control/FrameOnStackMarker.java)
- [InlinedAddNode.java#L25-L75](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/main/java/org/truffleruby/core/inlined/InlinedAddNode.java#L25-L75)
- [InlinedMulNode.java#L23-L65](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/main/java/org/truffleruby/core/inlined/InlinedMulNode.java#L23-L65)
- [CoreMethodAssumptions.java#L35-L130](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/main/java/org/truffleruby/core/inlined/CoreMethodAssumptions.java#L35-L130)
- [InlinedOperationNode.java#L22-L45](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/main/java/org/truffleruby/core/inlined/InlinedOperationNode.java#L22-L45)
- [JSFunctionExpressionNode.java#L150-L193](https://github.com/oracle/graaljs/blob/0d3eadf1b4d495a8860f0cc28a120d6ae694b922/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/nodes/function/JSFunctionExpressionNode.java#L150-L193)
- [WithTargetNode.java#L86-L116](https://github.com/oracle/graaljs/blob/0d3eadf1b4d495a8860f0cc28a120d6ae694b922/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/nodes/access/WithTargetNode.java#L86-L116)
- [WithVarWrapperNode.java#L86-L116](https://github.com/oracle/graaljs/blob/0d3eadf1b4d495a8860f0cc28a120d6ae694b922/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/nodes/access/WithVarWrapperNode.java#L86-L116)
- [HasPropertyCacheNode.java#L89-L197](https://github.com/oracle/graaljs/blob/0d3eadf1b4d495a8860f0cc28a120d6ae694b922/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/nodes/access/HasPropertyCacheNode.java#L89-L197)
- [VmObjectLike.java#L31-L52](https://github.com/apple/pkl/blob/fd141d3d8636cc4e1216a07dd572b07d7907bfd2/pkl-core/src/main/java/org/pkl/core/runtime/VmObjectLike.java#L31-L52)
- [ApplyVmFunction1Node.java#L72-L87](https://github.com/apple/pkl/blob/fd141d3d8636cc4e1216a07dd572b07d7907bfd2/pkl-core/src/main/java/org/pkl/core/ast/lambda/ApplyVmFunction1Node.java#L72-L87)
- [SLBytecodeRootNode.java#L104-L130](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.sl/src/com/oracle/truffle/sl/bytecode/SLBytecodeRootNode.java#L104-L130)
- [LLVMReadNode.java](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/sulong/projects/com.oracle.truffle.llvm.runtime/src/com/oracle/truffle/llvm/runtime/nodes/vars/LLVMReadNode.java)
- [EspressoFrame.java](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/espresso/src/com.oracle.truffle.espresso/src/com/oracle/truffle/espresso/nodes/EspressoFrame.java)
- [GenerateBytecode.java#L348-L365](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.api.bytecode/src/com/oracle/truffle/api/bytecode/GenerateBytecode.java#L348-L365)
- [MaterializedLocalAccessor.java#L50-L325](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.api.bytecode/src/com/oracle/truffle/api/bytecode/MaterializedLocalAccessor.java#L50-L325)
- [9d3df3bf885faf268185587bb6c1de268c46fa91](https://github.com/oracle/graaljs/commit/9d3df3bf885faf268185587bb6c1de268c46fa91)
- [JSBytecodeRootNode.java#L2520-L2580](https://github.com/oracle/graaljs/blob/9d3df3bf885faf268185587bb6c1de268c46fa91/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/nodes/bytecode/JSBytecodeRootNode.java#L2520-L2580)
- [JSBytecodeRootNode.java#L2980-L3060](https://github.com/oracle/graaljs/blob/9d3df3bf885faf268185587bb6c1de268c46fa91/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/nodes/bytecode/JSBytecodeRootNode.java#L2980-L3060)
- [JSBytecodeRootNode.java#L3080-L3250](https://github.com/oracle/graaljs/blob/9d3df3bf885faf268185587bb6c1de268c46fa91/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/nodes/bytecode/JSBytecodeRootNode.java#L3080-L3250)
- [JSBytecodeRootNode.java#L653-L662](https://github.com/oracle/graaljs/blob/9d3df3bf885faf268185587bb6c1de268c46fa91/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/nodes/bytecode/JSBytecodeRootNode.java#L653-L662)
- [BytecodeFactory.java#L819-L889](https://github.com/oracle/graaljs/blob/9d3df3bf885faf268185587bb6c1de268c46fa91/graal-js/src/com.oracle.truffle.js.parser/src/com/oracle/truffle/js/parser/BytecodeFactory.java#L819-L889)
- [BytecodeFactory.java#L930-L987](https://github.com/oracle/graaljs/blob/9d3df3bf885faf268185587bb6c1de268c46fa91/graal-js/src/com.oracle.truffle.js.parser/src/com/oracle/truffle/js/parser/BytecodeFactory.java#L930-L987)
- [BytecodeTranslator.java#L752-L825](https://github.com/oracle/graaljs/blob/9d3df3bf885faf268185587bb6c1de268c46fa91/graal-js/src/com.oracle.truffle.js.parser/src/com/oracle/truffle/js/parser/BytecodeTranslator.java#L752-L825)
- [BytecodeDSLCompilationTest.java#L837-L975](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/compiler/src/jdk.graal.compiler.test/src/jdk/graal/compiler/truffle/test/BytecodeDSLCompilationTest.java#L837-L975)
- [BytecodeDSLCompilationTest.java#L1385-L1476](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/compiler/src/jdk.graal.compiler.test/src/jdk/graal/compiler/truffle/test/BytecodeDSLCompilationTest.java#L1385-L1476)
- [IterationScopeNode.java#L69-L118](https://github.com/oracle/graaljs/blob/0d3eadf1b4d495a8860f0cc28a120d6ae694b922/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/nodes/function/IterationScopeNode.java#L69-L118)
- [BlockScopeNode.java#L151-L280](https://github.com/oracle/graaljs/blob/0d3eadf1b4d495a8860f0cc28a120d6ae694b922/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/nodes/function/BlockScopeNode.java#L151-L280)
- [ContinuationResult.java](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.api.bytecode/src/com/oracle/truffle/api/bytecode/ContinuationResult.java)
- [ContinuationRootNode.java](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.api.bytecode/src/com/oracle/truffle/api/bytecode/ContinuationRootNode.java)
- [ExecutionContext.java#L250-L367](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/runtime/ExecutionContext.java#L250-L367)
- [ContinuationResult.java#L120-L174](https://github.com/oracle/graal/blob/db58d6521e3030e12eb3a26bfb1a92f0123c6de9/truffle/src/com.oracle.truffle.api.bytecode/src/com/oracle/truffle/api/bytecode/ContinuationResult.java#L120-L174)
- [db58d6521e3030e12eb3a26bfb1a92f0123c6de9](https://github.com/oracle/graal/commit/db58d6521e3030e12eb3a26bfb1a92f0123c6de9)
- [8315e7d6ba8203d81e1c444400f2644b2793e406](https://github.com/oracle/graalpython/commit/8315e7d6ba8203d81e1c444400f2644b2793e406)
- [0d3eadf1b4d495a8860f0cc28a120d6ae694b922](https://github.com/oracle/graaljs/commit/0d3eadf1b4d495a8860f0cc28a120d6ae694b922)
- [9c129173b0a6ee918ad60952f9216df99af4634b](https://github.com/truffleruby/truffleruby/commit/9c129173b0a6ee918ad60952f9216df99af4634b)
- [7b025988a922a73286d1326e1eddc1ca39d3f569](https://github.com/oracle/graal/commit/7b025988a922a73286d1326e1eddc1ca39d3f569)
- [f9d9199e51b371f076b19456933ee395d28360bf](https://github.com/oracle/fastr/commit/f9d9199e51b371f076b19456933ee395d28360bf)
- [fd141d3d8636cc4e1216a07dd572b07d7907bfd2](https://github.com/apple/pkl/commit/fd141d3d8636cc4e1216a07dd572b07d7907bfd2)
