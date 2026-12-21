# I217 / PLAT086-P3 — Publication and validation

Date: 2026-12-20. Historical, non-normative implementation evidence.

## Publication identity

- [I217 #1564](https://github.com/guillermomolina/protos/issues/1564); [D306 #1565](https://github.com/guillermomolina/protos/issues/1565).
- [PLAT086 ratification](https://github.com/guillermomolina/protos-project-docs/blob/3390b13368aca40f0955f2cb282b02f1a2cee2b6/docs/project/decisions/platform/PLAT086_P3_STACK_PRESERVING_EXECUTION_RATIFIED_2026_12_20.md); [D306-A ratification](https://github.com/guillermomolina/protos-project-docs/blob/208add683a201659f28e16207c8361083240a64d/docs/project/decisions/language/D306_A_SUSPENSION_WITHOUT_GUEST_THREADS_RATIFIED_2026_12_20.md).
- [PR #1566](https://github.com/guillermomolina/protos/pull/1566), merged 2026-12-20 19:21:25 UTC.
- PROTOS_REVISION: `05e0b4b3d4b20953c9d76ba04784c09a71351a49`.
- Implementation `0.4.305-SNAPSHOT`; specification `0.1.534`.
- Base: `a3f3ad97d0d463c06ffb46e1deb11d67e4d13049`.
- Substantive head: `84be130b43374707511dc23bc308bb40c9183059` (I217-C4d).
- Finalized PR head: `4081d5622f5ad40d1cb29b5f9b64c5846ca09826`.

## Delivered scope

The C′ continuation protocol is replaced by stack-preserving Truffle threads:

- A pending `Future.value()` in a Task parks the Task's own platform thread in place (`virtual(false)`, PLAT086 amendment A1). The thread uses the 64 MiB guest call stack.
- Host entries, persistent REPL units and host-driven root Tasks wait on their calling host thread. A host-driven root Task runs there whether or not its Process has an execution host.
- Actor initialization waits on its host caller or on its own thread.
- D306-A: in a Process whose host does not permit guest thread creation, an actual suspension signals an `Error` at its point. Host-initiated entries and host-driven root Tasks are exempt. A Task inside a synchronous foreign callback resolves or rejects its wait at the suspension point.
- Standalone hosted Contexts permit thread creation (owner-approved P0, I217-B4). The Tasks of a P domain use the Task threads of the host it was placed under.
- Ordinary calls and numeric, indexed and construction producers no longer compose or guard a continuation. Their results are always complete.
- `ProtosTailCallContinuation` and `ProtosNativeSuspension` are removed, along with the `IoReleaseResumeChild` and `ResumeDispatchedContinuation` Bytecode operations.
- The TextReader, TextWriter, BufferedReader and BufferedWriter drivers are re-entrant steps (scope note in PLAT086).
- The lifecycle-release driver waits in place on its own thread. It keeps its own Bytecode DSL `Yield` only in a Process without guest threads (PLAT086 exception).

Slices on the branch: A, B1–B4, C1, C2a, C2b, C3, C3a, C3b, C3c-1, C3c-2a, C3c-2b, C4, C4b, C4c, C4d. The normative change is D306-A (`spec/changelog/pending/D306-A.md`).

### Owner-approved test deletions

The owner reviewed and approved each deletion list before removal. Only tests of the C′ machinery itself were deleted: hand-built yielding roots, hand-built native or I/O suspension leaves, and published or retained continuations driven from the test thread. Two whole classes were removed (`ProtosPerf006B3DTopLevelTaskPublicationTest`, `ProtosPlat029IoOperationCPrimeDriverTest`). Semantic tests that relied on C′, such as the Actor and group lifecycle test, were converted to real pending Futures on Task threads instead.

## Validation

All builds and tests were run locally by the maintainer:

- Focal suites per slice, up to 111 classes and 1,621 tests for the last driver slice, all passing.
- `make check-all` after each slice: BUILD SUCCESS, `STATUS=PASS`. The generated-bytecode BCI-PE baseline dropped the two removed operations (558 of 560 transitions proven, 0 at risk).
- Final full `make test-java`: 8,018 tests.
  - Three runs exposed shape tests that the focal lists had missed, a race on the static host-entry test hook (now serialized with a JUnit `ResourceLock`), and timing-dependent waits in the REPL and idle-carrier safepoint tests. All were fixed in C4b–C4d.
  - The last idle-carrier fix passed 5 of 5 isolated runs.
- Three regressions against `main` were confirmed to pass on `main` (68/68) and were fixed on the branch: the standalone session gate, the host-entry producer characterization and the logical-case stack overflow.
- [FULL CI 50663241500](https://github.com/guillermomolina/protos/actions/runs/50663241500), attempt 1, on the substantive head `84be130b4`: 33 of 33 jobs successful ([protos-pr-validation job 156335999034](https://github.com/guillermomolina/protos/actions/runs/50663241500/job/156335999034)).
- [Exhaustive acceptance 50668839310](https://github.com/guillermomolina/protos/actions/runs/50668839310), attempt 1, on the finalized head `4081d5622`: [protos-pr-exhaustive job 156348113299](https://github.com/guillermomolina/protos/actions/runs/50668839310/job/156348113299) successful.

### Performance

bubble-sort (protos-benchmarks), single owner measurements on a free host:

| | Compiled | First execution |
|---|---|---|
| Before I217-C3b | 2.67 µs | 131 ms |
| After I217-C3b | 2.66 µs | 113 ms |

Steady state did not change, because profiling already folded the never-taken continuation checks out of compiled code. No speedup of compiled code is claimed. The first-execution improvement is one measurement and is not confirmed.

## Deferred work and closure boundaries

- `enableYield` stays enabled only for the lifecycle-release driver in a Process without guest threads (see the PLAT086 note on the outcome of I217-C3). Disabling it needs a new design decision.
- Numeric, indexed and construction producers still return a Boolean answer, always `false`, which is discarded with a `pop`. Changing their signature to `void` is a mechanical follow-up with no behavioral effect.
- Open outside I217:
  - HOST-FUT-1 rule 9: the embedded host-entry wait dispatches RootActor work.
  - P carriers without an execution host ignore the Context thread policy.
  - Terminal desktop UI responsiveness: reported slow by the owner after merge; startup and per-redraw measurement is pending as separate PERF work.
- D306-A: under the ratified rule, an `Actor.spawn` whose initialization suspends in a Process without guest threads leaves the Actor TERMINATED. This conforms to ACTORS (an unhandled initialization error terminates the Actor). It is not a DISTRIBUTED_RUNTIME §43 defect, and the earlier handoff note saying it was is corrected here.

I217 is closed by PR #1566. D306 is closed with this record. No further review is required for this bounded publication.

Reference: [product changelog](https://github.com/guillermomolina/protos/blob/05e0b4b3d4b20953c9d76ba04784c09a71351a49/CHANGELOG.md).
