# I226 / D314-B — Cooperative cleanup on SIGTERM: publication and validation

Historical, non-normative evidence for [I226 #1702](https://github.com/protoslang/protos/issues/1702), which implements [D314-B](../../decisions/language/D314_B_COOPERATIVE_TERMINATION_REQUEST_RATIFIED_2026_12_24.md).

## Publication

- [PR #1738](https://github.com/protoslang/protos/pull/1738): merged 2026-12-25 15:17:29 UTC.
- Substantive head: [`660acc26179a0a54cfa6c5c5fb31be82e0ec8179`](https://github.com/protoslang/protos/commit/660acc26179a0a54cfa6c5c5fb31be82e0ec8179).
- Finalized head: [`36c0e0603a00b5807553a1b3e6fd54710f67015a`](https://github.com/protoslang/protos/commit/36c0e0603a00b5807553a1b3e6fd54710f67015a).
- Integrated revision: [`04ef0198221769d330a93c76a25230141e2ca89e`](https://github.com/protoslang/protos/commit/04ef0198221769d330a93c76a25230141e2ca89e), 0.4.378-SNAPSHOT, specification revision 0.1.545, on `main` at `a2e0575589a1e40a713bcb8f71a5708f608f4220`.
- The finalized and integrated revisions have the same tree, `3d8ae7a03c754d1d2fc15d3805915472a09d143e`.

## Change

With `--cooperative-interrupt`, SIGTERM requests the same cancellation of the RootTask as SIGINT, and `ensure` cleanup runs. The first accepted signal selects the status: 130 for SIGINT, 143 for SIGTERM.

- **Specification:** `spec/io/PROCESS_IO.md` §28.1.
- **Implementation:** the existing `StandaloneInterruption` policy in `ProtosCli` registers both signals and restores every replaced handler. No new production class.
- **Documentation:** CLI help, `docs/guide/tools/cli.md`, `docs/guide/08-futures-and-structured-concurrency.md` and the changelogs. The terminal guide needed no change.

## Validation

Local runs, made by the maintainer on Linux x86-64 before the branch was updated to its final base:

- Focal Java classes: 120 tests, 0 failures, 0 skipped.
- Terminal harness unit tests: 125 passed.
- `make check-all`: PASS, including 1629 Protos tests.
- `make test-protos-foreign`: the five new SIGTERM scenarios passed. `I205_CLIPBOARD_COMPOSITOR` was `UNSUPPORTED` on that host.
- `make test-native`: PASS.

On the final base:

- [FULL CI 51803718804](https://github.com/protoslang/protos/actions/runs/51803718804), attempt 1: success, 34 of 34 jobs. Its Native regression job reports status 143 for `COOPERATIVE_TERMINATION` and 0 for `IGNORED_TERMINATION`.
- [Exhaustive acceptance 51805703982](https://github.com/protoslang/protos/actions/runs/51805703982), attempt 1: success.

## Acceptance criteria

| Criterion | JVM | Native |
|---|---|---|
| SIGTERM runs cleanup that suspends, and the status is 143 | Tested with SOURCE, `-e` and `run` | Tested with `-e` |
| SIGINT alone gives 130 | Existing tests | Not run separately |
| SIGTERM then SIGINT keeps 143, and cleanup completes | Tested | Tested |
| SIGINT then SIGTERM keeps 130, and cleanup completes | Tested | Not run separately |
| A guest failure during cleanup gives 1 | Tested | Not run separately |
| A failed handler restoration gives 70 | Tested for SIGINT; the SIGTERM handler is still restored | Not run separately |
| A refused second registration restores the first handler | Tested in the policy itself, not through a complete program | Not run separately |
| A signal inherited as ignored stays ignored | Tested | Tested |
| Without the option, SIGTERM ends the program without cleanup | Tested | Not run separately |
| 143 prevails over a status selected through D312-B | Pending: I223 is not integrated | Pending |

The five harness scenarios are also registered for the packaged Native distribution (`dist/validate_native.py`), but were not run against it.

## Remaining reconciliation

[I223 #1695](https://github.com/protoslang/protos/issues/1695) was not integrated when I226 was published. It owns the rest of the shared precedence: "130 or 143" in its new §28.2 and in the CLI status table, and a test that 143 prevails over the selected status.

## Accepted cost

With the option, a program that does not reach a suspension no longer ends on SIGTERM and needs SIGKILL. D314-B accepts this cost.
