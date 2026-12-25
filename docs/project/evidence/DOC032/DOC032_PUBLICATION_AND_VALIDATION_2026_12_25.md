# DOC032 — Hidden terminal input for secrets: publication and closure

Historical, non-normative evidence for [DOC032 #1700](https://github.com/protoslang/protos/issues/1700). It completes the work left pending by the [D316-A+D ratification](../../decisions/language/D316_A_D_NO_HIDDEN_INPUT_API_RATIFIED_2026_12_24.md).

## Publication

- [PR #1717](https://github.com/protoslang/protos/pull/1717): merged 2026-12-25 08:01:47 UTC.
- Substantive commit and validated head: [`ed9b6ad46383a0ed2a25e8f2f198c6996e804af3`](https://github.com/protoslang/protos/commit/ed9b6ad46383a0ed2a25e8f2f198c6996e804af3), on `main` at `218632e036e11443e81c277013142b64a62d664f`.
- Finalized head: [`89254c73ca3517fd21d06e79337ebcacc1380e60`](https://github.com/protoslang/protos/commit/89254c73ca3517fd21d06e79337ebcacc1380e60). It changes only the changelog, its fragment and the version.
- Integrated revision: [`d1c9470b0109d162017ddb2284619a536ccb9c5b`](https://github.com/protoslang/protos/commit/d1c9470b0109d162017ddb2284619a536ccb9c5b), 0.4.367-SNAPSHOT. Its tree, `5d643d02486c43e4badea827af3fa31566c5648b`, is identical to the finalized head's tree.

Published content:

- `docs/guide/11-process-io-filesystems-and-authority.md`: "Ask for a secret without showing it".
- `protos/examples/io/hidden-secret.protos`, linked from the guide and from the examples README.

No change to `spec/`, production Java, capabilities or grants.

## Terminal checks

The maintainer ran the example on 2026-12-25 with a script that opens a Linux kernel pseudoterminal. No interactive shell was involved, so nothing except the recipe could restore echo. The JVM and Native builds came from the working tree over `6ffd5106b`, with the example of this work item. Both gave the same results. The secret never appeared on the terminal.

| Case | Exit status | Result | Echo at the end |
|---|---|---|---|
| Normal input | 0 | Secret received | On |
| Empty input | 0 | Reported as empty, not as cancelled | On |
| Ctrl+D | 0 | Reported as cancelled | On |
| Ctrl+C | 130 | Program ended | On |
| Ctrl+C with `--cooperative-interrupt` | 130 | Program ended | On |
| Invalid UTF-8 | 1 | Error | On |
| SIGTERM sent only to Protos | 143 | `bash` survived | **Off** until Enter was pressed |
| No terminal | 0 | Reported as unavailable; nothing was read | Not applicable |
| Environment variable set | 0 | Secret received without a prompt | Not applicable |

**SIGTERM:** the acceptance criteria allow a case that leaves the terminal without echo to be documented or returned to D316. It was documented in the guide: pressing Enter ends the remaining `bash` and restores echo.

**Ctrl+C:** this settles the doubt left by D316, whose check was read from an interactive Bash.

## Other validation

- `make check-all`: PASS, including 1629 Protos tests. Run by the maintainer.
- [FULL CI 51748835823](https://github.com/protoslang/protos/actions/runs/51748835823) on the validated head: success, 33 of 33 jobs.
- [Exhaustive acceptance 51751506198](https://github.com/protoslang/protos/actions/runs/51751506198) on the finalized head: success.

These checks do not run the example, which needs a terminal.

## Acceptance criteria

| Criterion | Result |
|---|---|
| The recipe uses `execution.start`, not the future `startGroup`, and says why | Met |
| Without a terminal it fails and never reads visibly | Met, checked |
| The listed cases are checked in a terminal, on JVM and Native | Met, on a pseudoterminal |
| The Ctrl+C state is read without an interactive shell | Met |
| A case that leaves the terminal without echo is documented or returned to D316 | Met: SIGTERM is documented |
| The limits of the decision record are documented | Met |
| The text does not promise erasure from memory | Met |

## Limits

- The 4095-byte limit was not tested; it comes from the decision record.
- SIGKILL was not tested, either on Protos or on `bash`. The guide's statement that killing Protos with SIGKILL behaves like SIGTERM is an inference.
- The checks cover one Linux environment.
