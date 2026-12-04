# PERF056 — Composed bytecode operations publication and validation

Date: 2026-12-04.

## Publication identity

- Work item: [PERF056 #1284](https://github.com/guillermomolina/protos/issues/1284).
- PROTOS_REVISION: [3ec91f914328067144e6dacdf3a05a8b1472a96c](https://github.com/guillermomolina/protos/commit/3ec91f914328067144e6dacdf3a05a8b1472a96c).
- Source version: 0.4.283-SNAPSHOT; no distributed release is asserted.
- Commit: PERF056: Specialize composed unary calls and eliminate indexed primitive carrier materialization.

## Published implementation

The published diff changes nine paths: CanonicalToBytecodeLowerer.java, ProtosBytecodeRootNode.java, ProtosBytesValue.java, ProtosI115IndexedOperationTest.java, ProtosI115BytesDirectOperationTest.java, ProtosPerf006B2D2NestedArgumentCompositionTest.java, tools/java_local_accessor_pe_baseline.json, pom.xml and CHANGELOG.md. No specification, dependency or Standard Library source changes; no new production Java class or Bytecode DSL operation.

Nonterminal ordinary unary calls admit indexed reads and numeric arguments through existing CallUnaryMethod/CallBinaryMethod operations. SEND retains receiver-before-argument evaluation and effective method selection after argument completion, using the existing StackValue and continuation mechanisms. Indexed expression/numeric consumers share stack-result emission, preserving the previous explicit atPut numeric composition and its carrier-admission rule. Discarded indexed outcomes are cleared without loading; discarded composed unary results need not be materialized as guest numeric values.

Standard Bytes reads use indexedLongAt and the existing BinarySubscript outcome LocalAccessor.setLong, retaining unsigned octets, index checks, selection guards and the observable cached octet path. The PE topology baseline adds the exact constant-operand, bound-bytecode-node setLong site with PE_REACHABLE_PROVEN classification; this is a structural baseline, not a timing result. The previous cached octet path did not allocate a new object for each byte.

## Validation evidence

The human executor reported the following local results on the implementation before publication metadata was advanced:

- First focal Maven run: 99 tests, 3 failures and 1 error; compilation succeeded. The four failures were resolved with test-only changes: update the indexed append operation expectation without weakening its specialization assertion; recognize generated StackValue cleanup in composition ownership analysis; use the existing continuation authority for terminal transports; correct the object fixture's slot separators.
- Focused rerun of those four tests: 4/4 PASS, zero failures/errors/skips, BUILD SUCCESS (33.203 s). Exact warmed Bytes append observations: send STATE=128, c.CallBinaryMethod; composed STATE=16, c.CallUnaryMethod$CallStandardBytesAdd$unboxed; indexed STATE=128, c.CallBinaryMethod. The expected specialization-state assertions passed, including slot redefinition/restoration. This does not establish that the indexed instruction itself was unboxed or that all generic slow-path code disappeared.
- Expanded selection: `mvn -Dtest='ProtosI115*Test,ProtosPerf038*Test,ProtosPerf040*Test,ProtosPerf049*Test,ProtosPerf053*Test' test`: 761 reported, 759 passed, 2 skipped, zero failures/errors, BUILD SUCCESS.
- Maintainer explicitly confirmed clean git diff --check, all local tests passing and the commit pushed. The final integrated transcript and skipped-test identities were not supplied; no independent test execution is claimed.

The regression coverage includes nested/staged equivalence, mixed indexed representations, unsigned Bytes octets and bounds, copy loops, explicit atPut numeric consumption, late selection, receiver retention, inherited/own slot changes, suspension without replay, and discarded effects and errors. The test census still checks composition ownership and result-local release; the standard append assertion still checks the exact specialization state.

## Scope and limitations

This is independent Core work originating in [PERF055 #1278](https://github.com/guillermomolina/protos/issues/1278); its earlier diagnostics are preserved in [PERF055 evidence](https://github.com/guillermomolina/protos-project-docs/blob/38d53c142de5709294bd487128d0f133f9a05f3b/docs/project/evidence/PERF055/PERF055_BYTES_DISPATCH_PUBLICATION.md).

The maintainer accepted publication and local validation as the closure gate without requesting repeated benchmarks. The original 115/112/115 instruction counts were pre-change diagnostics, not post-change measurements. No controlled speedup, allocation rate, OSR/deoptimization resolution, independent Native timing, or website deployment acceptance is established by this record. Remote CI [47334671530](https://github.com/guillermomolina/protos/actions/runs/47334671530) was in progress at inspection; its outcome is not claimed. WEB016 production integration remains independently owned.

This non-normative snapshot distinguishes published implementation, reported tests, structural evidence and unmeasured runtime performance.
