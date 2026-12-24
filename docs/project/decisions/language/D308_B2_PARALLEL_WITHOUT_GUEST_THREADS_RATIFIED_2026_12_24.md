# D308-B2 — `Closure.parallel` without guest thread creation

Owner-selected and ratified design, 2026-12-24. Durable non-normative decision record.

- Owning decision: [D308 #1645](https://github.com/protoslang/protos/issues/1645).
- Triggering work and implementation owner: [BUG063 #1642](https://github.com/protoslang/protos/issues/1642).
- Exact selection target: [decision packet](../../work/D308/D308_PARALLEL_WITHOUT_GUEST_THREADS_PACKET.md), candidate B2.
- Normative owner: `spec/concurrency/PARALLEL_EXECUTION.md` §71.7D, with references in `FUTURES_AND_TASKS.md` §29 and `PROCESS_IO.md` §22.

## Approval

After reviewing the comparison in the active interaction, the project owner was asked to approve B2 with the contract below, and to accept TruffleRuby's `processOnMainThread()` as sufficient precedent. The owner answered "si apruebo B2". This is agent-recorded approval provenance, [also recorded on the Issue](https://github.com/protoslang/protos/issues/1645#issuecomment-8020584798), not an owner-authored comment.

## Selected contract

In a Process whose host does not permit guest thread creation:

1. Validation and the input snapshot are unchanged, and `NonParallelValue` rejection keeps its precedence.
2. The computation runs isolated until it is terminal, before `parallel(...)` returns.
3. The returned Future is fresh and already terminal. Failures are its outcome and are not signaled by the call.
4. An actual suspension inside the computation follows D306-A. Nested P follows the same contract.
5. The caller cannot cancel the computation while it runs.
6. Applicability is fixed by the host's thread policy. No detection API is added.

Processes that permit guest threads are unaffected.

**Accepted costs:** the call blocks its caller, a computation that never terminates prevents it from returning, and speculative work cannot be cancelled early.

**Implementation requirement, not language semantics:** a cancelling Context close must be able to interrupt a running computation.

## GITHUB021 invariant and delta audit

| Invariant or earlier decision | Result |
| --- | --- |
| PROCESS_IO §22: no hidden guest-executing threads | Preserved. |
| §71.7, §71.7A: progress, including nested P | Preserved. |
| §71.12: scheduler independence | Preserved, apart from the blocking and cancellation differences stated in §71.7D. |
| §71.13: synchronous `NonParallelValue` rejection | Preserved. |
| D306-A: suspension without guest threads | Preserved; it applies inside the computation. |
| HOST-FUT-1 | Unchanged. |
| Terminal state of the returned Future | **New guarantee** in these Processes, approved with B2. |

## Publication and validation

- [PR #1647](https://github.com/protoslang/protos/pull/1647), integrated into `main` as [`3a6cea78f`](https://github.com/protoslang/protos/commit/3a6cea78f9cbdbb921ae9fc4aebcbe2ebf621d8c): Protos 0.4.345, specification 0.1.536.
- [FULL CI](https://github.com/protoslang/protos/actions/runs/51510974983) passed for the unfinalized head `7eb4e965a6430f5f96dc3915bd2c2ba2386b9652`.
- [Exhaustive acceptance](https://github.com/protoslang/protos/actions/runs/51513048430) passed for the finalized head `e0a593c6efbde741a5ca288c86d7c115542e55b8`.
- An earlier [CI run](https://github.com/protoslang/protos/actions/runs/51510704846) stopped at classification because the branch was behind `main`. No tests ran in it.

These runs validate a specification-only change. They are not evidence that the runtime implements B2.

## State at ratification

The runtime does not implement B2 yet. BUG063 owns that work, including one defect found by source reading: `rejectsSuspension` looks up the Actor of the execution domain, which a P domain does not have. A suspension inside P would therefore raise a host `IllegalStateException` instead of the handleable `Error` that D306-A requires.

## Deferred

- Restructuring `parallelReduce` in `std:collections/array` so that it does not wait on another pending Task.
- D299, which concerns host-entry dispatch and does not affect B2.
- Any explicit resource or latency control for P.
