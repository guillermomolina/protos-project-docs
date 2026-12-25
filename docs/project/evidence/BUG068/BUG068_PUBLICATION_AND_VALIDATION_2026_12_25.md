# BUG068 — Failed writes to standard output and error: publication and closure

Historical, non-normative implementation evidence for [BUG068 #1694](https://github.com/protoslang/protos/issues/1694).

## Publication

- [PR #1721](https://github.com/protoslang/protos/pull/1721): merged 2026-12-25 11:42:28 UTC.
- Baseline: [`0473f36af530694dba0dbe338d1db6eb5d705fbc`](https://github.com/protoslang/protos/commit/0473f36af530694dba0dbe338d1db6eb5d705fbc).
- Substantive commit and validated head: [`e9b08348aedb955d55eed62114fa2bc8cded6e3c`](https://github.com/protoslang/protos/commit/e9b08348aedb955d55eed62114fa2bc8cded6e3c).
- Finalized head: [`54b4108577007a69659f2e42b2c28e88485b5afa`](https://github.com/protoslang/protos/commit/54b4108577007a69659f2e42b2c28e88485b5afa).
- Integrated revision: [`ec123c74f710971775eeab0556b99ea58f54c592`](https://github.com/protoslang/protos/commit/ec123c74f710971775eeab0556b99ea58f54c592), 0.4.371-SNAPSHOT. Its tree, `749fe827b2b67dd60b46e31c8d53259be2654ce2`, is identical to the finalized head's tree.

## Cause and repair

`ProtosCli` gave guest programs `System.out` and `System.err`. These are PrintStreams, which suppress the `IOException` of a failed write, so the write Future completed normally.

- In the executable, guest output now goes directly to the standard output and standard error file descriptors, where a failed write throws. This covers files, `-e`, the REPL, `run`, `--service` and the bundled Tools.
- Programmatic `ProtosCli.run` calls and embeddings keep the streams they supply.
- `protos debug` was not affected: its guest output goes to the debugger client.
- `PrintStream.checkError()` was not used because its error flag stays set, so later successful writes would be reported as failed.

No normative text changed: `PROCESS_IO.md` §25.1 already required the failure. The Truffle precedent (GraalPy) is in the PR description.

## Validation

Reproduction before the change, by the maintainer, with `print("hello")`:

| Executable | `/dev/full` | Closed pipe |
|---|---|---|
| JVM, 0.4.358-SNAPSHOT | Status 0, no diagnostic | Status 0, no diagnostic |
| Native, 0.4.335-SNAPSHOT | Status 0, no diagnostic | Status 0, no diagnostic |

After the change:

- Focal: `ProtosBug068StandardStreamFailureTest`, 5 tests passed, none skipped. They run the executable in its own process.
- `make check-all`: PASS, including 1,629 Protos tests.
- `make test-native`: PASS, with `NATIVE_STREAM_FAILURE_STATUS=1` for the new `/dev/full` check.
- [FULL CI 51772488580](https://github.com/protoslang/protos/actions/runs/51772488580), attempt 1, on the validated head: success, 33 of 33 jobs. Its `native-regressions` job also reports `NATIVE_STREAM_FAILURE_STATUS=1`.
- [Exhaustive acceptance 51778951188](https://github.com/protoslang/protos/actions/runs/51778951188), attempt 1, on the finalized head: success.

The local runs were made by the maintainer on `6ffd5106b`. The commit was then rebased onto `0473f36a`, and the FULL CI covers the combination.

## Acceptance criteria

| Criterion | Result |
|---|---|
| The reproduction is confirmed or refuted on JVM and Native before any change | Met: confirmed on both |
| A failed write to standard output or standard error fails with the ordinary I/O Error, for a full device and for a closed pipe | Met in code for both streams. Tests cover both streams with a full device, and a closed pipe for standard output |
| Embedding streams that already throw keep their behavior | Met by construction: only the executable's own standard streams are replaced |
| Successful output and its order do not change | Met; one new test |
| The production change follows Truffle precedent | Met |

## Limits

- On Native, only a full standard output has a test after the change.
- Failed writes have no separate test under `run`, `--service` or the REPL, nor for a closed pipe on standard error.
- A reader that closes early, as in `protos program | head`, can now end the program with an `IOError` and status 1.
- An uncaught `IOError` is shown as `Error: Object {}`. This is how the CLI already showed Errors without slots; it was not changed here.

## Documentation follow-up

- [PR #1749](https://github.com/protoslang/protos/pull/1749): merged 2026-12-25 16:06:33 UTC as [`9caed8bd83f22995110239322411eab35cd28759`](https://github.com/protoslang/protos/commit/9caed8bd83f22995110239322411eab35cd28759), 0.4.381-SNAPSHOT. Its tree, `d8b29cb6b92feb2568da6f2c78eabbf8e082ec4d`, is identical to the finalized head's tree.
- The I/O guide explains when a write to a standard stream fails and how to handle the `IOError`. The CLI guide gives the resulting status, including for a pipe whose reader closes early.
- [FULL CI 51810011326](https://github.com/protoslang/protos/actions/runs/51810011326), attempt 1: success, 34 of 34 jobs. [Acceptance 51811762494](https://github.com/protoslang/protos/actions/runs/51811762494), attempt 1: success.
- The example in the I/O guide was not run as written. It uses the same `IOError.handle` form as the regression test.
