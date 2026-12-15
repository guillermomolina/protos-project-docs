# PERF080 — Primitive numeric selection publication and PLAT084 pause

Date: 2026-12-15. Historical evidence of a published implementation slice and owner-directed scheduling pause; not final performance acceptance or normative authority.

## Exact publication and validation identities

- Owning issue: [PERF080 #1468](https://github.com/guillermomolina/protos/issues/1468).
- Product publication: [PR #1534](https://github.com/guillermomolina/protos/pull/1534), merged at 2026-12-15 07:13:30 UTC.
- PROTOS_REVISION: [aea615670e90a4367202c060276f34240d24eeee](https://github.com/guillermomolina/protos/commit/aea615670e90a4367202c060276f34240d24eeee), version 0.4.296-SNAPSHOT.
- Base: `1713ca1038cce5ae70138b6ab81d333f66cfc816`.
- Substantive PR head: [e71657829123463903053d65dff36a1283b8eae8](https://github.com/guillermomolina/protos/commit/e71657829123463903053d65dff36a1283b8eae8); finalized head: [de9f8f478a58e2420a6b1103574f5c889b1c7f4f](https://github.com/guillermomolina/protos/commit/de9f8f478a58e2420a6b1103574f5c889b1c7f4f).
- [FULL CI 49483820404](https://github.com/guillermomolina/protos/actions/runs/49483820404): 30/30 enumerated jobs successful. The [FULL aggregate job](https://github.com/guillermomolina/protos/actions/runs/49483820404/job/152340156731) reports prospective validated commit `fca5b53320de1dfb938f42e7911be33a74572c1c` and validated tree `88b010029ccfd19234241f9858d1ac821b7e9c25`.
- [Exhaustive acceptance 49485969433](https://github.com/guillermomolina/protos/actions/runs/49485969433/job/152340733158): verdict ACCEPTED. The acceptance log confirms the same validated tree, finalized tree and event-candidate tree, FULL artifact ID 16852259930 and digest `sha256:cfccea157592b1afa35f8233e26c11492cc5553291901e2b447c07bb48b8e5b9`. Acceptance artifact ID 16853222929.
- Published commit tree independently verified as `88b010029ccfd19234241f9858d1ac821b7e9c25`. GITHUB034 consumed the pending changelog fragment and finalized implementation metadata; no second full test execution was required.

## Published implementation

The substantive commit changes three Java files and adds one changelog fragment (59 insertions, 217 deletions overall).

- `ProtosNumericSelectionNode.java`: remove executing Closure identity from cached selection; try the existing immutable primitive operator certificates before cached structural selection. Preserve structural/dynamic selection for uncertified behavior and existing invalidation semantics.
- `ProtosBytecodeRootNode.java`: transfer to the interpreter and invalidate on an uninitialized lexical cell read before raising the existing error.
- `ProtosPerf044MatchingInlineTest.java`: exercise repeated Closure creation with certified standard and redefined numeric behavior; check standard results, custom invocation count and subsequent standard behavior.
- `changelog/pending/PERF080-primitive-selection-closure-independence.md`: consumed by the finalized 0.4.296 changelog.

See the [published PR changes](https://github.com/guillermomolina/protos/pull/1534/files). AI assistance is disclosed in the PR. No new semantic contract is claimed.

## Performance evidence boundaries

This publication is the combined D1/D3/D4 candidate discussed during development, previously represented by revision `390048379ce823ad0d77e1623069dcadd348e3a9`. The maintainer's local comparison reported that the three staged Java files matched that remote candidate exactly before the new branch was created on the same base. D2 and further optimization are deferred.

The development discussion reported an improvement in the closure workload and a significant mature staged-workload regression (approximately 85.9 percent). Those are reported observations, not independently retrieved raw benchmark artifacts or measurements of the final published commit. The PR explicitly retains both improvements and regressions for reassessment; no quantitative speedup, causal attribution, performance parity or Native SHA-256 throughput improvement is established by this publication. No fresh local benchmark or test run was performed during this coordination step. Functional remote acceptance is verified above.

Earlier revision-bound observations remain in [the inline captured control publication record](PERF080_INLINE_CAPTURED_CONTROL_PUBLICATION_2026_12_14.md) and [the shared numeric execution record](PERF080_SHARED_NUMERIC_EXECUTION_AND_FRAME_ADMISSION_2026_12_11.md).

## Owner-directed pause and resumption

The project owner requested integration of the latest PERF080 changes followed by a pause until [PLAT084 #1366](https://github.com/guillermomolina/protos/issues/1366) is integrated. The latest published slice is complete, with no pending review. PERF080 remains open and is to be marked Paused, rather than Blocked: this is an explicit scheduling decision, not a proven technical blocker or a new native issue dependency.

Preserve PLAT084's independent ownership and [runtime architecture convergence research](https://github.com/guillermomolina/protos-project-docs/blob/b9d72cf2a89a303142c5b5a9c12c6e91dad711e1/docs/project/evidence/PLAT084/2026-12-15-runtime-architecture-convergence-research.md). Do not duplicate its work on invocation, effective Prelude retrieval, declaration frames or related transport. No further PERF080 production patch or benchmark campaign is scheduled during the pause.

After PLAT084 integration, synchronize with the resulting main, compare the existing integer-mixing loop, staged and closure workloads on matched revisions and execution surfaces, inspect actual roots, tiers and graphs, and isolate remaining costs before proposing changes. Reassess the staged regression explicitly. The original eight-mechanism contract, matched JVM/Native measurements, SHA-256 Native throughput and unchanged website asset verification remain required for final PERF080 closure. No new priority, assignee, formal identifier, dependency or design approval is allocated.
