# BUG066 — Closing a Context with leftover TCP work: publication and closure

Historical, non-normative implementation evidence for [BUG066 #1682](https://github.com/protoslang/protos/issues/1682).

## Publication

- [PR #1689](https://github.com/protoslang/protos/pull/1689): merged 2026-12-24 19:11:25 UTC.
- Substantive commit: [`97a30c88f2a909a6680bd02b6b94f3952e3c3df3`](https://github.com/protoslang/protos/commit/97a30c88f2a909a6680bd02b6b94f3952e3c3df3).
- Validated head, after merging `main` at `a9af2c79c21f945f46827878bad854654184e16c`: [`ef89476af63ec19d9333931749e842d7e9cf8876`](https://github.com/protoslang/protos/commit/ef89476af63ec19d9333931749e842d7e9cf8876).
- Finalized head: [`09f6980f4ab0f0a4b00b989784ce63c8a9e558fc`](https://github.com/protoslang/protos/commit/09f6980f4ab0f0a4b00b989784ce63c8a9e558fc). It changes only the changelog and the version.
- Integrated revision: [`9e116659b941ee82227f5f94588a97e93be34b60`](https://github.com/protoslang/protos/commit/9e116659b941ee82227f5f94588a97e93be34b60), 0.4.363-SNAPSHOT. Its tree, `83cc1af5825c0813fd19dbd54d539f0ba1ec4cd6`, is identical to the finalized head's tree.

## Cause and repair

The closing thread dispatched the RootActor's work until none was queued, then blocked until the Process terminated. The network thread publishes the outcome of `listener.close()` to the RootActor later, and the blocked thread was the only one that could dispatch it. The missing completion was the one of the close, not of the cancelled `accept()`. This was established by reading the source and matches the stack in the Issue; it was not traced at run time.

- `ProtosEmbeddedProcess.finalizeForContextClose` now drives the RootActor until it is TERMINATED, through `ProtosActorExecutionDomain.dispatchEnteredUntilActorTerminated`. The wait is a Truffle safepoint, shared with BUG065.
- `ProtosActor.markTerminated` wakes the threads that wait on its domain.

No syntax, normative text or public API changed. The Truffle precedent (TruffleRuby) is in the PR description.

## Validation

- Focal, four classes, 47 tests: the first run had two failures, in the new network tests without guest threads. Their expectation contradicted `FUTURES_AND_TASKS.md` §29, under which a Task cannot suspend there. Only the tests were corrected; `ProtosEmbeddedNetworkTest` then passed 19 of 19. The other three classes had passed in the first run.
- `make check-all`, before the merges with `main`: PASS, including 1,629 Protos tests.
- [FULL CI 51647973329](https://github.com/protoslang/protos/actions/runs/51647973329) on the validated head: success, 33 of 33 jobs.
- [Exhaustive acceptance 51650302567](https://github.com/protoslang/protos/actions/runs/51650302567) on the finalized head: success.

Local builds and tests were run by the maintainer.

## Acceptance criteria

| Criterion | Result |
|---|---|
| The cause is confirmed and recorded in the Issue | Met by source reading; not traced at run time |
| `close()` returns after the cleanup has ended and the listener is released | Met in an equivalent test; the Issue's exact source was not run |
| The TCP connection case and the `ProtosCli` sequence are tested, and fixed or recorded as unaffected | Met: the connection is fixed and tested; the CLI is unaffected by source reading, with a test for a failing program |
| No guest code after the terminal boundary, and no hidden guest thread | Met by design; the listener tests check that no Actor carriers were started |
| The regression test is bounded | Met: 10 seconds per close, 20 seconds for the CLI |
| The production change follows Truffle precedent | Met |

## Limits

- The new tests were not run against the code before the repair. The original failure comes from the probe recorded in the Issue.
- The new embedding cases were not tested separately on Native Image.
- An interrupt during the close, and `close(true)` called while an ordinary close is waiting, have no dedicated test.
- Cleanup that never finishes can still delay an ordinary close forever, as `ACTORS.md` §24A accepts.
