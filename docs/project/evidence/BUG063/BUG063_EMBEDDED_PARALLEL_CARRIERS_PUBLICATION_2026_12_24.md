# BUG063 — Parallel jobs in embeddings that permit guest threads: publication and validation

Historical, non-normative implementation evidence. It covers the first of two parts of [BUG063 #1642](https://github.com/protoslang/protos/issues/1642), which stays open.

## Publication

- [PR #1651](https://github.com/protoslang/protos/pull/1651): merged 2026-12-24 05:50:21 UTC.
- Baseline: [`3a6cea78f9cbdbb921ae9fc4aebcbe2ebf621d8c`](https://github.com/protoslang/protos/commit/3a6cea78f9cbdbb921ae9fc4aebcbe2ebf621d8c).
- Substantive head: [`e10de5bb01aff9ca1ef1669596ead731071e88a3`](https://github.com/protoslang/protos/commit/e10de5bb01aff9ca1ef1669596ead731071e88a3).
- Finalized head: [`db65288faec75681c5f8edea7732db44b0529f2b`](https://github.com/protoslang/protos/commit/db65288faec75681c5f8edea7732db44b0529f2b).
- Integrated revision: [`41df7f9f36512baba61560accdb99be9ffadd30b`](https://github.com/protoslang/protos/commit/41df7f9f36512baba61560accdb99be9ffadd30b), 0.4.347-SNAPSHOT. Its tree, `5fd7ec20b5a549ce552dc566619433fa91c0205c`, is identical to the finalized head's tree.

## Diagnosis

`((x) => { x }).parallel(1).value()` failed with an `Error` in a standard Polyglot embedding, both with guest threads permitted and with them denied. The maintainer reproduced it on `695e1a288cb4d5b770772bef4ca34bb248bcbc16`, before any production change.

Jobs ran on process-wide raw JVM threads. The embedded Process accepts work only from threads that have entered its Context, so it rejected them, and the job's Future failed. The rejection was identified by source inspection: the test log shows only the resulting guest `Error`.

## Repair

- Jobs run on carriers created by the owning Context, bounded by the same limit as the shared parallel pool.
- A job waiting for a nested job first runs queued jobs.
- Closing the Context requests cooperative cancellation of running jobs and joins the carriers.
- Standalone execution keeps the shared pool.

Truffle precedents, and the one mechanism without a direct equivalent, are recorded in the PR description.

## Validation

- Focal, on `9d4121fc8c4b6c02db233638e7d232f9a2d4d9da`: 51 tests in 6 classes passed. They cover nested jobs with every carrier occupied, close with unfinished jobs, and a cancelling close of a job that never ends.
- `make check-all`, on the baseline: PASS, including 1,629 Protos tests.
- [FULL CI 51518177871](https://github.com/protoslang/protos/actions/runs/51518177871), attempt 1, on the substantive head: success.
- [Exhaustive acceptance 51521027721](https://github.com/protoslang/protos/actions/runs/51521027721), on the finalized head: success.

Local builds and tests were run by the maintainer.

## Limits and remaining work

- Embeddings that deny guest threads still fail. [D308 #1645](https://github.com/protoslang/protos/issues/1645) selected B2 for them ([ratification](../../decisions/language/D308_B2_PARALLEL_WITHOUT_GUEST_THREADS_RATIFIED_2026_12_24.md)); its implementation is the second part of BUG063.
- On an ordinary close, a job that reaches no cancellation boundary delays the close until it ends.
- No performance measurement was made.
