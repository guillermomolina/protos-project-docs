# PLAT084 — Compact builtin execution and caller demand: integrated checkpoint

Date: 2026-12-14 (UTC). This is incremental implementation and diagnostic evidence, not a new architecture decision or final strict-compilation acceptance.

## Authority and integration identity

- Owning issue: [PLAT084 #1366](https://github.com/guillermomolina/protos/issues/1366).
- Preserve the [ratified PLAT084-C architecture](../../decisions/platform/PLAT084_C_SHARED_EXECUTABLE_OWNERSHIP_RATIFIED_2026_12_07.md) and [previous incremental publication](2026-12-13-shared-executable-convergence-incremental-publication.md). No new semantic authority or architecture approval is inferred.
- [PR #1521](https://github.com/guillermomolina/protos/pull/1521), merged into main at 08:55:12 UTC; product revision [72c15ee12a68aafcd237cb15abd7de191305567b](https://github.com/guillermomolina/protos/commit/72c15ee12a68aafcd237cb15abd7de191305567b), 44 changed files.
- Base: `1a4b4ce2773a3ac12cc239986fc08ced0339fe53`. Substantive head: `1b0cfe62ab6266a1f5a526494a6945715b6e3777`. Finalized head: `16f2e72059adb47c258aae7b7109507dfc0eac2a`.
- Published implementation series: `0.4.292-SNAPSHOT`, verified in the exact integrated POM; [consolidated changelog](https://github.com/guillermomolina/protos/blob/72c15ee12a68aafcd237cb15abd7de191305567b/CHANGELOG.md). This is a main-branch integration, not a public release.

## Implementation boundary

The integrated PR includes structural matching capture accumulation, virtual-frame preservation during external lexical reads, ordinary invocation operands lowered on the Bytecode DSL operand stack, and avoidance of activation publication when crossing a compact frame with an already-selected Error transfer. It adds adopted operand-based String, Array, Encoding and String hash kernels, unifies eight exact-owner Core recognizers without merging declaration identities or guest authority, and registers exact caller demand adaptively. Task provenance, return-home custody and Error contracts are preserved by the implementation and regression coverage. No new B5 slots, alternative backend, guest-state sharing or language-semantic decision is introduced.

Release-aligned comparative references used during the builtin investigation: [GraalPy revision 8315e7d6](https://github.com/oracle/graalpython/tree/8315e7d6ba8203d81e1c444400f2644b2793e406), including BuiltinFunctionRootNode.execute, BuiltinBinaryCallNode.execute, BuiltinFunctions.IsInstanceNode.isInstance, ExecutionContext.CallContext and PassCallerFrameNode, IndirectCallData.CallerFlagsAssumptionSet, and PRaiseNode.raiseStatic. These references document the investigated precedent, not a claim that the two languages have identical semantics.

## Local validation reported by the maintainer

| Check | Result |
| --- | --- |
| Batch 21E | 198/198 passed |
| Batch 21F, excluding the six-test audit class | 463/463 passed |
| Batch 21F-R3 audit class | 6/6 passed |
| Distinct focal tests in these batches | 667/667 passed |
| URI diagnostic corpus | 4/4 passed |
| Post-rebase make check-all | Exit 0; 1,617/1,617 Core/tool cases passed |
| Generated BCI transitions | 558 total, 556 proven, 2 admitted dynamic, 0 risk, 0 unknown |

The exact native-provider inventory required reconciliation from 158 to 159 literal nativeClosure installation sites (Complex: one to two, with the same semantic operation set and 39 providers). The generated STRUCTURED_FINISH handler topology changed from bci+4 to bci+8; the candidate baseline delta was restricted to that one proven transition. The final gate passed after reconciliation.

## Independently verified remote acceptance

- [FULL CI run 49246583434](https://github.com/guillermomolina/protos/actions/runs/49246583434): all 30 jobs returned by the first-page connector listing succeeded; this listing alone is not a complete job census. The required aggregate evidence was accepted by the subsequent gate.
- [Finalized acceptance run 49248691398](https://github.com/guillermomolina/protos/actions/runs/49248691398), [protos-pr-exhaustive job 151513114814](https://github.com/guillermomolina/protos/actions/runs/49248691398/job/151513114814): success. Its actual log emits the acceptance record with verdict ACCEPTED.
- FULL aggregate job: 151512476883; FULL artifact ID: 16733360178; digest: `sha256:54951a409f9f6410be67fc454a3f7483d1ec6cc49d3d0d3a3196348dd7313ae5`.
- Validated commit: `e64cf23f2f46b6eb7af7eb720c90f8c7bb95f8c4`; validated, finalized and event-candidate tree: `8f2b1cffb62ba6b9c231f307d1fa36b28f7f5028`; acceptance artifact ID: 16732438781. The acceptance record binds PR, base, substantive head, version, finalized head and validated tree. The merged revision was independently identified through the PR; its raw Git tree was not separately retrieved here.

## Interpreted activation publication diagnostic

The maintainer ran the same URI parse test file with one job and Truffle compilation disabled, using diagnostic overlays outside production sources. The earlier Batch 20N baseline is retained as reported counts; its original log was unavailable in the new checkout. The later Batch 21G trace was reported before rebase, not independently rerun on the merged revision.

| Metric | Batch 20N | Batch 21G | Reduction |
| --- | ---: | ---: | ---: |
| Total ProtosActivation publications | 169,716 | 80,084 | 89,632 (52.81%) |
| Source activations | 78,312 | 52,801 | 25,511 (32.58%) |
| Builtin activations | 91,404 | 27,283 | 64,121 (70.15%) |
| String.recognizes own activations | 50,818 | 0 | 50,818 |
| Encoding.encode own activations | 8,421 | 0 | 8,421 |
| Encoding.decode own activations | 4,672 | 0 | 4,672 |

All 69 observed URI parser invocation headers first reached String.recognizes unpublished. Publication subsequently occurred in prepareCallerForBuiltin after Object.slotValue (63) or Object.call (6); there was no immediate publication attributed to String.recognizes. This does not establish that the later publication is necessary. A publication is an actual ProtosActivation materialization stored in the invocation header, not a count of physical Truffle frame allocations, machine-code nodes, elapsed time or throughput. No runtime speedup percentage is inferred.

## Residual compilation instability

Batch 21H/21I: production classes, no diagnostic overlay; targeted root `protos-root:18fba03f4a06d9f5`, Parser.protos span 1272+4667, CompileImmediately=true, BackgroundCompilation=false, CompilationFailureAction=Print. No compiler-size limit or splitting policy was changed.

| Compilation ID | IR initial/final | Installed code bytes | Outcome |
| --- | --- | ---: | --- |
| 8382 | 7415 / 14991 | 73848 | installed, deoptimized |
| 8517 | 14858 / 27879 | 149071 | installed, deoptimized |
| 8543 | 14881 / 27907 | 149967 | installed, deoptimized |
| 8565 | 14911 / 27918 | 149603 | installed, deoptimized |
| 8580 | 14872 / 27807 | 148620 | installed, deoptimized |
| 8651 | not measured | not installed | Code installation failed: code is too large |

All five installed compilations recorded an uncommon-trap deoptimization; additional invalidations mention split call node and local tags updated. Guest URI tests passed 4/4, but Print policy does not prove strict compilation success. Six BGV files were retained locally under target/plat084-batch21h/graphs. The previous structural reader was unavailable; no After TruffleTier census or causal attribution for the final graph expansion is claimed. The raw graphs are not included in this Markdown record.

## Disposition and next investigation

The owner directed integration of the validated increment before further investigation. PLAT084 remains open and ready for continued work; no review or closure is justified for the overall workstream. Resume from main, preserve the diagnostic artifacts, obtain a trustworthy structural BGV reader, compare the last installed graph (8580) against the failed compilation (8651), and attribute exceptional materializations, frame states, allocations and deoptimization causes before proposing further production changes. Preserve the systematic strict synchronous and background compilation policy, exact release-aligned precedent requirements and existing isolation semantics. No strict audit PASS, public release, or benchmark speedup is asserted.
