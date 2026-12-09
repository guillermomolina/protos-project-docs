# BUG054 — Native deoptimized frame inspection failure: diagnosis and publication

Date: 2026-12-09

## Identity and authority

- Owning issue: [BUG054 #1445](https://github.com/guillermomolina/protos/issues/1445).
- Product base: [7274b193df2deb0bbcc450b36ad0518e6b6c99e8](https://github.com/guillermomolina/protos/commit/7274b193df2deb0bbcc450b36ad0518e6b6c99e8).
- Product publication: [PR #1446](https://github.com/guillermomolina/protos/pull/1446), merged at [1657516761332b97ad87fe8c9486daa511c7293f](https://github.com/guillermomolina/protos/commit/1657516761332b97ad87fe8c9486daa511c7293f) at 13:23:38 UTC.
- Tested PR head: 5e3c4aebcc2bfa203cd481ac1028cbc7bf57275c; tested and integrated Git tree: d540fa7a78ba879e39efc7d6517eec5963f6bb66.
- Development cycle: 0.4.287-SNAPSHOT. GraalVM CE / Truffle 25.6.5.1, Linux x86_64.
- Historical related work: [PERF049 #1230](https://github.com/guillermomolina/protos/issues/1230), [PR #1319](https://github.com/guillermomolina/protos/pull/1319), [9f8adc779bacb54c474d53595b427020ec7b77dd](https://github.com/guillermomolina/protos/commit/9f8adc779bacb54c474d53595b427020ec7b77dd); [BUG044 #1225](https://github.com/guillermomolina/protos/issues/1225) had previously admitted one typed call route.

This is non-normative defect evidence. No new language behavior or architecture is approved. The governing callable, execution/control and task contracts remain unchanged.

## Symptom and diagnosis

An intermittent Native website failure stopped accepting HTTP requests after an Actor encountered an UnsupportedOperationException: `Local 5 is illegal, not object`. The process could remain alive with idle carriers. The failure was reproduced during caller recovery and also during exception stack-trace construction. GDB captured the failing `OptimizedTruffleRuntime.FrameVisitor.visitFrame` invocation of `SubstrateInspectedFrame.getLocal(5)` before the language visitor ran, during inspection of a deoptimized `OptimizedCallTarget.callRoot` frame (source line 587). Local 5 was described by frame metadata as Object / DefaultConstant (null), while its virtual-frame ConstantEntry was absent.

The installed Truffle runtime bytecode retained the null frame local using a reachability fence. The observed failure is not evidence that Protos dropped the local or that the local should have been an illegal value. In the released SubstrateVM implementation, `Deoptimizer.constructTargetFrame` verifies constant values without requiring physical entries; `VirtualFrame.getConstant` treats an absent entry as Illegal instead of consulting constant metadata. The standalone experiment establishes the failure independently of Protos; a proposed upstream constant-recovery fix has not been implemented or validated.

Exact release references:

- [OptimizedCallTarget.callRoot](https://github.com/oracle/graal/blob/vm-25.6.5.1/truffle/src/com.oracle.truffle.runtime/src/com/oracle/truffle/runtime/OptimizedCallTarget.java#L582-L598).
- [OptimizedTruffleRuntime.FrameVisitor](https://github.com/oracle/graal/blob/vm-25.6.5.1/truffle/src/com.oracle.truffle.runtime/src/com/oracle/truffle/runtime/OptimizedTruffleRuntime.java#L690-L697).
- [SubstrateStackIntrospection](https://github.com/oracle/graal/blob/vm-25.6.5.1/substratevm/src/com.oracle.svm.core/src/com/oracle/svm/core/stack/SubstrateStackIntrospection.java#L234-L269).
- [Deoptimizer.constructTargetFrame](https://github.com/oracle/graal/blob/vm-25.6.5.1/substratevm/src/com.oracle.svm.core/src/com/oracle/svm/core/deopt/Deoptimizer.java#L1436-L1570).
- [VirtualFrame.getConstant](https://github.com/oracle/graal/blob/vm-25.6.5.1/substratevm/src/com.oracle.svm.core/src/com/oracle/svm/core/deopt/VirtualFrame.java#L99-L105).

## Independent experimental evidence

A standalone Truffle language used a three-root call chain and two successive stack walks during compiled execution. The first walk was varied; the second was read-only. The maintainer ran the same experimental matrix on JVM and Native:

| Mode | JVM | Native |
| --- | --- | --- |
| root-deopt-read | PASS | PASS |
| root-deopt-write | PASS | FAIL |
| direct-deopt-write | PASS | PASS |
| root-select-write | PASS | FAIL |
| root-select-materialize | PASS | FAIL |

Each passing mode completed 10,000 calls: 399 interpreted and 9,601 compiled with virtual frames. Each failing Native mode failed on the second walk with the same Local 5 exception during compiled execution after virtual-frame materialization. Selective READ_WRITE or MATERIALIZE alone did not remove the defect. Earlier standalone frame and exception probes did not reproduce it without the typed root-call path. No performance conclusions are drawn.

The maintainer archived six experimental source/README files and logs, including matrix logs, GDB and website diagnostics, and the product diff, outside the product checkout. Local archive identity: `~/graalvm-frame-inspection-reproducer.tar.gz`; its contents and checksum are not remotely available for independent verification. The archive is not a public download. The independent upstream report remains to be prepared; Oracle's eventual fix is outside this product correction.

## Integrated implementation

The exact [published dispatcher](https://github.com/guillermomolina/protos/blob/1657516761332b97ad87fe8c9486daa511c7293f/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosFunctionCallDispatchers.java) restores ordinary direct calls in invokeUnobservableHome, invokeCapturedHome and FunctionDirectInvokeNode.invoke; ordinary indirect call in FunctionIndirectInvokeNode.invoke. It removes typed root selection and does not add alternative Native-only routes, suppress exceptions, change stack budgets, or disable runtime compilation.

Same-release peer equivalents: [GraalPy SimpleDirectInvokeNode.doDirect](https://github.com/oracle/graalpython/blob/vm-25.6.5.1/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/call/CallDispatchers.java#L113-L131) and [SimpleIndirectInvokeNode.doIndirect](https://github.com/oracle/graalpython/blob/vm-25.6.5.1/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/call/CallDispatchers.java#L152-L170). Existing task/return-home preparation, caller recovery, activation representation and continuation handling are retained. The original source license header was verified in the integrated revision.

The PR contains only the dispatcher (4 additions, 38 deletions) and [pending changelog fragment](https://github.com/guillermomolina/protos/blob/1657516761332b97ad87fe8c9486daa511c7293f/changelog/pending/BUG054.md) (4 additions). No version or normative specification change. The prior optimization's correctness admission is superseded for these routes; historical performance evidence is not erased. BUG044 is not resolved or rescheduled by this change.

## Validation

Maintainer-reported local evidence: successful Native product build; one complete original website request sequence (expected 200, 304, and 404 responses, including VALUES_AND_COLLECTIONS.md and final health check); both focused Java regression batches green; git diff --check PASS; make check-all PASS. The supplied check-all output records Java smoke 40/40 and Protos Core 1614/1614, static guards and Native runtime compilation inventory PASS, zero compilation blocklist and zero NeverPartOfCompilation findings. Two pre-existing baselined Local Range risks remain; no new risks were reported.

Remote evidence independently verified: [CI run 48309387622](https://github.com/guillermomolina/protos/actions/runs/48309387622), pull_request event, attempt 1, exact tested head 5e3c4aebcc2bfa203cd481ac1028cbc7bf57275c, completed success. All 20 jobs passed, including prepare, compilerability, native-image, Java serial and parallel shards, Protos core/library planning and suites, foreign tests, and [required exhaustive gate](https://github.com/guillermomolina/protos/actions/runs/48309387622/job/148330309025). Tested and integrated Git trees are identical. No additional CI attempts were needed.

Limits: two additional fresh-process website sequences requested during diagnosis have not been independently reported; the original failure was intermittent. No new maintained product regression test was included in the merged PR; existing focal and exhaustive coverage passed, and the standalone matrix is retained as diagnostic evidence, not a product test. The original Native binary's exact source identity was not established. No universal stability, performance gain, upstream correction, or deep-recursion resolution is claimed.

The bounded product fix is supported by the causal standalone matrix, captured product failure, exact dispatch delta, successful website sequence and exhaustive validation on the identical integrated tree. Additional website repetitions and public upstream submission remain residual follow-up, not evidence already obtained. The underlying Native Image defect remains reproducible with typed root calls.

## Cross-references

The exact product revision, PR, issue, source, fragment and CI identities above establish product publication. The final Issue comment must link this record at its exact project-record revision, not at moving main. No live Project status is asserted by this record.
