# BUG071 — Exit status of an explicit `--allow-execution` that cannot be provisioned: publication and closure

Historical, non-normative implementation evidence for [BUG071 #1713](https://github.com/protoslang/protos/issues/1713).

## Publication

- [PR #1719](https://github.com/protoslang/protos/pull/1719): merged 2026-12-25 07:36:13 UTC.
- Substantive commit and validated head: [`2f1f9e3137d0025a31d745669a7e270cf9072fdb`](https://github.com/protoslang/protos/commit/2f1f9e3137d0025a31d745669a7e270cf9072fdb), on `main` at `f3ba3b2f5fb56ac85f22e6712c3ad1a9b86606b6`.
- Finalized head: [`7208f139110fb2f2fc06560ffbc2cd5043e529a2`](https://github.com/protoslang/protos/commit/7208f139110fb2f2fc06560ffbc2cd5043e529a2). It changes only the changelog, its fragment and the version.
- Integrated revision: [`218632e036e11443e81c277013142b64a62d664f`](https://github.com/protoslang/protos/commit/218632e036e11443e81c277013142b64a62d664f), 0.4.366-SNAPSHOT. Its tree, `b30bb872792ff86f2469adbfc14ff2f81d1acf5d`, is identical to the finalized head's tree.

## Cause and repair

The native process provider was loaded while hosting the Process, and a failure was wrapped in an `IllegalStateException`. The CLI reported it as an internal error, with status 70 and a stack trace. `spec/io/PROCESS_IO.md` ("Unavailable default capability") requires status 1.

- The provider is now selected, and for an explicit grant loaded, when the grant is provisioned, before the Process exists.
- A failure raises `ExecutionGrantProvisioningException`, modeled on `FilesystemGrantProvisioningException`. The CLI prints one line and exits with 1.
- `protos debug` no longer announces its endpoint before this failure.

No specification change. The default grant still loads the provider at the first `start` (D320-A).

## Validation

- Focal: PASS, 163 tests of 8 classes.
- `make check-all`: PASS, including 1629 Protos tests.
- [FULL CI 51746092966](https://github.com/protoslang/protos/actions/runs/51746092966) on the validated head: success, 33 of 33 jobs.
- [Exhaustive acceptance 51748367201](https://github.com/protoslang/protos/actions/runs/51748367201) on the finalized head: success.

The local checks were run by the maintainer on `e806ad3930bc629d481d200a4b8d75414f28b6f0`, the same change before it was rebased over BUG069. The first CI run, on that commit, stopped at classification because the branch was behind `main`; it ran no tests.

## Acceptance criteria

| Criterion | Result |
|---|---|
| File, `-e`, REPL, `run`, `debug` and `--service` exit with status 1 and a one-line diagnostic, before guest execution | Met, tested for each entry and for `run --service`; the tests also require empty stdout and no stack trace |
| The test of the explicit case requires status 1 | Met, in separate tests. The original test now covers only the default grant and was renamed `aProviderThatCannotLoadFailsTheFirstDefaultLaunch` |
| The default grant keeps the D320-A behavior | Met, tested |
| Focal tests and `make check-all` pass | Met |

## Limits

- The tests cause the failure with a missing temporary directory, on Linux and the JVM. This failure was not tested on the Native executable.
- `run --cooperative-interrupt` still prints a stack trace for any bootstrap failure, including a Filesystem one, and exits with 1. This comes from reading the source and was not changed.
