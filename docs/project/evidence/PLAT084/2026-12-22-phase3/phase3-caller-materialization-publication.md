# PLAT084 Phase 3 continuation: caller materialization and invocation allocations

**Date:** 2026-12-22

**Disposition:** integrated into `main` through [PR #1579](https://github.com/guillermomolina/protos/pull/1579). Bounded Phase 3 continuation; it does not close PLAT084 ([#1366](https://github.com/guillermomolina/protos/issues/1366)). This record is evidence, not approval. It follows the [Phase 3 publication record](phase3-publication-and-desktop-profile.md), which it does not rewrite.

## 1. Identity

| Item | Value |
|---|---|
| Integrated product | [`d37851fd08b6631025d413c41fdb22bb2d09972b`](https://github.com/guillermomolina/protos/commit/d37851fd08b6631025d413c41fdb22bb2d09972b) (squash of PR #1579), `0.4.310-SNAPSHOT` |
| Base before local validation | `9fc89dfcb7448c453757dac8529e020e76b250ff` (GITHUB035 integration migration; no overlap) |
| Remote validation | [FULL CI 51053424200](https://github.com/guillermomolina/protos/actions/runs/51053424200) on `5424e8fb9e`: success. [Acceptance CI 51125352552](https://github.com/guillermomolina/protos/actions/runs/51125352552) on finalized head `de099adbb7`: `protos-pr-exhaustive` success |
| Post-merge noise | [Automatic PR rebase 51125532029](https://github.com/guillermomolina/protos/actions/runs/51125532029) failed after the merge; it does not concern the integrated tree |

## 2. Integrated changes

- Task-owned ordinary method calls carry the Task through the existing dynamic-control owner position of the call header; the exact caller is transported only on callee demand, cold recovery or suspension seal.
- Non-local return (`^`) and super-send read their state from the invocation header, without materializing their activation or registering exact-caller demand.
- Activation-free builtin kernels: `Object.freeze`, `Object.slotValue`, `Object.slotNames`, `Object.hasSlot`, `Object.removeSlot`, `IdentityMap.atPut`, `IdentityMap.remove`, `Map.construct`.
- No `java.util.Optional` wrappers on activation materialization and closure-capture provenance reads.
- `Object.slotNames` sorting stays behind a `@TruffleBoundary`. Precedent: GraalJS `Boundaries.arraySort` (blob `38790a13861a46f32d4a0c4be0b2ec69fb41a513`).

Spec impact: none. Unicode scalar-value slot ordering, fresh snapshot identity, return-home identity, Task ownership, Error occurrences and cleanup behavior are preserved.

## 3. Local evidence (maintainer-executed)

| Check | Result |
|---|---|
| Affected focal selection | 553 discovered, one opt-in graph-capture test skipped; one stale structural return expectation corrected, class rerun 7/7 PASS |
| `ProtosSharedEngineExecutableOwnershipTest` after the sorting-boundary fix | 51/51 PASS |
| `make check-all` | PASS: 40/40 Java smoke, 1628/1628 Protos tests, Native analysis zero blocklisted methods and zero `neverPartOfCompilation` violations |
| Website performance workload | 24/24 PASS (before the final sorting-boundary fix) |
| JFR allocation (one recording pair) | Estimated allocation 21.05 → 20.38 GB; `Optional` 985 → 458 MB; `prepareCallerForCallee` 1279 → 836 MB (depth-256 stacks) |

## 4. Limitations

- No repeated A/B timing; no elapsed-time speedup is claimed.
- The final sorting-boundary fix was validated functionally, not reprofiled.
- The opt-in compiler-graph acquisition test was not run.

## 5. Lifecycle

PLAT084 stays OPEN / Ready. Remaining next candidates from the Phase 3 record (FFI call path, generic `GetMethod`, `LoadRestArguments`, lexical reads, startup lowering and large UI roots) are unchanged. No new decision, dependency, priority or milestone.
