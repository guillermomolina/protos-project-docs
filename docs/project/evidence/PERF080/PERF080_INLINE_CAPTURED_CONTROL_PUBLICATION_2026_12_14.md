# PERF080 — Inline captured control regions: publication and validation

Date: 2026-12-14. Historical evidence of a published implementation slice, not final PERF080 closure or a normative decision.

## Exact publication identities

- Owning issue: [PERF080 #1468](https://github.com/guillermomolina/protos/issues/1468).
- Product publication: [PR #1524](https://github.com/guillermomolina/protos/pull/1524), merged at 2026-12-14 15:05:26 UTC.
- PROTOS_REVISION: [cd35a245c3243d9a507d6b7316fe24e42deeb256](https://github.com/guillermomolina/protos/commit/cd35a245c3243d9a507d6b7316fe24e42deeb256), integration version 0.4.294.
- Base: `7bb50feb9d0c1494f3f642ad8b092cbdaa63f9e9`; pre-finalization head: [80a4a89978ca1fbd7ec9291692b989faa8ec8bf0](https://github.com/guillermomolina/protos/commit/80a4a89978ca1fbd7ec9291692b989faa8ec8bf0).
- Finalized PR head: [ba2142f61af7b0cdad45455275580e81a4eb4426](https://github.com/guillermomolina/protos/commit/ba2142f61af7b0cdad45455275580e81a4eb4426). Its Git tree and the published product tree are both `3f5a5c17cb513f267349f8915a6dbf0bbf16215d`, verified through GitHub commit metadata.
- [FULL CI 49311426400](https://github.com/guillermomolina/protos/actions/runs/49311426400): 30/30 jobs successful. [Finalized candidate exhaustive acceptance](https://github.com/guillermomolina/protos/actions/runs/49316944346/job/151749567972): success. GITHUB034 finalization consolidated four PERF080 fragments into the 0.4.294 changelog section.
- Previous published slice: [shared numeric execution and frame admission](PERF080_SHARED_NUMERIC_EXECUTION_AND_FRAME_ADMISSION_2026_12_11.md).

## Published scope

- Extend structured bytecode lowering to mixed lexical control bodies, including numeric/bitwise initialization, proven conditional values and standalone indexed assignments.
- Construct Closures with complete captured-cell layouts and immutable capture references; retain mutable shared cells and exact lexical identity.
- Separate physical control invocation elimination from cell-to-local promotion. Allocate fresh cells per inline-region entry where genuine nested Closures capture bindings. Retain transitive captures, shadowing, suspension, observable Context semantics, indexed specialization and debugger values.
- Allocate scalar locals in a contiguous reset range, independent of captured cell locals. An earlier mixed scalar/cell allocation ordering caused a Bytecode DSL LocalRangeAccessor rejection; the regression is covered by the published control conformance cases.
- Reconcile structural tests of while, indexed and association iteration, Environment iteration and Boolean control. Genuine nested Closure roots remain; unsupported default/rest and dynamic callback shapes remain excluded where required. AI assistance is disclosed in the PR.

## Validation and failed-attempt provenance

The maintainer-reported development evidence includes 199 original JVM focal tests, subsequently 340/340 after structural reconciliation and 411/411 after the I214 rebase (including 47 REPL and 24 external-stream tests). Control conformance was reported as 210/210 on JVM and Native after the contiguous-range correction. The nested-loop regression proves two physical roots instead of four and independent iteration cells; this is a fixture-level proof, not a fresh root census of every benchmark workload. The PR reports PE/BCI and Native runtime compilation guards passing; its earlier baseline update for immutable captures is retained, not described as an absence of all baseline changes.

The first [CI run 49284604328](https://github.com/guillermomolina/protos/actions/runs/49284604328) failed seven structural assertions reflecting the former control-root topology. A subsequent [run 49295923775](https://github.com/guillermomolina/protos/actions/runs/49295923775) repeated the same failures on merge commit `3a4404f605964b862adc9faa3d5c5ccf11df4b8e`, which did not contain the reconciled tests. The eight-file repair at `80a4a89978ca1fbd7ec9291692b989faa8ec8bf0` contains seven test files and one changelog fragment, with no production changes; the remote FULL and exhaustive gates above establish final acceptance. Two separate local full-suite failures (REPL termination timeout and external-process thread census) did not reproduce in isolated focal classes; their exact cause was not established. No timeout or thread limit was relaxed.

## Development benchmark observations (not final Native acceptance)

Maintainer-reported clean product revision `18925798d7e60942ef5dc3a27bcfc57a4521f74d`, benchmark harness `b2fe3a05502613cf9bf524ebcd472fb2e8c1b1fb`, Intel Xeon Platinum 8362, GraalPy 25.6.5.1, reference stage, canonical Protos and executable-value Python surfaces. Run directory reported as `results/local/perf080-slice3-18925798d7e6-20261214T121943Z`. Six correctness/measurement checks reported PASS.

| Workload | Protos HOT (ns) | GraalPy HOT (ns) | Protos COLD (ns) | GraalPy COLD (ns) | HOT ratio (Protos/Python) |
| --- | ---: | ---: | ---: | ---: | ---: |
| integer-mixing-loop | 262356 | 224971 | 788668134 | 513229822 | 1.17 |
| integer-mixing-loop-staged | 396945 | 175642 | 794707238 | 434119738 | 2.26 |
| integer-mixing-closure | 819971 | 239638 | 1411233638 | 459994708 | 3.42 |

These are reported development measurements before rebase and test-only reconciliation, not independently retrieved raw artifacts or measurements of the final 0.4.294 commit. Functional Native CI is not a Native throughput measurement. Do not equate these ratios with SHA-256 speedup or claim parity.

## Remaining PERF080 acceptance

The published slice is complete and has no outstanding review gate. The top-level issue remains open and Ready. The eight-mechanism contract is not discharged: residual numeric selection, continuation composition, temporary transport, real loop compilation/OSR and deoptimization, shift checks, boxing, indexed Array costs and Latin1 conversion still require final evidence-backed dispositions where not already established. Next investigate the remaining closure-loop gap with actual benchmark root/tier and compiled-graph evidence, then retain matched JVM/Native measurements and verify unchanged website asset admission on the exact Native candidate. No new formal issue, dependency, scheduling priority or semantic approval is inferred.
