# D281-C — Comparative research, invariant delta and owner approval

Date: 2026-12-07. [Selected contract](../../decisions/language/D281_C_EXPLICIT_VARIADIC_FFM_BINDINGS_SELECTED_2026_12_07.md). [D281 #1377](https://github.com/guillermomolina/protos/issues/1377), [I195 #1380](https://github.com/guillermomolina/protos/issues/1380), [approval](https://github.com/guillermomolina/protos/issues/1377#issuecomment-7483647259). This is a bounded record of the investigation actually performed and its limits, not a claim that every required research or execution gate has passed.

## Product evidence

Primary inspection revision [52c37d8a8bff0ec602657579ee1e5b43498148e3](https://github.com/guillermomolina/protos/commit/52c37d8a8bff0ec602657579ee1e5b43498148e3). At coordination, main [c5e7099f5038fe4c38521899debaa4413f94cd43](https://github.com/guillermomolina/protos/commit/c5e7099f5038fe4c38521899debaa4413f94cd43) is one I193 commit ahead; comparison showed no FFI/provider/signature metadata changes. Inspected AGENTS.md, AGENTS.work/DESIGN.md, AGENTS.work/REFERENCE.md, spec/AGENTS.md, src/AGENTS.md, protos/AGENTS.md and coordination rules. Some long reads were truncated; whole-document closure is not claimed. No AGENTS.md found at providers/ or providers/ffm/. Product references:

- [FFI.md](https://github.com/guillermomolina/protos/blob/52c37d8a8bff0ec602657579ee1e5b43498148e3/spec/semantics/FFI.md): current explicit variadic exclusion, ordinary Closure binding, exact numeric domains, scope/authorization, lifetime, existing out/group rules and finite physical signature admission.
- [ACTORS.md](https://github.com/guillermomolina/protos/blob/52c37d8a8bff0ec602657579ee1e5b43498148e3/spec/concurrency/ACTORS.md), §§24J–24L: synchronous segment, trusted native exception, RootActor-only direct authority and non-transferability.
- [Bindings.protos](https://github.com/guillermomolina/protos/blob/52c37d8a8bff0ec602657579ee1e5b43498148e3/protos/lib/ffi/internal/Bindings.protos): shared declareBinding snapshots descriptor Array, validates declarations, builds signature via provider operations and returns ordinary Closure; no separate invocation mechanism.
- [FfmBinding.java](https://github.com/guillermomolina/protos/blob/52c37d8a8bff0ec602657579ee1e5b43498148e3/providers/ffm/src/main/java/com/guillermomolina/protos/ffm/FfmBinding.java): Signature currently stores returns, parameters, preserving, computes physicalShape and arity separately, finite NATIVE_SHAPES; JVM group admission uses unbound downcall and actual constructor links a bound handle without variadic options. Existing carrier-only physical identity must include boundary for new signatures.
- [FfmTypes.java](https://github.com/guillermomolina/protos/blob/52c37d8a8bff0ec602657579ee1e5b43498148e3/providers/ffm/src/main/java/com/guillermomolina/protos/ffm/FfmTypes.java), [FfmValueOperations.java](https://github.com/guillermomolina/protos/blob/52c37d8a8bff0ec602657579ee1e5b43498148e3/providers/ffm/src/main/java/com/guillermomolina/protos/ffm/FfmValueOperations.java), [FfmSession.java](https://github.com/guillermomolina/protos/blob/52c37d8a8bff0ec602657579ee1e5b43498148e3/providers/ffm/src/main/java/com/guillermomolina/protos/ffm/FfmSession.java): existing scalar admission/carriers, signature composition and library/symbol/signature cache. Signed and unsigned narrow physical carriers require care when promoted. Fixed paths should not pay per-call dynamic linking.
- [ProtosLinuxConfinedFilesystemNative.java](https://github.com/guillermomolina/protos/blob/52c37d8a8bff0ec602657579ee1e5b43498148e3/src/main/java/com/guillermomolina/protos/execution/host/io/ProtosLinuxConfinedFilesystemNative.java) and [reachability metadata](https://github.com/guillermomolina/protos/blob/52c37d8a8bff0ec602657579ee1e5b43498148e3/src/main/resources/META-INF/native-image/com.guillermomolina/protos/reachability-metadata.json): existing internal syscall downcall with firstVariadicArg(1) and matching metadata, not proof of public variadic FFM admission.
- Test discovery identified ProtosI144FfmFixtureAbiTest.java, ProtosStandardLibraryModuleResolverTest.java and protos/tests/foreign-provider/ffm-{scalar-layout-abi,pointers,groups,groups-unregistered-native,groups-unregistered-jvm,root-actor,native-memory}.protos, plus protos/tests/library/ffi/declarations-and-denial.protos. Targeted inventory, not an exhaustive read of every test.
- [D261-R2 P4-C selected](https://github.com/guillermomolina/protos-project-docs/blob/89e99f2ee37c586bb82b0630655bd47420a603b2/docs/project/decisions/language/D261_R2_P4_C_EXACT_PUBLIC_FFM_CONTRACT_SELECTED_2026_11_24.md), [D259 #1139](https://github.com/guillermomolina/protos/issues/1139), [D261 #1158](https://github.com/guillermomolina/protos/issues/1158), [PLAT078 prior evidence](https://github.com/guillermomolina/protos-project-docs/blob/3777832cee922dbebe0348d6fd02fd9934ecc8e2/docs/project/evidence/PLAT078/PLAT078_A1_NATIVE_FEASIBILITY_AND_OWNER_APPROVAL_2026_12_07.md): isolated owner-executed ctypes/PTy resize and active-handler preservation, not JVM/Native product conformance.

## Revision-bound external precedents

GraalPy revision [2dc738c7710826b330dfc8840e500d61e90b609d](https://github.com/oracle/graalpython/tree/2dc738c7710826b330dfc8840e500d61e90b609d):
- [NativePosixSupport.java](https://github.com/oracle/graalpython/blob/2dc738c7710826b330dfc8840e500d61e90b609d/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/runtime/NativePosixSupport.java#L393-L394): DowncallSignature with SINT32 and POINTER; getTerminalSize has TruffleBoundary and calls a fixed-arity POSIX helper. [posix.c](https://github.com/oracle/graalpython/blob/2dc738c7710826b330dfc8840e500d61e90b609d/graalpython/python-libposix/src/posix.c#L3085-L3094) uses ioctl. This is not a public variadic Java FFM precedent; no need to copy the C adapter.
- [ctypes callproc.c](https://github.com/oracle/graalpython/blob/2dc738c7710826b330dfc8840e500d61e90b609d/graalpython/com.oracle.graal.python.cext/modules/_ctypes/callproc.c#L877-L916): ffi_prep_cif_var carries fixed and total counts; dynamic argument selection and some platform-dependent behavior are not selected here.
- [GenerateNativeDowncallsProcessor.java](https://github.com/oracle/graalpython/blob/2dc738c7710826b330dfc8840e500d61e90b609d/graalpython/com.oracle.graal.python.processor/src/com/oracle/graal/python/processor/GenerateNativeDowncallsProcessor.java): generated exact descriptors and method handles; annotation does not itself establish a variadic boundary.

Graal revision [d8085a513a39cfc55805bb7f700f789b4736f0eb](https://github.com/oracle/graal/tree/d8085a513a39cfc55805bb7f700f789b4736f0eb):
- [LibFFISignature.java](https://github.com/oracle/graal/blob/d8085a513a39cfc55805bb7f700f789b4736f0eb/truffle/src/com.oracle.truffle.nfi.backend.libffi/src/com/oracle/truffle/nfi/backend/libffi/LibFFISignature.java): NeverDefault create accepts fixedArgCount, argCount and types; chooses prepareSignatureVarargs. [Native Image NFI substitution](https://github.com/oracle/graal/blob/d8085a513a39cfc55805bb7f700f789b4736f0eb/substratevm/src/com.oracle.svm.truffle.nfi/src/com/oracle/svm/truffle/nfi/Target_com_oracle_truffle_nfi_backend_libffi_LibFFIContext.java) uses ffi_prep_cif_var.
- Sulong [FunctionType.java](https://github.com/oracle/graal/blob/d8085a513a39cfc55805bb7f700f789b4736f0eb/sulong/projects/com.oracle.truffle.llvm.runtime/src/com/oracle/truffle/llvm/runtime/types/FunctionType.java), [NFIContextExtension.java](https://github.com/oracle/graal/blob/d8085a513a39cfc55805bb7f700f789b4736f0eb/sulong/projects/com.oracle.truffle.llvm.nativemode/src/com/oracle/truffle/llvm/nativemode/runtime/NFIContextExtension.java): getFixedArgs and explicit boundary in native signatures.
- [JLine FFMTerminalProviderLoader.java](https://github.com/oracle/graal/blob/d8085a513a39cfc55805bb7f700f789b4736f0eb/sdk/src/org.graalvm.shadowed.org.jline.jdk22/src/org/graalvm/shadowed/org/jline/terminal/impl/ffm/FFMTerminalProviderLoader.java): getUnixDowncalls registers precisely the jint/jint,jlong,address ioctl descriptor with firstVariadicArg(2). [FFM-API.md](https://github.com/oracle/graal/blob/d8085a513a39cfc55805bb7f700f789b4736f0eb/docs/reference-manual/native-image/FFM-API.md) documents metadata option; [configuration parser](https://github.com/oracle/graal/blob/d8085a513a39cfc55805bb7f700f789b4736f0eb/substratevm/src/com.oracle.svm.hosted.foreign/src/com/oracle/svm/hosted/foreign/ForeignFunctionsConfigurationParser.java) identifies it explicitly.
- [Java 25 Linker.Option](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/foreign/Linker.Option.html#firstVariadicArg(int)): use explicit first variadic index even for empty tail; promotions must be reflected in the descriptor/carriers. Exact installed-toolchain behavior remains to be demonstrated.

TruffleRuby [94a73b7dffb18d3ead99112ed4c104114b79d477](https://github.com/truffleruby/truffleruby/tree/94a73b7dffb18d3ead99112ed4c104114b79d477): [VariadicInvoker](https://github.com/truffleruby/truffleruby/blob/94a73b7dffb18d3ead99112ed4c104114b79d477/lib/truffle/ffi/variadic.rb), [type.rb](https://github.com/truffleruby/truffleruby/blob/94a73b7dffb18d3ead99112ed4c104114b79d477/lib/truffle/truffle/ffi_backend/type.rb): dynamic typed arguments and float-to-double promotion. These are relevant precedents but do not by themselves establish exact equivalence for every proposed Java method/annotation.

CPython ctypes, Python CFFI and Julia were discussed as alternative dynamic or typed-call models, not independently revision-audited here. Espresso, GraalJS, SimpleLanguage and Pkl did not yield an equally direct public variadic ABI precedent in the bounded review; exhaustive survey remains pending. Searched visible public Protos repos (website, adoption, benchmarks, VS Code extension, devcontainer, realworld example) for std:ffi and found no additional matches; this is not a full audit or evidence of absence. Linux is the target; BSD/macOS/Windows ABI differences must not be silently treated as supported. Availability/deployment of POSIX tcgetwinsize is not fully verified.

## GITHUB010 comparative review

A: keep current exclusion/defer; B: fixed-arity system alternatives; C0: explicitly specialized variadic signature with caller-supplied prepromoted types; C: explicit specialization with logical-domain-preserving C default promotions; D: dynamic typed tails at invocation. Scores are estimates, not measured evidence. The owner selected C.

| Criterion | A | B | C0 | C | D |
| --- | --- | --- | --- | --- | --- |
| Correctness/invariants | 5 unchanged | 4 only if equivalent | 5 explicit ABI | 5 logical and physical domains | 4 dynamic admission |
| Protos alignment | 3 limitation | 3 special alternatives | 5 existing FFM | 5 existing FFM | 3 enlarged model |
| Present proportionality | 3 defers need | 4 where available | 5 minimal | 4 bounded promotions | 2 speculative flexibility |
| Incremental growth | 2 later work | 2 case-by-case | 4 extendable | 5 additive | 4 broad but complex |
| Future resilience | 3 leaves option | 3 availability dependent | 4 add promotions later | 5 preserves options | 5 flexible |
| Scalability | 2 inaccessible calls | 2 separate exceptions | 5 reused binding | 5 reused binding | 3 more shapes/caches |
| Simplicity | 5 no change | 4 dispersed alternatives | 5 minimal | 4 specified promotions | 2 dynamic mechanism |
| Portability | 2 capability absent | 3 platform symbols | 4 linker ABI | 4 linker ABI | 4 linker ABI |
| Resource cost | 5 unchanged | 5 fixed call | 5 specialized | 5 specialized | 3 runtime selection |
| Failure/operability | 4 known restriction | 4 unavailable symbols | 5 pre-entry check | 5 exact logical check | 3 dynamic errors |
| Deferral/reversibility | 5 additive later | 4 replaceable | 5 additive | 5 additive | 3 harder API migration |
| Evidence/risk | 5 existing | 3 availability incomplete | 4 direct precedents | 4 precedents; untested | 3 more complexity |
| Total | 44 | 41 | 56 | 56 | 39 |

Confidence high for existing exclusion and ABI-level reasoning, medium for C/C0 integration and D complexity, lower for B across deployment platforms. C0 is the strongest objection: ioctl needs a pointer and a boundary, not narrow/floating promotions. C preserves already-defined logical descriptor domains, including f32's deliberate narrowing before widening; C0 makes these obligations consumer-specific. Equal scores do not settle the design; C is preferred for semantic consistency, and was explicitly approved. No new general conversion system or unrestricted dynamic admission justified. A remains viable deferral because initial LIB032 is independent, at the cost of a missing generic capability and future consumer work. B (tcgetwinsize, ncurses size/event, environment or external process) cannot guarantee the general C contract and may fail the physical-size or availability requirement. An ABI-incorrect fixed ioctl declaration, raw syscall bypass, production C adapter, new FFI provider or inferred types are rejected. D incurs per-call type/shape selection and unnecessary catalog/cache pressure; future-compatible does not mean future-preimplemented.

## GITHUB021 and implementation gates

Preserves D259 default-deny host authority and D261 G2/P2/P3-C1/P3-M3/P3-S2/N1/P4-C invariants except the explicit additive selected public scope: two new binding operations, boundary retained even for empty tail, narrow/f32 default promotions, restricted tail descriptor envelope. No changes to fixed APIs, general execution, Actor scheduling, ordinary guest types, trusted C semantics or borrow/release/custody rules. The only modified exclusion is the bounded variadic ABI subset. No other owner invariant is reopened. See the exact selected contract; no hidden broader approval.

I195 acceptance: native fixtures covering signed and unsigned boundaries (65535, reject 65536), f32 rounding/widening, signed zero/special values, mixed registers and stack, empty tail, distinct boundaries vs same carriers, fixed out physical position, correct cache identity and pre-entry refusals including native entry counters and borrow epoch. Verify fixed compatibility, preserving/non-preserving calls, RootActor and host alias authorization, pointer lifetime/session/nullability, exact registered/unregistered shapes on JVM and installed Native. Keep product changes Protos-first, Java limited to verified existing boundary equivalents. Later LIB032 PTY acceptance remains separate.

```text
OWNER_APPROVAL=EXPLICIT
SELECTED_CANDIDATE=D281-C
GITHUB010_COMPARISON=RECORDED_WITH_LIMITATIONS
GITHUB021_PRESENTED_DELTA=CONSISTENT
EXHAUSTIVE_READ_AND_REFERENCE_MAPPING=INCOMPLETE
TCGETWINSIZE_DEPLOYMENT_VERIFICATION=INCOMPLETE
JAVA_METHOD_ANNOTATION_BEHAVIOR_EQUIVALENCE=PARTIAL
JVM_VARIADIC_ABI_FEASIBILITY=NOT_RUN
INSTALLED_NATIVE_VARIADIC_ABI_FEASIBILITY=NOT_RUN
NORMATIVE_PRODUCT_PUBLICATION=NOT_PERFORMED
IMPLEMENTATION=NOT_PERFORMED
LIB032_END_TO_END_ACCEPTANCE=NOT_RUN
PERFORMANCE=NOT_MEASURED
```

The owner explicitly approved D281-C despite the previously disclosed gaps. Record the approval without claiming those gaps passed or silently waiving the original D281 closure contract. Formal closure requires the remaining verification and GITHUB015 structural reconciliation; I195 can perform the concrete implementation preflight and return any contradictory evidence to the decision owner.
