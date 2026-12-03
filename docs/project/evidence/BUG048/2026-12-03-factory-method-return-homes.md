# BUG048 — Factory-created method return homes

Date: 2026-12-03. Non-normative, revision-bound implementation and validation evidence.

- Owning issue: [BUG048 #1255](https://github.com/guillermomolina/protos/issues/1255).
- Discovery and downstream acceptance: [WEB016 #12](https://github.com/guillermomolina/protos-website/issues/12).
- Reproduced Native baseline: [e7d6cb355f7a3b418f7aafb86e250ceb802cf6c8](https://github.com/guillermomolina/protos/commit/e7d6cb355f7a3b418f7aafb86e250ceb802cf6c8), 0.4.266-SNAPSHOT.
- PROTOS_REVISION: [11e7b764597fa7387bc9297fe96efaa2db419342](https://github.com/guillermomolina/protos/commit/11e7b764597fa7387bc9297fe96efaa2db419342), `BUG048: Restore method return homes for factory-created Closure slots`, 0.4.268-SNAPSHOT (POM and changelog verified).

## Defect and published repair

A Closure stored in an object slot by a factory retained the factory's lexical return home. An immediate method send incorrectly selected that captured home after the factory had completed. The existing [CALLABLES §§10–14](https://github.com/guillermomolina/protos/blob/11e7b764597fa7387bc9297fe96efaa2db419342/spec/semantics/CALLABLES.md) contract instead establishes an invocation-owned method home; ordinary invocation of an extracted Closure retains its lexical capture. [D254-A #1103](https://github.com/guillermomolina/protos/issues/1103) remains unchanged.

The published 17-file delta contains seven production Java files, five Protos conformance files, three Java test files, POM and changelog. No specification change, new production class, node, exception type or B5 layout change. Selection, ownership, Task binding and transfer consumption use the existing invocation role. An observable method gets a fresh physical home; a source executable with the existing unobservability proof can use the marker, regardless of its captured home. Ordinary capture, receiver binding, ensure, continuation and foreign-Task behavior retain their existing mechanisms. Identity caching distinguishes the B5 role; shared-target and indirect dispatch select the home for the actual invocation. The original I115 admission helper and lowering remain unchanged. No blanket prohibition of non-local-return inlining or new recovery path was introduced.

## Comparative implementation evidence

The original investigation inspected GraalPy CallDispatchers.java (FunctionCachedInvokeNode.callFunctionCached, callFunctionCachedCt, callFunctionMegamorphic and FunctionDirectInvokeNode.doDirect; existing specialization/cache/inline patterns) and TruffleSOM at revision [61d888d358c09646d24849b08bcb5a16a278981a](https://github.com/SOM-st/TruffleSOM/commit/61d888d358c09646d24849b08bcb5a16a278981a), MethodGenerationContext.makeOuterCatchNonLocalReturn, needsToCatchNonLocalReturn and assembleMethod, plus ReturnNonLocalNode.executeGeneric, CatchNonLocalReturnNode.executeGeneric and ReturnLocalNode.executeGeneric. The comparison supports selecting the dynamic return owner and retaining existing proof-driven local execution, not importing another language's semantics. GraalPy revision identity was not retained in the handoff; its method names are navigation evidence, not a pinned source attestation.

## Human-executed validation

Focal tests ran on the pre-version-bump 0.4.267-SNAPSHOT candidate; the published commit includes the version/changelog transition to 0.4.268-SNAPSHOT. The maintainer subsequently reported all local tests passing, clean git diff --check and successful push.

| Gate | Result |
| --- | --- |
| Java/Truffle DSL compilation and test compilation | PASS |
| ProtosPerf025VirtualReturnHomeTest | 21/21 |
| ProtosNonLocalReturnTest | 18/18 |
| ProtosI115ARuntimeAdmissionTest | 32/32 |
| ProtosI115H7MethodCallConvergenceTest | 45/45 |
| JVM package | BUILD SUCCESS |
| nonlocal-and-escaped-return.protos | 16/16 |
| array-iteration.protos | 10/10 |
| for-contextual-syntax.protos | 24/24 |
| range-callbacks-and-control.protos | 22/22 |
| contextual-return.protos | 17/17 |
| make check / make test | PASS, maintainer-reported final local validation |
| git diff --check | PASS, maintainer-reported |

116 Java and 89 Protos focal tests passed with no failures. Java focal run: zero errors/skips. The earlier three-new-test run is included in these counts, not counted again. The new I115-A test took 0.699 s in isolation. H7 returned 499500; DSL_FULL module=38, identity=5, run=81.

Packaged JVM functional probes with CompileImmediately and synchronous compilation returned bubble-sort=89440 and method-call=499500, both exit 0. Traces contained completed compilations but did not identify both intended run roots; the Graal IR-node comparison is **inconclusive**. No benchmark was repeated, no throughput or graph-parity result is claimed.

## Acceptance boundary

The product fix is published and locally validated. No installed-Native rerun of the original reproducer, WEB016 Cache/Outbound acceptance, exact graph comparison, independent CI result, or public release artifact has been supplied. These are distinct from the maintainer's local green report; the explicitly requested Native and website acceptance in BUG048 remain unverified. WEB016 must not be closed or declared accepted from this evidence. No new design approval or semantics change is implied.

Evidence provenance: maintainer-supplied local logs and final report; exact product publication, changed files, POM and changelog verified through GitHub. No independent execution of product tests is claimed.
