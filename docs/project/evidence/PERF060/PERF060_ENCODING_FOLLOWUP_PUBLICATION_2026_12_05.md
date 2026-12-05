# PERF060 — Portable Encoding follow-up: publication and acceptance

Date: 2026-12-05

## Publication identity

- Owning issue: [PERF060 #1291](https://github.com/guillermomolina/protos/issues/1291).
- Integrated [PR #1309](https://github.com/guillermomolina/protos/pull/1309), product revision [379c6fa63685c39a5954cfbd577bfda3b4df8e75](https://github.com/guillermomolina/protos/commit/379c6fa63685c39a5954cfbd577bfda3b4df8e75).
- Head 8311847efd074ca102e38d2e9ee3d73b39d2a274; base 3c90223c1e7bd138cc1f4c6bd688d841dd4246e5; original PR merge checkout 2fc33ae8d8ad961d624080d44f2c6af4a632b21b. Git commit metadata verifies identical tree 8cd4f4afe29ae4c3866381f38c1858108e9799f6 for head, PR merge checkout and integrated product.
- 14 files, +862/-39; [pending changelog fragment](https://github.com/guillermomolina/protos/blob/379c6fa63685c39a5954cfbd577bfda3b4df8e75/changelog/pending/PERF060-encoding-followup.md). No version increment, consolidated changelog or normative specification change. No public release claimed.
- Extends the [original String publication record](PERF060_TRUFFLE_STRING_PUBLICATION_AND_ACCEPTANCE_2026_12_05.md), which remains historical evidence.

## Implementation and source authority

Portable UTF-8, UTF-16LE/BE and ISO-8859-1 one-shot codecs operate on canonical TruffleString data using cached codec nodes in the existing builtin call root. Encoding adopts freshly allocated, exclusively owned octets; decoding validates one owned snapshot before canonical conversion, with the established malformed-input replacement algorithm retained. Strict validity, BOM policy, fresh open Bytes, Unicode scalar semantics, dynamic selection, host codecs and streaming behavior remain covered. No JSON algorithm changes or new execution infrastructure.

Pinned GraalPy 25.6.5.1, commit 8315e7d6ba8203d81e1c444400f2644b2793e406: [CodecsModuleBuiltins.java](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/builtins/modules/CodecsModuleBuiltins.java#L227-L455), CodecsEncodeToJavaBytesNode.encode/fastPath and CodecsDecodeNode.decode, specialized cached GetCodeRangeNode, IsValidNode, SwitchEncodingNode, CopyToByteArrayNode and FromByteArrayNode; [StringBuiltins.GetNewargsNode](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/builtins/objects/str/StringBuiltins.java#L541-L558) demonstrates no-copy construction from immutable bytes. Truffle 25.6.5.1 revision db58d6521e3030e12eb3a26bfb1a92f0123c6de9. These are implementation precedents, not imported guest semantics. Applicable contract: [TEXT_IO](https://github.com/guillermomolina/protos/blob/379c6fa63685c39a5954cfbd577bfda3b4df8e75/spec/io/TEXT_IO.md), [VALUES_AND_COLLECTIONS](https://github.com/guillermomolina/protos/blob/379c6fa63685c39a5954cfbd577bfda3b4df8e75/spec/semantics/VALUES_AND_COLLECTIONS.md).

## Quantitative acceptance

The owner explicitly accepts the follow-up after reporting that another agent measured approximately 25% lower elapsed time in both direct and parallel WEB016 workloads. The owner rejected the earlier assistant-suggested measurement procedure. Use the approximate owner-reported result as the acceptance observation; do not treat the earlier experimental timings in the issue history as the final measurement or infer exact elapsed times, executable checksums, repeated trials, statistical confidence, scaling guarantees or a universal speedup. The benchmark was on a local Native candidate, not an independently measured clean merge artifact. No repeat campaign requested. No WEB016 production cutover or release authorization inferred.

## Functional and CI evidence

- Maintainer reports clean git diff check, successful test compilation, 167/167 focused Java tests, make check-all PASS and 1600/1600 Protos conformance (28 added guest cases).
- Local Native Image build PASS, 99.63 MiB executable, 2m01s image generation, 2m36s total, 5.53 GiB peak RSS; built from bdc770dfd54acc1ceab8bbc670abff631f58697e with the 13 follow-up source/test edits. Final owner reports all local tests pass.
- [Mandatory PR CI 47507837890](https://github.com/guillermomolina/protos/actions/runs/47507837890): attempt 1 failed Java partition 3, 1875 tests, 1 failure, 1 error, 13 skipped. [Exact failed job](https://github.com/guillermomolina/protos/actions/runs/47507837890/job/145636766661): ProtosEmbeddingLifecycleTest.cancellingABusyEntryClosesWithoutBlockingAndLeavesOtherContextsRunning:267 (cancellation classification assertion); ProtosHttpHostFactoryIntegrationTest.rootActorFailureTerminatesTheProcessAndRetiresEveryWorker:358 (SocketTimeoutException awaiting EOF after Process termination). Neither affected test file changed in this PR. No established causal link to PERF060; cancellation test calls Encoding.encode before the busy loop.
- Both individual cases passed locally, 2/2; the diagnostic cancellation exception was the expected PolyglotException. Temporary diagnostic test edit was not part of the published PR.
- [CI Diagnostics 47509583595](https://github.com/guillermomolina/protos/actions/runs/47509583595), same head, shard 3: 1875 tests, 0 failures, 0 errors, 13 skipped. Non-authoritative diagnostic only.
- Mandatory PR CI attempt 2: completed SUCCESS, all 20 jobs including protos-pr-exhaustive successful; exact head and integrated tree verified. The failed attempt remains evidence and is not erased by the successful rerun.

## Disposition

PERF060 follow-up integrated and accepted by the owner; close completed without leaving it in review. The intermittent HTTP failure matches the previously recorded [BUG038 #1132](https://github.com/guillermomolina/protos/issues/1132); cancellation classification also requires independent investigation. Neither is claimed repaired here. No retry policy, timeout relaxation, skipped test or production workaround introduced. No claim that all String scaling questions have been quantitatively resolved. PERF059 remains separate and WEB016 production acceptance is outside this scope.
