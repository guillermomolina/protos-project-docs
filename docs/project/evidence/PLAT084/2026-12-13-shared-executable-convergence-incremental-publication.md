# PLAT084 — Incremental shared executable convergence publication

Date: 2026-12-13 (UTC). This is a publication and diagnostic checkpoint, not a new architecture decision or final strict-compilation acceptance.

## Authority and exact product identity

- Owning work: [PLAT084 #1366](https://github.com/guillermomolina/protos/issues/1366).
- Preserve the already approved and ratified [PLAT084-C architecture](../../decisions/platform/PLAT084_C_SHARED_EXECUTABLE_OWNERSHIP_RATIFIED_2026_12_07.md), including the bounded ownership supersession, independent Context/Actor state and authority, and one Bytecode DSL backend. The historical 2026-12-07 publication remains valid; the current checkpoint adds implementation convergence work, not new approval or a semantic delta.
- [PR #1490](https://github.com/guillermomolina/protos/pull/1490), merged 2026-12-13 04:52:47 UTC.
- PROTOS_REVISION: [65a7fcc7dd31defb4fc3b313390c55080b484107](https://github.com/guillermomolina/protos/commit/65a7fcc7dd31defb4fc3b313390c55080b484107).
- Final PR head: [e8d2fa9545212334e016188c9626d0c566f887c1](https://github.com/guillermomolina/protos/commit/e8d2fa9545212334e016188c9626d0c566f887c1); base and squash parent: 8516a4c508730336caf23ace2ef52a5a73dd11af. Both candidate and published Git trees are c0b6251b2150bc2c69f3e8f3077f34bd94ced745, independently checked through GitHub Git commit metadata. Main pointed at the published revision at inspection.
- 268 changed files; [pending product changelog](https://github.com/guillermomolina/protos/blob/65a7fcc7dd31defb4fc3b313390c55080b484107/changelog/pending/PLAT084.md). No version bump or release publication. The fragment still contains historical intermediate validation-pending statements and does not fully describe the final Map/Markdown changes; final validation is recorded here and the fragment should be reconciled in a subsequent product-owned change before release. No product file was changed during this documentation checkpoint.

## Published implementation boundary

The PR converges indexed builtin identities, Language-owned executable roots and adopted kernels; specializes structured execution and uses lazily cached structured dispatch and Truffle-native splitting; separates declared builtin roots from externally supplied callbacks; extends shared-context, primitive, identity, control-transfer and ownership tests. It also compacts generated Markdown tables, lowers written Map construction through a shared initial-definition insertion region, and admits Map default arguments. These are implementation changes under the selected architecture; no alternative execution backend, semantic change or new cross-Context guest-state authority is selected here.

The original focal evidence precedes a documentation-only D294 synchronization (PR #1489); the exact final local candidate is the head above. The I194 conflict was resolved by preserving the six externalClosure migrations in ProtosFilesystemLibraryConformanceTest.java; the main and branch versions differed only in those six lines (one also differed in whitespace). I194 and BUG056 patch equivalence was checked with git cherry. The final delta was clean relative to main; four trailing-space warnings in imported Unicode fixtures during the intermediate merge were already in main, not in this PR's final delta.

## Acceptance evidence

Maintainer-reported local execution:

| Validation | Result |
| --- | --- |
| Java affected test-class coverage | 156/156 passed; zero missing classes |
| Initial Java subset | 295 tests, zero failures/errors/skips |
| Standard Library conformance | 6,847/6,847 passed |
| Core conformance and tool cases | 1,617/1,617 passed |
| Total Protos cases | 8,464/8,464 passed |
| make check-all | Completed; final Core output 1,617 passed, 0 failed |
| Final git diff --check and working tree | Clean |

The first selector batch used directory-derived names and ran only 15 classes. The corrected selection read the package declarations, ran the remaining classes and checked the union of executed passing class names against the expected 156; no class was missing. Do not treat 295 as the total number of Java test methods. The complete aggregate Java method count and the original local check-all exit marker are not retained in the supplied excerpts; completion is recorded from the reported output and PR validation, not an independently executed local command.

Independent remote verification: [CI run 49067903579](https://github.com/guillermomolina/protos/actions/runs/49067903579), head e8d2fa9545212334e016188c9626d0c566f887c1, 31/31 jobs successful including compilerability, four Java parallel partitions, Java serial, all eight Protos suite partitions, Native Image and native regressions, JVM and Native Wayland interoperability, foreign providers, and [protos-pr-exhaustive](https://github.com/guillermomolina/protos/actions/runs/49067903579/job/150937185757). Candidate and published source trees are identical. Functional and compilerability acceptance of this increment is established; it is not acceptance of the separate explicit strict Truffle compilation audit.

## Retained pre-publication diagnostics and limitations

Historical Batch 18 full-collection diagnostic evidence, reported before the final main merges, is retained by the maintainer in the working repository at target/plat084-batch18/full-collection-evidence.tar.gz and copied outside target to the Git metadata directory (plat084-evidence/full-collection-evidence.tar.gz). The maintainer verified identical SHA-256 values:

`319a7f591d6e4f67007014161349868552a5dba04cdba36cfa05444906296c38`

The archive is not published by this Markdown record. Its raw contents and exact dirty-source identity were not independently revalidated during this post-merge coordination; treat the numbers below as reported historical diagnostic observations, not measurements on the final main revision.

| Diagnostic mode | Successful compilation installations (reported) | Deoptimizations | Permanent failure records | Coverage |
| --- | ---: | ---: | ---: | --- |
| Synchronous | 64,148 | 57,843 | 37 | Timed out at 7,200 s; incomplete |
| Background | 1,240 | 364 | 1 | 8,404 passing cases reported |

The diagnostic used the existing gate machinery with CompilationFailureAction=Print solely to collect failures, rather than the maintained strict ExitVM policy; immediate compilation and performance warnings as errors were retained. No strict-gate PASS or normal production deoptimization rate is inferred. The 38 failure records are not 38 independent causes: 16 repeated-deoptimization failures, 13 excessive-code-size failures, two overlong compilations, two stuck compilations, three ValuePhi failures and two performance-warning failures were reported. Counts are historical and require targeted current-revision attribution. No benchmark or production throughput improvement is asserted from this checkpoint.

## Remaining work and next action

- Resume from the accepted main revision in a new branch; preserve the archive and existing causal evidence.
- Batch 19 begins with structural matching capture accumulation/materialization, whose reported compilation warnings involved List.isEmpty, List.size and List.get. Verify the exact method, applicable annotation and equivalent behavior in release-aligned GraalPy before any production Java edit; do not treat an unexecuted proposed patch as accepted.
- Continue causal investigation of continuation resumption, exception/profile deoptimization cycles, graph/code-size expansion, overlong/stuck compilations and ValuePhi failures. Distinguish ordinary warm-up deoptimizations from persistent cycles and independent failure roots.
- Coordinate systematic gate repairs with [BUG055 #1449](https://github.com/guillermomolina/protos/issues/1449); do not duplicate patches or close that issue based on the functional PR. Preserve the strict audit settings. The unmodified synchronous and background gate must ultimately pass with complete coverage, zero permanent failures and no performance-warning failures. Keep Native runtime compilation and affected PE/BCI guards, correctness, ownership and performance obligations.
- Preserve the user's explicit incremental-publication boundary: the remaining audit is not resolved and PLAT084 requires further work; do not reopen the selected architecture merely to track implementation residuals. No new priority, dependency, semantic decision or issue allocation is established by this record.
