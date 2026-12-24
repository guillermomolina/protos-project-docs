# BUG063 — Parallel jobs in embeddings that deny guest threads: publication and closure

Historical, non-normative implementation evidence. It covers the second and last part of [BUG063 #1642](https://github.com/protoslang/protos/issues/1642). The first part has its [own record](BUG063_EMBEDDED_PARALLEL_CARRIERS_PUBLICATION_2026_12_24.md).

## Publication

- [PR #1668](https://github.com/protoslang/protos/pull/1668): merged 2026-12-24 11:16:30 UTC.
- Baseline: [`59a2ddf377170e8124e38d7e4ae494b3d603e44f`](https://github.com/protoslang/protos/commit/59a2ddf377170e8124e38d7e4ae494b3d603e44f).
- Substantive head: [`2c6ad0f71a31c3871a83b37d08709b6c6a1d6954`](https://github.com/protoslang/protos/commit/2c6ad0f71a31c3871a83b37d08709b6c6a1d6954).
- Finalized head: [`e971081f7a6461a8203fee8ae63dce3c4c84b5e0`](https://github.com/protoslang/protos/commit/e971081f7a6461a8203fee8ae63dce3c4c84b5e0).
- Integrated revision: [`e794db15aea0c5e2d00b4f3721a9310f7e45d524`](https://github.com/protoslang/protos/commit/e794db15aea0c5e2d00b4f3721a9310f7e45d524), 0.4.355-SNAPSHOT. Its tree, `c4d103514e6f4f5f72c74a0dd82b57e1045713cb`, is identical to the finalized head's tree.

## Repair

It implements [D308-B2](../../decisions/language/D308_B2_PARALLEL_WITHOUT_GUEST_THREADS_RATIFIED_2026_12_24.md), owned by PARALLEL_EXECUTION §71.7D.

- Without guest threads, the job runs in its isolated domain inside the call, which returns an already terminal Future. A failing job fails that Future, not the call.
- A job that would actually suspend fails with an `Error` (D306-A). The thread policy was looked up through an Actor, which a parallel domain does not have. By source reading, such a suspension would previously have raised an internal host exception; this was not reproduced.
- A cancelling Context close interrupts a job running inside the call.
- Embeddings that permit guest threads, and standalone execution, keep their carriers.

Truffle precedents (TruffleRuby and Espresso), and how this case differs from them, are in the PR description.

## Validation

- Focal, on the working tree later committed as the substantive head: 126 tests in 6 classes passed. Seven are new: simple, nested, failing and suspending jobs, a Future that is terminal on return, synchronous input rejection, and a cancelling close of a job that never ends.
- `make check-all`, on the same working tree: PASS, including 1,629 Protos tests.
- [FULL CI 51568761717](https://github.com/protoslang/protos/actions/runs/51568761717), attempt 1, on the substantive head: success, 33 of 33 jobs.
- [Exhaustive acceptance 51573427472](https://github.com/protoslang/protos/actions/runs/51573427472), attempt 1, on the finalized head: success.

Local builds and tests were run by the maintainer.

## Acceptance criteria

| Criterion | Result |
|---|---|
| Reproduction executed under both thread policies | Met, in the first record |
| Guest threads permitted: jobs run on threads entered in the Context, retired before disposal | Met by [PR #1651](https://github.com/protoslang/protos/pull/1651) |
| Guest threads denied: no hidden thread, and a job that does not suspend completes | Met; the tests check that no parallel carriers are created |
| Nested jobs progress with bounded carriers | Met by PR #1651 |
| Path without an execution host is test-only | Met by source inspection: the only such Process found in production sources is the Test Tool's snapshot fixture |
| Regression tests for both policies; standalone behavior unchanged | Met |

## Limits

- A job that never ends keeps the call from returning, as §71.7D rule 6 states.
- By source reading, `parallelReduce` in `std:collections/array` is expected to still fail from three elements without guest threads, because it waits on another pending Task. It was not run, and it is a library change outside BUG063.
- No performance measurement was made.
