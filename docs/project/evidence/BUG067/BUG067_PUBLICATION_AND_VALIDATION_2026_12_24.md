# BUG067 — Host entries after RootActor termination begins: publication and closure

Historical, non-normative implementation evidence for [BUG067 #1686](https://github.com/protoslang/protos/issues/1686).

## Publication

- [PR #1690](https://github.com/protoslang/protos/pull/1690): merged 2026-12-24 16:48:19 UTC.
- Baseline: [`fb25b17c479b2c8c660796ad63ba4769735eef88`](https://github.com/protoslang/protos/commit/fb25b17c479b2c8c660796ad63ba4769735eef88).
- Substantive commit and validated head: [`07b4b29c9159a46ac7efa7ba5225c5d73669ecc6`](https://github.com/protoslang/protos/commit/07b4b29c9159a46ac7efa7ba5225c5d73669ecc6).
- Finalized head: [`1f7977e0ebec42ee5a13abba1b7ea81399077b9f`](https://github.com/protoslang/protos/commit/1f7977e0ebec42ee5a13abba1b7ea81399077b9f).
- Integrated revision: [`9c532f2ecd97888d7f7b6fa711f47482a7bdcc7d`](https://github.com/protoslang/protos/commit/9c532f2ecd97888d7f7b6fa711f47482a7bdcc7d), 0.4.360-SNAPSHOT. Its tree, `10af1ff1bde0917231109c7acf9c4cf9d02627e2`, is identical to the finalized head's tree.

## Cause and repair

`ProtosEmbeddedProcess.enterRootActor` checked only `stopped`, which a termination request sets when the Process terminates, not when RootActor termination begins. After `Actor.current().stop()` the Process keeps running, so new entries were still admitted.

- An outermost entry is now rejected when the RootActor is `TERMINATING` or `TERMINATED`. The check is the one that already stopped a suspended entry from resuming, renamed from `hostEntryMayResume` to `hostEntryMayRun`.
- A nested callback inside a turn that was already executing keeps its behavior.
- Binding reads keep the previous admission through `enterForBindingRead`, because they execute no guest code.

No normative text changed. The Truffle precedent (GraalPy) is in the PR description.

## Contract reading

`ACTORS.md` §24A forbids new ordinary Actor turns once termination begins. §24C calls a synchronous host entry an Actor-local execution turn "for the purposes of unhandled Error fatality", and §32 makes the RootActor an ordinary Actor. The repair therefore treats an outermost host entry as a turn under §24A. This reading was stated to the owner before validation and in the PR description; no `Dxxx` decision was opened.

## Validation

- Reproduction, with the new tests and without the production change: `ProtosEmbeddingLifecycleTest`, 12 tests, 3 failures. They are the three new tests, and each failed because an entry was admitted.
- Focal, with the change: 113 tests in 5 classes passed.
- `make check-all`: PASS, including 1,629 Protos tests.
- [FULL CI 51624125893](https://github.com/protoslang/protos/actions/runs/51624125893), attempt 1, on the validated head: success, 33 of 33 jobs.
- [Exhaustive acceptance 51627746906](https://github.com/protoslang/protos/actions/runs/51627746906), attempt 1, on the finalized head: success.

The local runs used the baseline `0eec12f0355c042f9e41501452efc30e04ae91d7`, before BUG065. The commit was then rebased onto `fb25b17c`; its `src` patch is unchanged, and the FULL CI covers the combination. Local builds and tests were run by the maintainer.

## Acceptance criteria

| Criterion | Result |
|---|---|
| Both cases are reproduced or refuted | Met: reproduced with `Value.execute`, both with the RootActor stopped and still terminating |
| A new outermost `eval` or `execute` is rejected and runs no guest code | Met; both are tested in both cases |
| A nested callback in an executing turn keeps its behavior | Met; one new test |
| Cancellation and `ensure` cleanup still runs, and closing the Context completes | Met; tested with a pending `ensure` |
| Regression tests cover `eval` and `execute` in both cases | Met |
| The production change follows Truffle precedent | Met |

## Limits

- The earlier `Context.eval` failure was not shown separately: in the tests of both cases, the first failing assertion was `Value.execute`. Both use the same admission.
- An entry admitted just before a concurrent termination request counts as already executing. No test exercises that race.
- The rejection was not tested separately on Native Image.
