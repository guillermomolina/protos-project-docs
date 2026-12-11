# PERF080 — Shared numeric execution and frame admission publication

Date: 2026-12-11. Historical evidence of a published implementation slice, not final PERF080 closure or a normative decision.

## Exact publication and validation identities

- Owning issue: [PERF080 #1468](https://github.com/guillermomolina/protos/issues/1468).
- Product publication: [PR #1472](https://github.com/guillermomolina/protos/pull/1472), merged into main at 2026-12-11 11:54:04 UTC.
- PROTOS_REVISION: [39ac84993e81eec7df8391a293b27286ac407c63](https://github.com/guillermomolina/protos/commit/39ac84993e81eec7df8391a293b27286ac407c63).
- PR head: [626f8da6b44d3dcf917d8685ac7e85a5a030a95c](https://github.com/guillermomolina/protos/commit/626f8da6b44d3dcf917d8685ac7e85a5a030a95c).
- Base: `b95807446e2ae502c6f3dbdb1befb2dc0c9aa33d`; CI synthetic merge: [372c3b05dd1a5feb820a46a49ad6a9fec5a7175a](https://github.com/guillermomolina/protos/commit/372c3b05dd1a5feb820a46a49ad6a9fec5a7175a).
- Git tree SHA `49346f9c8c80c65a202bfad6216ffa3c150d64c1` is identical across candidate head, CI synthetic merge and published commit, verified through GitHub Git commit metadata.
- [PR CI run 48775000475](https://github.com/guillermomolina/protos/actions/runs/48775000475): success, 30/30 jobs successful; [required exhaustive gate](https://github.com/guillermomolina/protos/actions/runs/48775000475/job/149955790487) successful. Includes compilerability, Java and Protos suites, Native Image/regression and interoperability jobs. Functional Native validation is not a Native throughput measurement.
- PR-reported local acceptance: 347 focal Java tests passed, final `make check-all` passed, 279 SHA-256 digests validated across three clean benchmark processes. These local runs were not independently rerun during coordination.

## Published changes

- Per-Prelude certification of immutable standard primitive numeric selections reduces structural selection in shared-context execution; uncertified selections retain dynamic behavior.
- Bulk copying of captured lexical cells.
- Admission of published activations without requiring compact invocation headers, retaining compact invocation paths and existing Truffle infrastructure.
- Regression coverage for numeric selection, shared-engine execution and frame admission; bytecode API partial-evaluation baseline updated.
- No language semantics or public protocol changes claimed by the PR. The pending changelog records the immutable-selection improvement. AI assistance: substantial, as disclosed by the PR.

Production changes are in `ProtosPrelude.java`, `ProtosNumericSelectionNode.java`, `ProtosBytecodeRootNode.java`, and `ProtosFrameArguments.java`. The [published file list and patches](https://github.com/guillermomolina/protos/pull/1472/files) are the exact source evidence.

## Performance observations

The original issue records the deployed Native website observations at product revision `1205b0bb727667c63f6d278424576e8afbaf458b`. These are a motivation, not a matched baseline for the JVM candidate.

The local development-session summary reported an initial JVM SHARED/EXCLUSIVE diagnostic of 10.914 s / 0.351 s. Later clean SHARED JVM benchmark observations for the implementation candidate were approximately:

| Input size (rounded) | Reported time |
| --- | ---: |
| 6.9 KB | 2.45 ms |
| 65.5 KB | 14.7 ms |
| 1.55 MB | 150.8–156.5 ms |

The largest reported input corresponds to approximately 10 MB/s. The PR independently records 279 validated digests over three clean processes, and elimination of repetitive OSR transfers caused by published activation admission in diagnostic runs. The timing figures and initial context-mode comparison are development-session summaries, not independently retrieved raw benchmark artifacts. Exact run identifiers, inputs, warmup boundaries and benchmark revision have not been established here; no matched speedup ratio or Native throughput improvement is asserted. Do not compare the JVM measurements directly with the original deployed Native website timings.

## Disposition of the eight investigation mechanisms

| Mechanism | Published slice / residual obligation |
| --- | --- |
| Numeric operator selection | Immutable standard primitive selection improvement published; remaining selection and nested-expression costs need isolated attribution. |
| Continuation composition | Existing invocation and continuation semantics retained; residual per-operator composition/quickening not closed. |
| Bytecode DSL temporaries | Residual boxing and nested-expression transport require actual compiled-graph evidence. |
| Loop compilation and OSR | Repetitive transfers from published activation admission eliminated in reported diagnostics; remaining loop-body admission and Native behavior open. |
| Shift overflow | No independently established final disposition or matched measurement in this publication. Preserve exact arithmetic. |
| Intermediate boxing | Explicitly outstanding. |
| Indexed Array access | No independently established final disposition in this publication. |
| Latin1 conversion | Explicitly outstanding. |

The next investigation should use a minimal targeted benchmark to separate numeric selection, temporaries/quickening, overflow, arrays, lexical cells, loops, continuations, OSR and Latin1. The published PR identifies a dedicated minimal benchmark as the next diagnostic phase. This is not a benchmark-specific product shortcut.

## Remaining acceptance

PERF080 remains open: the original issue requires evidence-backed dispositions for all eight mechanisms, matched JVM/Native measurements, Native SHA-256 throughput improvement, and unchanged website asset verification on the exact Native candidate. Neither a successful merge nor functional CI discharges these residual requirements. No new formal work identifier, release, dependency or semantic decision is allocated here.
