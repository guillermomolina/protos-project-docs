# BUG055 — Rich numeric identity infrastructure removal and publication

Date: 2026-12-13

## Identity and authority

- Owning issue: [BUG055 #1449](https://github.com/guillermomolina/protos/issues/1449).
- Original clean reproduction: [7274b193df2deb0bbcc450b36ad0518e6b6c99e8](https://github.com/guillermomolina/protos/commit/7274b193df2deb0bbcc450b36ad0518e6b6c99e8).
- Product publication: [PR #1495](https://github.com/guillermomolina/protos/pull/1495), merged 2026-12-13 05:48:51 UTC.
- Tested PR head: [c165accd48fa36239872c655f59b3998e36df75b](https://github.com/guillermomolina/protos/commit/c165accd48fa36239872c655f59b3998e36df75b).
- Integrated product revision: [9fb0e76e0159e267b898bd48fbe063759bacbbaf](https://github.com/guillermomolina/protos/commit/9fb0e76e0159e267b898bd48fbe063759bacbbaf).
- Related incremental publication: [PLAT084 PR #1490](https://github.com/guillermomolina/protos/pull/1490), merged at [65a7fcc7dd31defb4fc3b313390c55080b484107](https://github.com/guillermomolina/protos/commit/65a7fcc7dd31defb4fc3b313390c55080b484107).
- Development cycle: 0.4.287-SNAPSHOT. No version or consolidated changelog change.

## Defect and implemented correction

The original strict compilation gate reported an uninlineable virtual call to `ProtosRichNumericFamily.sameValue(Object, Object)` in both synchronous and background modes (4 compilation failure records, 8 performance warnings). No production numeric family implemented that speculative interface. The initial local removal eliminated that specific reported failure; later exploratory gate runs exposed independent failures.

The integrated patch removes the interface and unused rich numeric identity/hash routes rather than adding a boundary or fallback for hypothetical numeric families. Existing concrete numeric identity/hash semantics and ordinary semantic-transfer reference identity are preserved. Closure method binding inspects the existing Shape property count directly rather than dispatching through the lexical binding authority interface. The patch also retains regression tests for mixed identity, IdentityMap, callback validation, structural lookup, shared execution and Closure binding. It preserves the overlapping structured execution corrections already integrated by PLAT084.

The pending implementation changelog is [BUG055.md](https://github.com/guillermomolina/protos/blob/9fb0e76e0159e267b898bd48fbe063759bacbbaf/changelog/pending/BUG055.md). No compiler policy, thresholds, warning suppression or gate criteria were weakened.

## Validation

Maintainer-reported local evidence after integration of PLAT084 and before publication:

| Check | Result |
| --- | --- |
| Isolated focal Maven selection | 965 accounted for; 964 passed, 1 skipped, 0 failures, 0 errors |
| Focal exit | BUG055_ISOLATED_FOCAL_EXIT=0 |
| Core conformance | 1,617 passed, 0 failed |
| Final make check-all | BUG055_CHECK_ALL_EXIT=0 |
| Staged diff whitespace check | PASS |

Remote exact-candidate [protos-pr-exhaustive](https://github.com/guillermomolina/protos/actions/runs/49072548935/job/150952056389) on c165accd48fa36239872c655f59b3998e36df75b: completed successfully.

## Scope reconciliation and remaining acceptance

The maintainer directed that BUG055 finish its original defect and not duplicate PLAT084's ongoing systematic compilation/deoptimization work. PR #1495 explicitly records this boundary. The original interface call is removed; this does not establish that the current global strict compilation gate passes. No new post-PLAT084 full strict-gate baseline/candidate comparison was reported. The original gate-wide acceptance criterion remains unsatisfied and is carried into the open [PLAT084 #1366](https://github.com/guillermomolina/protos/issues/1366) systematic compilation audit, including both unmodified strict modes, zero failure/warning requirements and successful semantic corpus. PR #1490 itself explicitly documents remaining compilation failures and deoptimization cycles. Historical exploratory failures must not be presumed to persist on the integrated revision without reproduction.

[PERF079 #1443](https://github.com/guillermomolina/protos/issues/1443) is independent lexical-offset work; this publication removes the original BUG055 cause but is not evidence that a clean strict compilation baseline is available. No PERF079 optimization is included. This record makes no performance-speedup claim and approves no new language semantics.
