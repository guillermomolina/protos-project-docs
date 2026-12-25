# I224 / D313-C — Owned process groups: publication and validation

Historical, non-normative evidence for [I224 #1699](https://github.com/protoslang/protos/issues/1699), which implements [D313-C](../../decisions/language/D313_C_OWNED_PROCESS_GROUP_RATIFIED_2026_12_24.md).

## Publication

- [PR #1732](https://github.com/protoslang/protos/pull/1732): merged 2026-12-25 17:35:51 UTC.
- Substantive head: [`b1ab454d2026ca7248d6d609c3e5cbdf8a5e4a7a`](https://github.com/protoslang/protos/commit/b1ab454d2026ca7248d6d609c3e5cbdf8a5e4a7a).
- Finalized head: [`0538b0559bc2312bf3bbb3f669958d9cfb340026`](https://github.com/protoslang/protos/commit/0538b0559bc2312bf3bbb3f669958d9cfb340026).
- Integrated revision: [`a0ad7f63e2911bcd88090ac540d8159923c27373`](https://github.com/protoslang/protos/commit/a0ad7f63e2911bcd88090ac540d8159923c27373), 0.4.385-SNAPSHOT, specification revision 0.1.546.
- The finalized and integrated revisions have the same tree, `c6136455612bf165916cb190eba3bead15deb2e0`.

## Change

`execution.startGroup(...)` launches a program in a process group of its own. `child.endGroup()` forces the end of that group, and resolves once none of its members is executing. `start`, `wait()` and `terminate()` do not change.

- **Specification:** `spec/io/EXTERNAL_PROCESS.md` (new §§4.1 and 7.1), `spec/io/PROCESS_IO.md` §28 and a reference in `spec/io/COMMANDS.md` §1.
- **Implementation:** the Protos execution library, the existing Java host classes and the existing C provider. No new production class.
- **Documentation:** the I/O and authority guide, the CLI guide, the Java embedding guide and the changelogs.
- **Example:** `protos/examples/io/external-execution.protos` ends a descendant that outlived the direct child. No tutorial changed: the external commands tutorial teaches `std:io/commands`, which D313-C leaves unchanged.

## Implementation choices

- **Launch path.** Truffle's process builder has no field for a group and wraps the process it returns, so `startGroup` calls the host's native provider directly. It needs the same grant and the same Context permission to create processes. The project owner approved this in the active interaction within I224, without a separate PLAT decision (agent-recorded provenance). `start` still uses the Truffle builder.
- **Identifier reuse.** The exit of the direct child is observed without reaping it. It is reaped only after its group has ended, so the group identifier cannot be reused while a signal can still be sent.
- **Verification.** The group has ended when two consecutive passes over `/proc` find no executing member. Zombies do not count.
- **Truffle precedent.** Group launch: GraalPy `NativePosixSupport.forkExec` and TruffleRuby `truffleposix_posix_spawn`. Group signal: GraalPy `NativePosixSupport.killpg`. No equivalent was verified for the delayed polling, which follows the existing provider, or for the C code that observes without reaping and reads `/proc`.

## Validation

Local runs, made by the maintainer on Linux x86-64 before the branch was updated to its final base:

- Focal Java classes, first run: 259 tests, 1 failure. A new custody test released its simulated child too early. The test was corrected and its class passed (57 tests).
- Focal Java classes, after merging `main` and correcting the FFM inventory described below: 256 tests, 0 failures, 0 skipped.
- `make check-all`, before that merge: PASS, including 1629 Protos tests. After the merge, a full run stopped at a repository layout check because the Git index still had unmerged entries. The remaining checks were then run separately and passed, with 1632 Protos tests.
- `make build-native` and `scripts/native-test.sh`, before that merge: PASS, including `OWNED_GROUP`. The Native TLS tests were not run locally.

Remote runs:

- Earlier CI runs of the PR failed because `ProtosI144FfmFixtureAbiTest` did not include the new parameter of the native launch function. Its inventory was corrected.
- [FULL CI 51820869163](https://github.com/protoslang/protos/actions/runs/51820869163), attempt 1, on the substantive head: success, 34 of 34 jobs, including the Native regressions.
- [Exhaustive acceptance 51822790141](https://github.com/protoslang/protos/actions/runs/51822790141), attempt 1, on the finalized head: success.

## Acceptance criteria

| Criterion | Result |
|---|---|
| `start`, `terminate()` and `wait()` do not change | Met; the existing suites pass |
| After `endGroup()`, no member is executing, including those that ignore a termination request or outlive the direct child | Met; tested on the JVM and Native |
| Descendants that leave the group are documented as not guaranteed | Met |
| Without group support, `startGroup` fails with `IOError` and starts nothing | Met; tested in a Context embedded in Java. No other operating system was tested |
| `endGroup()` on a child of `start` fails with `InvalidIOArgument`; repeating it succeeds | Met; tested |
| Cancellation after submission does not undo the request | Met; tested |
| Output endpoints reach EOF after the group ends | Met; tested on the JVM and Native |
| Actor death does not end the group | Met by design; no dedicated test |
| Process end attempts to end the whole group | Met; tested, also after the direct child exited |
| No unrelated process can be signalled, including after identifier reuse | Met by design; a test checks that the direct child stays unreaped while a member remains. Reuse itself was not forced |
| `std:io/commands` can use `startGroup` through an adapter | Met; tested |
| Truffle precedent, focal tests and `make check-all` | Met, with the limits stated above |

## Limits

- Linux only. Elsewhere, and in Contexts embedded in Java, `startGroup` fails with `IOError`.
- A descendant that moves to another group or session is not reached.
- If `/proc` hides the processes of other users (`hidepid=2`), a member that changed user can go unnoticed.
- A child in its own group does not receive Ctrl+C from the terminal, and the group can survive an abrupt death of the Protos host.
- A group with running descendants keeps one of the 16 child places of its Process.
