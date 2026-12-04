# PLAT083 — Owner selection of C and baseline custody

Date: 2026-12-04. This is the durable record of explicit owner selection of the bounded architecture direction, new source evidence and the remaining technical gates. It is not the final replacement ratification or production acceptance.

## Authority and scope

- [PLAT083 #1241](https://github.com/guillermomolina/protos/issues/1241); [I190 #1249](https://github.com/guillermomolina/protos/issues/1249).
- Preserve the historical [2026-12-03 B ratification](../../decisions/platform/PLAT083_SELF_HOSTED_FRONTEND_RATIFIED_2026_12_03.md), revision 0da57395aa72aae262e479bac5a27509c15ef3f2, except the explicitly reopened bootstrap representation and preparation choices. [Reopening and diagnostic evidence](2026-12-04-i190-b-bootstrap-performance-reopening.md), revision 73c86433c234af54cf22671afa8ff2b017edbdbf.
- After the comparative investigation and five-point proposal, the owner explicitly stated "ok pues aprobamos C entonces" on 2026-12-04 and authorized this bounded documentation commit/push and Issue coordination. C is selected, not merely a candidate for another owner choice. The proposal explicitly distinguished selection from final ratification and implementation readiness. Do not request approval of the same five points again; return only for a new substantive delta if necessary.

## Exact selected direction

1. Replace production runtime Surface-seed compilation with precompiled code using the existing Truffle Bytecode DSL serialization/deserialization mechanism.
2. Cover both the private compiler frontend and the finite standard Core code needed by application bootstrap, not just Lexer and Parser. Reuse prepared code, never live guest state. Preserve normal source compilation for nonmatching application Core overrides under the ratified CoreRoot contract.
3. Separate executable definitions from owner-local activation, Prelude, module, closure-capture and authority state. Use the existing bootstrap and single backend, not an alternate executor.
4. Retain the Protos-generated Surface seed as a potential build-time input to the existing canonicalizer, binding analyzer and lowerer; prove the exact generation/staging path. It must not be a production fallback. No new grammar or handwritten Java recognizer.
5. Defer C+ (compatible-context CallTarget reuse / context-policy change). Preserve the option without implementing it now. Independent Engines must work without forced Engine reuse, global Engine, global mutable parser or cross-Engine root cache.

Only the two related architectural invariants are reopened and approved here: the Surface seed is no longer the production executable preparation mechanism, and admitted precompiled standard Core code may be used for application bootstrap beyond private-frontend readiness. A mismatched/corrupt required distribution artifact fails closed; user-supplied names or paths alone cannot authorize an artifact. Unchanged custom Core sources may use an exactly admitted precompiled representation only if source identity, contents and relevant phase/contract match; modified sources use the ordinary Protos frontend, not a Java fallback.

Preserve all other ratified invariants: distribution-defined unique frozen Object, compatible Object override validation and CoreRoot precedence, lazy parse-only embedding without Process, owner-local private process-free compiler, cancellation/authority and isolation, one backend, I115 optimized hot paths, guest long/double/boolean, source/diagnostic/tooling parity, Standard Library ownership, no extra Actor/thread, no generic serializer or arbitrary guest heap persistence, no public bytecode format/API. Exact Java method/annotation/behavior precedents are mandatory for every proposed production Java change. No ARM64 extension.

## Revision and measurement custody

Remote product main at inspection: 194f2e5ac82273d90a6c205fe00d7ccc632c4e63 (0.4.281-SNAPSHOT). Remote i190-b: 923ba03232a34e96277a2531426f5a19327b35ea (0.4.274-SNAPSHOT). The exact pre-cutover parent of the initial I190-B integration commit e767afdba0b5e4c410a763367c9cc673757d1235 is [d8314be256e0cc667239ef166c595e4e02fcbc9d](https://github.com/guillermomolina/protos/commit/d8314be256e0cc667239ef166c595e4e02fcbc9d), PERF053, also 0.4.274-SNAPSHOT. Its ProtosSourceCompiler.compileBytecode still invokes the Java parser. Do not compare against moving main or infer JAR identity from version.

Owner terminal report now confirms current local HEAD and origin/i190-b both 923ba0323, local main points to d8314be25. The current worktree is dirty (13 modified paths):

```text
scripts/i190-a.py
scripts/native-generate-init-args.sh
src/main/java/com/guillermomolina/protos/execution/host/embedding/ProtosEmbeddingException.java
src/main/java/com/guillermomolina/protos/execution/host/embedding/ProtosLanguage.java
src/test/java/com/guillermomolina/protos/execution/compiler/optimizations/ProtosPerf053CapturedControlInliningTest.java
src/test/java/com/guillermomolina/protos/execution/frontend/ProtosCompilerFrontendTest.java
src/test/java/com/guillermomolina/protos/execution/frontend/ProtosI190AFrontendProbe.java
src/test/java/com/guillermomolina/protos/execution/integration/hosting/ProtosNativeGeneratedStructurePolicyTest.java
src/test/native/i190-a/reachability-metadata.json
tools/java_generated_bytecode_bci_compilation_check.py
tools/tests/test_java_generated_bytecode_bci_compilation_check.py
tools/tests/test_native_runtime_compilation_gate.py
tools/truffle_jvm_launch.py
```

This establishes current checkout identity, not retrospective identity of the earlier JFR/probe execution or exact dirty contents. Preserve the existing changes; inspect the local ProtosLanguage.java diff before assuming the remote registration policy is still current locally.

| JAR under target/ | Bytes |
| --- | ---: |
| original-protos-0.4.271-SNAPSHOT.jar | 6129549 |
| protos-0.4.271-SNAPSHOT.jar | 30974425 |
| original-protos-0.4.273-SNAPSHOT.jar | 6175812 |
| protos-0.4.273-SNAPSHOT.jar | 31020932 |
| original-protos-0.4.274-SNAPSHOT.jar | 6270456 |
| protos-0.4.274-SNAPSHOT.jar | 31115753 |

The searched $HOME/.m2/repository/com/guillermomolina/protos directory was absent. The target/runtime inventory includes truffle-api, truffle-runtime, truffle-compiler, polyglot and other dependencies at 25.6.5.1. No candidate JAR has yet been classified by class contents or proven to originate from the exact baseline revision. Inspect JAR entries and javap ProtosSourceCompiler/ProtosLanguage before using one. A Java-parser JAR from an older revision is only a provisional comparator, not an exact revision-bound baseline. No new benchmark executed or final suite acceptance claimed.

## Investigation findings and exact source references

Product paths below are relative to src/main/java/com/guillermomolina/protos at [923ba0323](https://github.com/guillermomolina/protos/tree/923ba03232a34e96277a2531426f5a19327b35ea).

- execution/host/embedding/ProtosCompilerFrontend.java: initialize/bootstrapEntered, recognizeInCompiler and SeedAdmission establish owner-local private Core, finite admitted seed and state machine. execution/host/embedding/ProtosSourceCompiler.java: compileSurface canonicalizes, analyzes bindings and lowers every admitted Surface seed. execution/modules/ProtosSourceFileLoader.java: load reads source and invokes parsePublic; execution/host/embedding/ProtosCoreBootstrap.java and execution/host/resources/ProtosEmbeddedProcess.java show application Core startup separately incurs parsing and lowering.
- execution/host/embedding/ProtosLanguageContext.java: bytecodeExecutionPlanForDefinitionMiss rebuilds a language-local executable projection; materializeFileSource deliberately uses cached(false), internal(true) for private compiler sources. Remote ProtosLanguage.java registration leaves the policy at EXCLUSIVE; do not casually change either policy.
- execution/bytecode/lowering/CanonicalToBytecodeLowerer.java: lowerRoot creates groups, sets uncached threshold to zero for semantic roots and freezes pending closure plans after create returns. Root emission depends on standardObjectPublished captured at lowerer construction, and emitBodyObjectLiteral/emitDefaultObjectLiteral embed the unique Object reference. Distinguish Object prepublication and subsequent compilation phases.
- execution/bytecode/activation/ProtosBytecodeRootNode.java: enableSerialization=true, transient semanticActivationRoot, nontrivial constant operands and caller-need metadata. Builder replay does not automatically reproduce all post-create side effects or transient metadata.
- execution/bytecode/activation/plans/ProtosClosureExecutionPlanCell.java, ProtosClosureExecutionPlan.java, ProtosBytecodeClosureExecutionPlan.java, ProtosSelectedCallbackPlan.java: group/root identity, canonical definition and binding analysis, language/source ownership, delayed plan construction and deferred callback lowering require exact reconstruction. Do not serialize live closure captures.
- ProtosObjectValue and ProtosClosureValue: preserve single root, frozen shared graph, existing Context-local execution projections and lexical/return-home semantics. Include rebuildForLanguage cost in investigation.
- Inspected ConstantOperand types include booleans, host indices, LocalRangeAccessor, LocalAccessor, LexicalFrameLayout, ProtosSelectedCallbackPlan, String, SourceSection, primitive arrays, ProtosNamedLexicalAccess, ProtosSlotMutation, ProtosStructuredPhase. LoadConstant additionally emits canonical closures, plan cells, guest literal carriers, null singleton and Object. This is an inventory of observed families, not a complete reachable seed codec census.

Pinned GraalPy [8315e7d6](https://github.com/oracle/graalpython/tree/8315e7d6ba8203d81e1c444400f2644b2793e406): freeze_modules.py: freeze_module compiles and writes co_code; ImpModuleBuiltins.importFrozenModuleObject/createCode separates code and module globals and calls cacheFrozenTarget; BytecodeDSLCodeUnit.createRootNode is @TruffleBoundary and explicitly avoids storing a deserialized root in an Engine-independent code unit; MarshalModuleBuiltins.PBytecodeDSLSerializer.serialize is @TruffleBoundary with a fresh typed Marshal per callback; BytecodeSupplier.createRootNode invokes generated deserialize with a fresh input and Marshal; PBytecodeDSLRootNode.MakeFunction has single/multi-context specializations and obtains captures/globals at execution; setMetadata restores code metadata; PythonLanguage has SHARED, areOptionsCompatible, initializeMultipleContexts and language-local cache methods. Do not copy Python guest int primitives or its source fallback. This is an architectural precedent, not a complete Protos method-level authorization.

Pinned Truffle [db58d652](https://github.com/oracle/graal/tree/db58d6521e3030e12eb3a26bfb1a92f0123c6de9): GenerateBytecode.enableSerialization, BytecodeRootNodes.serialize, BytecodeParser idempotence/side-effect constraint, BytecodeDeserializer idempotence, SerializationTutorial same-group root references via writeBytecodeNode/readBytecodeNode. Deserialization replays builder calls; it does not restore optimized machine code, remove JIT warmup across independent Engines or reconstruct arbitrary host metadata. Source identity, metadata reparse and repeated constant identity need particular care. TruffleLanguage.Registration defaults to EXCLUSIVE; sharing requires compatible options and sharing-enabled contexts. Installed version API verified in earlier evidence; complete release-aligned precedent audit still pending.

Prior art in [integrated candidate record](2026-12-02-integrated-generated-surface-bootstrap-candidate.md) remains relevant: GraalJS realm/worker boundaries, Espresso inner Context initialization, Sulong bitcode, SimpleLanguage deferred registration, Pkl parser/diagnostic boundary, Go/Rust/OCaml/OpenSmalltalk staged bootstrap. Additional verified [TruffleRuby RubyLanguage.java at c471940a](https://github.com/truffleruby/truffleruby/blob/c471940a665e60bfec89262c9ba757b1d9d4bc21/src/main/java/org/truffleruby/RubyLanguage.java): SHARED, initializeMultipleContexts, patchContext, areOptionsCompatible restricting sharing; not justification for a global Protos cache. SimpleLanguage at pinned Truffle uses SHARED and invalidates single-context assumption. V8/CPython are conceptual comparators only; no new exact source-method precedent asserted.

## Comparison and rationale

Preliminary scores from the owner-facing comparison (1–5, A/M/L confidence high/medium/low). These are qualitative judgments, not benchmarks.

| Dimension | B | Improved B | C | C+ | Defer |
| --- | --- | --- | --- | --- | --- |
| Correctness | 4/A | 4/M | 3/M | 3/L | 5/A |
| Protos alignment | 5/A | 5/A | 5/M | 4/M | 2/A |
| Present proportionality | 2/A | 4/M | 4/M | 2/M | 3/A |
| Incremental growth | 3/M | 4/M | 5/M | 4/M | 2/A |
| Future options | 4/M | 4/M | 4/M | 4/M | 3/M |
| Scalability | 1/A | 3/L | 4/L | 5/L | 4/M |
| Simplicity | 4/A | 4/M | 3/M | 2/M | 2/A |
| Portability | 5/A | 5/M | 4/M | 4/M | 5/A |
| Runtime/resource cost | 1/A | 3/L | 4/L | 4/L | 4/M |
| Failure/operability | 4/M | 4/M | 3/M | 3/L | 4/A |
| Reversibility | 4/A | 5/M | 4/M | 3/M | 2/A |
| Evidence/risk | 4/A | 3/M | 3/M | 2/L | 5/A |

B has the simplest demonstrated seed but unacceptable observed initialization overhead; improved B is a credible conservative counterargument (highest preliminary aggregate score, 48/60), without proof it can remove redundant lowering. C (46/60) removes work rather than simply accelerating it, aligns with GraalPy frozen code and addresses independent Engines, but codec and reparse risk remain. C+ adds broader sharing risk/cost before necessity is established; defer keeps product stable but retains two frontends temporarily. No arithmetic total overrides a hard invariant. Per-cell detailed rationale, complete normative and source audit and concrete performance feasibility remain outstanding under GITHUB010. Do not imply those gates passed.

## Next action and lifecycle

Finish the bounded C feasibility/implementation-input audit under PLAT083: reachable constant/metadata census (including identity/reparse, grouped closure cells, lazy callback plans, source and Object publication phase), exact installed-version and language-method precedent mapping, deterministic generation and artifact admission contract, pre-cutover baseline identity and focused acceptance. Preserve existing dirty branch and all unaffected functional/Native/conformance work; no new formal Issue or slice. No speculative C+, production code, version/changelog, product publication, repeated prior benchmarks, or full-suite rerun in this coordination task.

Use the existing public Polyglot reproducer only once exact comparator custody is established and a targeted measurement is expressly justified/authorized. Distinguish parse, private Core preparation/execution, app Core preparation/execution, JIT events, closure projection rebuilding, memory/close and warm costs. The prior proposed 90% recovery of excess first parse+execute latency is a provisional acceptance target, not a separately ratified threshold; use measured baseline to define the final gate. A C artifact must pass closure/default/nonlocal-return, source/reparse/instrumentation, isolation/cancellation, authority/CoreRoot, corruption/identity and JVM/installed Native parity, retain I115 and no shipped Java recognizer. Final integrated gate only after focal success.

DECISION_APPROVAL_PROVENANCE=PASS for the five-point C direction and explicitly described representation/selection deltas.
DECISION_INVARIANT_CONSISTENCY=PARTIAL: direction preserves the unaffected invariants by contract; exact reconstruction and compatibility audit incomplete.
FINAL_C_RATIFICATION=PENDING.
PLAT083 remains In progress for specific remaining technical work, not Review or Needs decision for the already-selected direction. I190-B remains Blocked on PLAT083 until the exact implementation contract is durably ratified; A remains published. Do not re-request approval of C's selected direction. No product tests/builds executed, no license-bearing files changed.
