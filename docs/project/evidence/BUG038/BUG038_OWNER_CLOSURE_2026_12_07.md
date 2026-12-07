# BUG038 — Completion reconciliation after recurrent HTTP EOF timeout

Date: 2026-12-07

## Disposition and provenance

On 2026-12-07 the project owner explicitly requested closure of [BUG038 / protos#1132](https://github.com/guillermomolina/protos/issues/1132) and clarified that the issue was reopened, a solution implemented, and the work closed again. Record completion, not cancellation. This statement supersedes the erroneous not-planned disposition in the preceding documentation revision. The later implementation is owner-confirmed; its exact product revision and validation transcript have not been independently identified.

## Preserved evidence

- The original test synchronization correction was published at [91b92332f6870fd9f0903c829c2728a644d0dca4](https://github.com/guillermomolina/protos/commit/91b92332f6870fd9f0903c829c2728a644d0dca4), version 0.4.158-SNAPSHOT. The affected HTTP factory class passed 16/16 and four related concurrent classes passed 73/73. See the [original publication evidence](BUG038_HTTP_HOST_TERMINATION_TEST_PUBLICATION_2026_11_18.md).
- On 2026-12-05, [PR #1309 mandatory CI attempt 1, Java shard 3](https://github.com/guillermomolina/protos/actions/runs/47507837890/job/145636766661), head [8311847efd074ca102e38d2e9ee3d73b39d2a274](https://github.com/guillermomolina/protos/commit/8311847efd074ca102e38d2e9ee3d73b39d2a274), reproduced the EOF timeout in `ProtosHttpHostFactoryIntegrationTest.rootActorFailureTerminatesTheProcessAndRetiresEveryWorker` after Process termination and the `failedFromRoot()` assertion had passed.
- The individual case subsequently passed locally; [diagnostic shard 3](https://github.com/guillermomolina/protos/actions/runs/47509583595) reported 1875 tests, 0 failures, 0 errors, 13 skipped. Mandatory CI attempt 2 passed all 20 jobs. These passes do not erase the first failure or establish its cause.
- The exact integrated PERF060 product revision was [379c6fa63685c39a5954cfbd577bfda3b4df8e75](https://github.com/guillermomolina/protos/commit/379c6fa63685c39a5954cfbd577bfda3b4df8e75). The [revision-bound PERF060 publication evidence](https://github.com/guillermomolina/protos-project-docs/blob/d158883a01df9dce033acf3e72eec250fa167c5b/docs/project/evidence/PERF060/PERF060_ENCODING_FOLLOWUP_PUBLICATION_2026_12_05.md) explicitly records that neither the recurrence nor the separate cancellation-classification failure was repaired by that PR.
- The [reopening comment](https://github.com/guillermomolina/protos/issues/1132#issuecomment-7436992603) preserves the failure boundary and the outstanding investigation.

## Acceptance boundary

The owner confirms that the recurrence was addressed by an implementation, not merely a successful rerun. Read-only inspection found the original BUG038 commit and an identical HTTP Host factory test blob at the PERF060 integration revision and current main. Subsequent BUG050 commits concern HTTP/HTTPS client fixture close observation; no direct attribution of those changes to BUG038 has been established. Do not invent the later fix's mechanism, commit, test counts or root cause. No new product change or validation run was performed for this reconciliation. The original strict connection-retirement and EOF requirements and the historical failure evidence remain intact. Closure is based on explicit maintainer confirmation, not independently verified acceptance of the later implementation.

This is non-normative project evidence. The owning GitHub issue remains the live coordination authority.
