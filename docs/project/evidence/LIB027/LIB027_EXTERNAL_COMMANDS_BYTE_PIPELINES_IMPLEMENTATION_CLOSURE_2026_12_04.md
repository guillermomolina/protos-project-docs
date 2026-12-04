# LIB027 — External commands and byte pipelines: implementation closure evidence

Date: 2026-12-04
PROTOS_REVISION=`898b4a8e2b7de0381083d27dca1eea2544ec6588`
Implementation: 0.4.273-SNAPSHOT; normative specification: 0.1.525.
Owning issue: [LIB027 #1009](https://github.com/guillermomolina/protos/issues/1009).
Product publication: [LIB027 commit](https://github.com/guillermomolina/protos/commit/898b4a8e2b7de0381083d27dca1eea2544ec6588).

## Decision and delivered scope

The implementation realizes the [ratified D274-C1 contract](https://github.com/guillermomolina/protos-project-docs/blob/82135f08230a48ef5ffbb9b388760c629000d0c5/docs/project/decisions/language/D274_C1_EXTERNAL_COMMANDS_AND_BYTE_PIPELINES_RATIFIED_2026_12_03.md), with [normative reconciliation and acceptance matrix](https://github.com/guillermomolina/protos-project-docs/blob/82135f08230a48ef5ffbb9b388760c629000d0c5/docs/project/evidence/D274/D274_C1_NORMATIVE_RECONCILIATION_2026_12_03.md). D274 #1265 was already closed; D229/I166 remain published prerequisites.

- [Normative owner](https://github.com/guillermomolina/protos/blob/898b4a8e2b7de0381083d27dca1eea2544ec6588/spec/io/COMMANDS.md) and [specification changelog](https://github.com/guillermomolina/protos/blob/898b4a8e2b7de0381083d27dca1eea2544ec6588/spec/PROTOS_SPEC_CHANGELOG.md): immutable reusable command descriptions, explicit execution grant, reverse sequential acquisition, bounded same-Actor byte pumps, borrowed endpoint ownership, separate stderr, independent wait observations, deterministic frozen result and explicit idempotent stop.
- [Source module](https://github.com/guillermomolina/protos/blob/898b4a8e2b7de0381083d27dca1eea2544ec6588/protos/lib/io/commands/module.protos) and its private Descriptions, Operations, Pumps, Results and Run modules implement policy and composition in Protos. No production Java source, grammar, scheduler or native backend was changed.
- Abnormal unwind uses ordinary downstream Future observations, preserving structured cancellation, late committed child recovery while the Actor lives, and D229 native custody at Actor termination. Pending uncommitted exit observations may themselves be cancelled at cutover; cancellation does not fabricate an exit or terminate the native child.
- [Library guide](https://github.com/guillermomolina/protos/blob/898b4a8e2b7de0381083d27dca1eea2544ec6588/docs/guide/library/io.md), [pipeline example](https://github.com/guillermomolina/protos/blob/898b4a8e2b7de0381083d27dca1eea2544ec6588/protos/examples/io/byte-pipeline.protos), [tutorial](https://github.com/guillermomolina/protos/blob/898b4a8e2b7de0381083d27dca1eea2544ec6588/protos/tutorials/12-system-resources/09-external-commands.protos), corpus manifest and ownership, validation-impact rules and Native smoke cases are published. No shell grammar, implicit command parsing, inherited environment or interactive shell is introduced.

## Human-executed validation

The maintainer executed the following focal validation on the implementation working tree before the metadata-only version/changelog bump, then reported the commit pushed. These are local results, not an assertion that the final exact-SHA CI run passed.

| Gate | Reported result |
| --- | --- |
| `make test-protos-lib LIB=io/commands` | 70/70 |
| ProtosLib027CommandsIntegrationTest | 13/13 |
| JVM regressions including CLI, authority, launch, streams, embedding, cancellation, Actor termination, corpus plans, completeness, public integration, grouping, learning materials | 321/321 after ownership correction (320 initial cases, one added) |
| ProtosI166ExternalProcessCustodyTest | 56/56 (includes seven LIB027 cases) |
| ProtosFilesystemLibraryConformanceTest | 12/12 |
| ProtosProcessIntegratedConformanceTest | 6/6 |
| ProtosStandardFutureProtocolTest | 11/11, including new post-cutover pending/resolved source witness |
| Distinct focal tests total | 489/489 |
| `make build-native` | BUILD SUCCESS, GraalVM CE 25.6.5.1 |
| `bash scripts/native-test.sh` | NATIVE_REGRESSION_SUITE=PASS; NATIVE_EXTERNAL_EXECUTION=PASS cases=20, including all seven new commands cases |
| `make check-all` | maintainer transcript ends with 1564 passed, 0 failed |
| Diff whitespace checks | requested throughout; owner proceeded to publication |

Native commands: import denied/default authority absent, single command, binary pipeline, 1 MiB transfer, stderr/nonzero exit, early downstream close, acquired-child stop all returned status 0 with expected outputs. Native guest JIT: BYTECODE_ROOT_TIER2_COMPILATIONS=2, BUILTIN_CALL_ROOT_TIER2_COMPILATIONS=2, OPT_FAILED=0, FRAME_WITHOUT_BOXING_FAILURES=0, COMPILATION_FAILURES=0, NATIVE_FALLBACK_RUNTIME_MARKERS=0.

Intermediate failures were corrected before publication: missing required-argument admission and nontransferable fixture results; test-only custody observation assertions distinguishing committed sources from uncommitted child wait; ownership audit distinguishing direct JUnit I/O fixtures from nested suite-native library corpus. The new post-cutover Future test confirms no transform runs for either pending or resolved sources created during termination cleanup.

The Native smoke was executed, not the separate Native TLS JUnit suite. No complete local all-tests run is claimed; the full push CI is the repository's additional gate and was in progress at inspection. No benchmark or new performance measurement was requested. No further test run after the metadata bump is claimed.

## Closure

Product commit identity, owning specification, source and changed-path scope were re-read through GitHub. All required local implementation gates reported green. The owner explicitly reports publication and requests completed closure without review. Keep native historical dependency edges; do not reopen the already ratified D274 or treat INC002 shell exploration as implemented. Record the exact project-docs commit in the final issue comment after publication and re-read. Remote CI is separately observable and does not constitute a verified green result at this checkpoint.
