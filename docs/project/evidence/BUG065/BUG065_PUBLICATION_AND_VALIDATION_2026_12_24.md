# BUG065 — Cancelling close of an evaluation that waits for Tasks: publication and closure

Historical, non-normative implementation evidence for [BUG065 #1681](https://github.com/protoslang/protos/issues/1681).

## Publication

- [PR #1685](https://github.com/protoslang/protos/pull/1685): merged 2026-12-24 16:20:48 UTC.
- Baseline: [`0eec12f0355c042f9e41501452efc30e04ae91d7`](https://github.com/protoslang/protos/commit/0eec12f0355c042f9e41501452efc30e04ae91d7).
- Substantive commit and validated head: [`bd03b584ad8f94729ccb855ca0703bbfc4f83708`](https://github.com/protoslang/protos/commit/bd03b584ad8f94729ccb855ca0703bbfc4f83708).
- Finalized head: [`c78199ad105caa0bd62b3e3c2881778a433de7c1`](https://github.com/protoslang/protos/commit/c78199ad105caa0bd62b3e3c2881778a433de7c1).
- Integrated revision: [`fb25b17c479b2c8c660796ad63ba4769735eef88`](https://github.com/protoslang/protos/commit/fb25b17c479b2c8c660796ad63ba4769735eef88), 0.4.359-SNAPSHOT. Its tree, `a893c9328fa68a793edc9f5d00c4bde0ee3b8100`, is identical to the finalized head's tree.

## Cause and repair

A host evaluation waited for its Tasks in a plain `Object.wait()`. Truffle cannot deliver a Context cancellation there, so neither `eval` nor `close(true)` returned.

- On a thread entered in its Context, `ProtosRootTaskExecution` now waits through `ProtosActorExecutionDomain.dispatchEnteredUntilTerminal`, which uses `TruffleSafepoint.setBlocked`.
- The wait has its own `Interrupter`, which notifies the domain monitor instead of interrupting the thread. A thread interrupt therefore still comes only from the host and still requests cancellation of the root Task.

No syntax, normative text or public API changed. The Truffle precedent (TruffleRuby) is in the PR description.

## Other callers of `dispatchUntilTerminal`

By source reading, a cancelling close cannot reach them, so they are unchanged:

- `ProtosParallelRuntime`: embedded Contexts take `dispatchEntered`, which was already interruptible. The other branch serves internally owned Contexts or no Context.
- `ProtosCapturedProcessExecution` and `ProtosTestResourcefulAttemptBridge`: they run in internally owned Contexts, and `src/main` never calls `close(true)`.

## Validation

- Focal, on the working tree later committed: `ProtosEmbeddingLifecycleTest`, `ProtosParallelEmbeddingTest`, `ProtosActorExecutionDomainTest` and `ProtosI211StandaloneInterruptionTest`, 61 tests passed.
- `make check-all`, on the same working tree: PASS, including 1,629 Protos tests.
- [FULL CI 51620844881](https://github.com/protoslang/protos/actions/runs/51620844881), attempt 1, on the validated head: success, 33 of 33 jobs.
- [Exhaustive acceptance 51623492627](https://github.com/protoslang/protos/actions/runs/51623492627), attempt 1, on the finalized head: success.

Local builds and tests were run by the maintainer.

## Acceptance criteria

| Criterion | Result |
|---|---|
| `close(true)` returns and the waiting call ends as cancelled, for `eval` and `execute` | Met; one new test each |
| Every remaining caller responds to cancellation or is recorded as unreachable | Met by source reading; not tested |
| An ordinary evaluation that waits for its Tasks keeps its result and cleanup | Met for the behavior covered by existing tests |
| The regression test is bounded | Met |
| The production change follows Truffle precedent | Met |

## Limits

- The two new tests were not run against the code before the repair. The original failure comes from the probe recorded in the Issue.
- The cancelling close was not tested separately on Native Image.
- No dedicated test interrupts the host thread during an embedded `eval`.
- An ordinary `close()` can still hang when a leftover Task has pending TCP work: [BUG066 #1682](https://github.com/protoslang/protos/issues/1682).
