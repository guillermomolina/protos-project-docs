# I223 / D312-B — Program-selected exit status: publication and validation

Historical, non-normative evidence for [I223 #1695](https://github.com/protoslang/protos/issues/1695), which implements [D312-B](../../decisions/language/D312_B_PROGRAM_SELECTED_EXIT_STATUS_RATIFIED_2026_12_24.md).

## Publication

- [PR #1727](https://github.com/protoslang/protos/pull/1727): merged 2026-12-25 18:42:31 UTC.
- Substantive head: [`3fff15546a86f933c7618fd2bc66ca2d91cbc087`](https://github.com/protoslang/protos/commit/3fff15546a86f933c7618fd2bc66ca2d91cbc087).
- Finalized head: [`d93717d88b0318fcd76cac548f2b0011c599aeb1`](https://github.com/protoslang/protos/commit/d93717d88b0318fcd76cac548f2b0011c599aeb1).
- Integrated revision: [`96350d44403d9f85c53fb77cb7f4a2470bee68ec`](https://github.com/protoslang/protos/commit/96350d44403d9f85c53fb77cb7f4a2470bee68ec), 0.4.387-SNAPSHOT, specification revision 0.1.547.
- The finalized and integrated revisions have the same tree, `2013cdfddf3d2f82fdb72d91472fc1b6b5f7068f`.

## Change

`process.setExitCode(code)` records an Integer from 0 to 255 as the exit status of a standalone program and returns `null`. The program continues and ends normally.

- **Specification:** `spec/io/PROCESS_IO.md`, new §28.2 and changes in §§22, 26, 28 and 28.1.
- **Implementation:** the existing Process runtime, Process protocol and launcher classes. No new production class.
- **Documentation:** the I/O and authority guide ("Choose the exit status"), the CLI guide and the changelogs. The CLI guide also gained the missing statuses 130 and 143, and the correct `Error:` prefix for an uncaught Error.
- **Tutorials and examples:** none changed. The guide has the runnable patterns.
- **Truffle precedent:** the `process.exitCode` setter of graal-nodejs (`lib/internal/bootstrap/node.js`), read in source. No Truffle node, annotation or cache was added.

## Validation

- [FULL CI 51828830551](https://github.com/protoslang/protos/actions/runs/51828830551), attempt 1, on the substantive head: success, 34 of 34 jobs, including the Native image and the Native regressions.
- [Exhaustive acceptance 51830899355](https://github.com/protoslang/protos/actions/runs/51830899355), attempt 1, on the finalized head: success.
- Local runs by the maintainer on earlier states of the branch: the focal Java classes passed after one correction to a new test, and `make check-all` passed once, with 1630 Protos tests. After the first merge of `main`, a second `make check-all` stopped at a repository check because the Git index had unmerged entries. No later complete local run is recorded; the FULL CI run above covers the final substantive content.
- Earlier CI runs of the PR failed because `ProtosNetworkAuthorityConfinementTest` did not list the new Process operation. Its list was corrected.

## Acceptance criteria

| Criterion | Result |
|---|---|
| Direct SOURCE, `-e`, `run` and `debug` end with the selected status; without a call, statuses do not change | Met; tested on the JVM. Native tested with `-e` |
| 0 to 255 accepted; any other value fails and keeps the previous status; the last valid call wins | Met; tested with six values of the range, including both limits |
| The call returns `null` and execution continues; `ensure` cleanup and child Tasks may still select | Met; tested |
| 70, 1 and accepted interruption prevail over the selected status | 1, 130 and 143 tested; 70 met by design, without a dedicated test |
| The call fails from another Actor, and in the REPL, services, embedding, bundled Tools and Test Tool Cases | Met; bundled Tools by design, the others tested |
| An imported module that receives `process` can select the status | Met; tested |
| A child's normal exit code can be passed on; the `null` of a signalled child fails | Met; tested. Native tested with a normal exit |
| Truffle precedent, focal tests and `make check-all` | Met, with the limits stated above |

This also completes the reconciliation that [I226 #1702](https://github.com/protoslang/protos/issues/1702) left to I223: "130 or 143" in §28.2 and in the CLI status table, and a test that 143 prevails over the selected status.

## Accepted cost

The call does not stop execution. A program that selects a status and does not return continues running.
