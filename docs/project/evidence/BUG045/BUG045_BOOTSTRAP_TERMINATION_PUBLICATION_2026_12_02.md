# BUG045 — Actor bootstrap termination custody and cleanup ordering (2026-12-02)

**Non-normative, revision-bound implementation and closure evidence.**

- Owning Issue: [BUG045 / #1243](https://github.com/guillermomolina/protos/issues/1243).
- PROTOS_REVISION: [c9c78f68882bc73c4b9920957ba9556f4133eaf2](https://github.com/guillermomolina/protos/commit/c9c78f68882bc73c4b9920957ba9556f4133eaf2).
- Version: 0.4.265-SNAPSHOT.
- Commit: `BUG045: Preserve Actor bootstrap custody and cleanup ordering during termination`.
- Governing authority: [D251-A1 / #1088](https://github.com/guillermomolina/protos/issues/1088), [I158 / #1091](https://github.com/guillermomolina/protos/issues/1091), [ACTORS.md](https://github.com/guillermomolina/protos/blob/c9c78f68882bc73c4b9920957ba9556f4133eaf2/spec/concurrency/ACTORS.md), [FUTURES_AND_TASKS.md §29](https://github.com/guillermomolina/protos/blob/c9c78f68882bc73c4b9920957ba9556f4133eaf2/spec/concurrency/FUTURES_AND_TASKS.md), and [DISTRIBUTED_RUNTIME.md](https://github.com/guillermomolina/protos/blob/c9c78f68882bc73c4b9920957ba9556f4133eaf2/spec/concurrency/DISTRIBUTED_RUNTIME.md).

## Diagnosis and disposition

The [2026-11-28 CI failure](https://github.com/guillermomolina/protos/actions/runs/46131659037/job/140938509151) at product revision `487494130365d8610feccf6902f57bb85b1fdca6` reported a TimeoutException instead of ExecutionException from the bounded service-opening wait following Process termination during pending Future.value(). Subsequent CI passes did not prove the absence of a race.

The scheduler could observe TERMINATING before the bootstrap custodian had published its deferred abandon obligation, clear its sole scheduler-side bootstrap reference, and subsequently fail to schedule the cleanup. The added controlled ManualExecutor regression reproduced this defect before repair (expected [cleanup], observed []). The historical CI interleaving itself was not captured; attribution is consistent with the symptom, not retrospective proof.

A second ordering hazard was identified statically: pendingAbandon could become visible before beginBootstrapCleanupForRuntime() had accounted for it, allowing cleanup to overtake accounting. The repair preserves the existing domain-before-custody monitor order used by the synchronous bootstrap wait.

## Exact published delta

- `src/main/java/com/guillermomolina/protos/runtime/actors/ProtosActorScheduler.java`: runOneSegment retains bootstrap custody during termination until owner release or selection of deferred cleanup; stale control turns remain excluded.
- `src/main/java/com/guillermomolina/protos/execution/bytecode/activation/tasks/ProtosActorBootstrapSuspension.java`: terminationBegun accounts for retained cleanup before publishing pendingAbandon under existing domain/custody monitors; notifications and observer release remain outside these monitors.
- `src/test/java/com/guillermomolina/protos/runtime/internal/actors/ProtosActorSchedulerObservationPermitTest.java`: bug045TerminationBeforeCleanupPublicationRetainsBootstrap asserts exactly-once cleanup, no stale resumption, no retained custody or accounting obligation and TERMINATED.
- `src/test/java/com/guillermomolina/protos/execution/integration/process/ProtosActorBootstrapTest.java`: bug045CleanupPublicationCannotOvertakeDomainAccounting uses real suspended bootstrap, a held domain monitor and a terminating thread; verifies no premature cleanup publication, false opening outcome, released continuation and no behavior/late READY.
- `pom.xml` and `CHANGELOG.md`: matching 0.4.265-SNAPSHOT metadata after tests.

No new production classes, methods, locks, scheduler, task, fallback, guest semantics, Bytecode DSL changes or timeout inflation. Taskless initialization exclusivity and owner-domain abandonment remain governed by D251-A1. Related historical BUG027/#971 (owning HTTP connection), BUG038/#1132 (HTTP EOF observation ordering) and BUG041/#1183 (external-child custody) are independently scoped, already closed, and not reopened.

## Reference inspection

GraalPy [AsyncHandler.java](https://github.com/oracle/graalpython/blob/master/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/runtime/AsyncHandler.java) (inspected blob 7f653b53ea3451ae9646c95677b905b5d0b9bb8d), SharedFinalizer.addLiveReference (@TruffleBoundary) and registerAsyncAction, retains cleanup ownership until handoff. [PythonContext.java](https://github.com/oracle/graalpython/blob/master/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/runtime/PythonContext.java) (blob 35058e1134b04c35250d49b10476912d8ea81745), disposeThread and joinPythonThreads, orders invalidation and resource disposal. Truffle [PolyglotThreadLocalActions.java](https://github.com/oracle/graal/blob/master/truffle/src/com.oracle.truffle.polyglot/src/com/oracle/truffle/polyglot/PolyglotThreadLocalActions.java), submit and notifyLastDone, coordinates pending obligations and retirement under an existing monitor. These are analogous ownership/ordering patterns, not literal equivalents of Protos Actor scheduling; the repair changes existing Protos machinery rather than introducing a new Java mechanism.

## Human-executed validation

| Gate | Result |
| --- | --- |
| Original bootstrap class, -Xbatch | 21/21 PASS (18.85 s) |
| Original affected method, five separate invocations | 5/5 PASS, owner report |
| Four related classes, two-worker class-parallel -Xbatch | 33/33 PASS (2026-12-02 11:23:21 UTC) |
| New scheduler regression before repair | 1 FAIL, expected [cleanup] but was [] (11:28:48 UTC) |
| Seven affected classes after repair | 144/144 PASS, zero failures/errors/skips (11:35:56 UTC) |
| Real-bootstrap accounting regression after source-literal escaping correction | 1/1 PASS, zero failures/errors/skips (11:44:06 UTC) |
| Final integrated local acceptance | Maintainer reports all tests PASS and clean git diff --check; make check and make test were requested. Full final transcript not supplied. |
| Publication | Owner reports pushed; exact commit and six-file patch independently read through GitHub. |

The initial accounting-test attempt failed before reaching suspension due to an incorrectly escaped guest source literal; corrected test passed. The accounting regression was not run against the original production revision. The first regression is red/green evidence; the second is positive controlled coverage, not independently witnessed red/green evidence. No separate Native Image acceptance, quantitative performance claim or exact-commit CI success is asserted.

## Closure review

The repair realizes existing normative semantics, requires no design change or new approval checkpoint, and meets the bounded BUG045 acceptance on maintainer-reported local validation and published source identity. Recommend completed closure; retain original CI history and qualified causal attribution. No new blocker or unrelated issue mutation is warranted.
