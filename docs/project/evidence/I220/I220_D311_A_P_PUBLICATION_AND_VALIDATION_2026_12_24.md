# I220 / D311-A+P — Host evaluations follow the host-entry rules: publication and closure

Historical, non-normative implementation evidence for [I220 #1687](https://github.com/protoslang/protos/issues/1687), which implements [D311-A+P](../../decisions/language/D311_A_P_HOST_ENTRY_LEFTOVER_TASKS_RATIFIED_2026_12_24.md).

## Publication

- [PR #1688](https://github.com/protoslang/protos/pull/1688): merged 2026-12-24 18:46:55 UTC.
- Baseline: [`46f1745a5bf6409ee9ab7dc97c332d313231037b`](https://github.com/protoslang/protos/commit/46f1745a5bf6409ee9ab7dc97c332d313231037b).
- Validated head: [`e7921cb006713cc5926deab808ab28dd4689497e`](https://github.com/protoslang/protos/commit/e7921cb006713cc5926deab808ab28dd4689497e).
- Finalized head: [`a93a956c62ebb76efa913596a0ef89db47509e39`](https://github.com/protoslang/protos/commit/a93a956c62ebb76efa913596a0ef89db47509e39).
- Integrated revision: [`a9af2c79c21f945f46827878bad854654184e16c`](https://github.com/protoslang/protos/commit/a9af2c79c21f945f46827878bad854654184e16c), 0.4.362-SNAPSHOT, specification 0.1.539. Its tree, `1f2ca71b1e6bade213807785bbaf10e8e1a4e3b5`, is identical to the finalized head's tree.

## Change

- **Specification:** `FUTURES_AND_TASKS.md` §29 states that every standard embedding evaluation is a host-initiated entry, and adds rule 10. `MODULES.md` and `PROCESS_IO.md` refer to it.
- **Runtime:** `ProtosEmbeddedProcess.evaluate` no longer runs a root Task. It uses the admission, suspension and termination path that `Value.execute` already used. No class, thread or API was added.
- **Documentation:** the Java embedding guide and the futures guide.

The Truffle precedent (GraalJS) is in the PR description. This is an incompatible embedding change; the changelog gives the migration.

## Integration with BUG065 and BUG067

Both entered `main` while this PR was open. The merge conflicted only in `ProtosEmbeddingLifecycleTest`, and all tests were kept.

One BUG065 test expected `eval` to block on Tasks it did not observe, which D311 rules out. It failed in [CI 51623785201](https://github.com/protoslang/protos/actions/runs/51623785201). Its source now ends with `never.value()`, so the evaluation still waits and the test still checks that a cancelling close ends it.

## Validation

- Focal, before the merge with `main`: 150 tests in 7 classes. One failed, because a new test expected `TERMINATED` while two Tasks still owed cleanup. The expectation was corrected and its class passed (14 tests); production code did not change.
- `make check-all`, before that merge: PASS, including 1,629 Protos tests.
- Focal, after that merge: 114 tests in 4 classes passed.
- [FULL CI 51644027512](https://github.com/protoslang/protos/actions/runs/51644027512), attempt 1, on the validated head: success, 33 of 33 jobs.
- [Exhaustive acceptance 51646602350](https://github.com/protoslang/protos/actions/runs/51646602350), attempt 1, on the finalized head: success.

No local `make check-all` log was found for the merged branch; the FULL CI covers that combination. Local builds and tests were run by the maintainer.

## Acceptance criteria

| Criterion | Result |
|---|---|
| Every evaluation, including the first, is a host entry and creates no Task | Met; tested |
| An evaluation returns with unobserved work pending, and a later waiting entry lets it run | Met; tested |
| An evaluation can wait with `value()`; a nested one cannot | Met; tested |
| `Context.close(true)` and Process termination end a waiting evaluation | Met; both tested |
| Program files, `-e`, the CLI REPL, service sessions and spawned Actors do not change | Met; their execution paths were not modified and the existing suites pass |
| Truffle precedent verified, focal tests and `make check-all` pass | Met, with the limit on `make check-all` stated above |

## Limits

- The new lifecycle tests run on the JVM. No Native Image test was added for this contract.
- [BUG066 #1682](https://github.com/protoslang/protos/issues/1682), a `Context.close()` that hangs on leftover TCP work, is separate and was still open at this publication.
