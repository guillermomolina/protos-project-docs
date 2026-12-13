# D298-C2 — Exact owner selection and source audit

Date: **2026-12-13**.

Status: **OWNER SELECTED — RATIFICATION REVIEW REMAINS OPEN**. This immutable evidence is non-normative; it neither changes the product specification nor authorizes implementation.

- Owning decision: [D298 #1499](https://github.com/guillermomolina/protos/issues/1499).
- Repair owner: [BUG057 #1496](https://github.com/guillermomolina/protos/issues/1496).
- [Exact approval transcription](https://github.com/guillermomolina/protos/issues/1499#issuecomment-7667704183).
- Source audit baseline: [product revision 441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5](https://github.com/guillermomolina/protos/commit/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5), read-only, not a validated implementation or regression-introduction revision.

## Approval provenance and bounded candidate

Following the design comparison in the active conversation, the owner expressly stated “apruebo D298-C2” on 2026-12-13 and authorized a bounded documentation commit and push. The selected candidate is C2, not C1, C3, C6 or any unpresented refinement. The issue comment transcribes the active interaction; it is not represented as an owner-authored GitHub comment.

Q1: one persistent REPL Process, one RootActor, one persistent lexical context, with ordinary on-demand Actor-incarnation root asynchronous scope. After a submitted unit returns, independently runnable Tasks can progress without additional input; weak fairness applies under its existing prerequisites. No implied observation, wait, cancellation, ownership transfer, RootTask, per-expression Task or duplicate scheduler. Rendering an ordinary returned Future does not implicitly call value().

Q2: permit Task-free REPL expression suspension at an authorized pending observation, retaining the exact continuation and custody of the active expression, while releasing exclusive guest execution of the suspended segment. Other eligible RootActor segments may run serially; no second submitted expression may execute during the suspended entry. Resume exactly once at the suspension point, without replay or duplicated effects. Preserve ordinary lexical/object identities, error/control state, Future outcomes and cancellation rules. No hidden preemption or new guest syntax/API. Explicit suspension does not authorize suspension across synchronous foreign callbacks.

Rendering mutable results and D227/D228 observation must be coherent under effective Actor admission; a Context lifecycle read lock or persistent gate alone is insufficient. Completion is read-only and fail-closed. REPL recovery must happen before an Error escapes a fatal Actor boundary, without implicit rollback, retry or Process resurrection. Independent asynchronous failures remain in their Futures. EOF, :quit and :exit retain session termination, cooperative cancellation and existing cleanup/custody rules; no new timeout, hard kill or D297 signal policy. Standard-input ownership and the exact recovery/admission boundary need final reconciliation; no implicit permission to change them.

Q1 and Q2 remain separable. The standard embedding HOST-FUT-1 contract is **not** amended by C2. Its witnessed implementation/specification discrepancy is a distinct unresolved reconciliation; investigate separately instead of transferring the current embedding behavior into the normative contract. The owner did not select either restoring exclusive embedding suspension or widening it to cooperative same-Actor progress. D251 initialization exclusivity is not reopened.

## Human-reported evidence

D298 and BUG057 record JVM and Native standalone Future observation returning 42, while the persistent REPL did not dispatch the producer during input wait and reported the missing C-prime continuation-entry error. Initial JVM focused run: 90 tests, 4 failures, 0 errors; corrected embedding characterization 58/58 PASS; REPL 29/32 PASS. Embedding witness: admissionRetained=true, continuationSuspended=true, producerDispatched=true, producerWaiters=1, gateObservers=0; result 42, concurrent host entry rejected, TERMINATED with zero live Tasks; a separate pending continuation abandoned. These are human-reported observations, not agent-executed tests. The JVM launcher checksum is not JAR revision identity. Exact pre-I210 executable reproduction and introduction revision remain unestablished. [I210 #1492](https://github.com/guillermomolina/protos/issues/1492) grant admission is independent.

## Source and invariant/delta review

- [FUTURES_AND_TASKS.md](https://github.com/guillermomolina/protos/blob/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5/spec/concurrency/FUTURES_AND_TASKS.md): §§24, 26–29 preserve existing Future identity, root-scope ownership, exact continuation and termination. HOST-FUT-1 rules 7/9 exclude ordinary same-Actor dispatch under retained embedding exclusivity. C2 is an explicitly selected REPL-specific delta, not a silent repeal.
- [ACTORS.md](https://github.com/guillermomolina/protos/blob/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5/spec/concurrency/ACTORS.md): §§5, 7, 24A–D, 32 preserve serial segments, weak fairness, cooperative non-preemption, fatal unhandled turn failures, existing termination and direct/service distinction. A direct RootActor does not acquire initialization-suspension permission by lifecycle state alone.
- [PROCESS_IO.md](https://github.com/guillermomolina/protos/blob/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5/spec/io/PROCESS_IO.md) and [MODULES.md](https://github.com/guillermomolina/protos/blob/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5/spec/semantics/MODULES.md): preserve host-granted authority, ordinary module identity and last-successful standard embedding bindings, not an implicit REPL namespace. No grant amplification or Process resurrection.
- [CLI001](https://github.com/guillermomolina/protos/issues/55), [CLI007](https://github.com/guillermomolina/protos/issues/61), [CLI008](https://github.com/guillermomolina/protos/issues/312): persistent REPL distinct from standalone RootTask and bounded diagnostic inspection distinct from print/serialization.
- [PLAT054 ratified record](https://github.com/guillermomolina/protos-project-docs/blob/c672d142ee0bca9989b705d5e1cd81924cbabe05/docs/project/decisions/platform/PLAT054_STANDARD_POLYGLOT_EMBEDDING_CONTRACT.md) and [I086](https://github.com/guillermomolina/protos/issues/840): preserve lazy Process per Context, independent Core and grants, ordinary module identities, read-only binding projection, captured Closure identity, rejection of unsafe concurrent host entry and no universal Task/scheduler/activation cost. No new permission for synchronous callbacks.
- [D227-A1](https://github.com/guillermomolina/protos-project-docs/blob/a429bd2a241cd0eaec25e0c1ae2d3bb93bb2e216/docs/project/decisions/tooling/D227_REPL_TAB_COMPLETION_CANDIDATE_AUTHORITY_AND_LIVE_SESSION_VISIBILITY.md) and [D228-A1](https://github.com/guillermomolina/protos-project-docs/blob/2327f7196d19125d38e031d080ab020831d5e81c/docs/project/decisions/tooling/D228_REPL_RECEIVER_SELECTOR_TAB_COMPLETION_AUTHORITY_AND_DELEGATION.md): preserve precise candidate authorities, bounded read-only observation, actual owner-Actor admission and fail-closed behavior; no observation permit for execution, no snapshots of guest values outside authorized scopes.
- [D297-C1-R1](https://github.com/guillermomolina/protos-project-docs/blob/013939c23bb35df19a0295bd9194c7039a898c8e/docs/project/decisions/tooling/D297_C1_R1_STANDALONE_COOPERATIVE_INTERRUPTION_SELECTED_2026_12_13.md): preserve REPL exclusions.
- I115/PLAT084 hot-path and shared executable ownership remain binding. No extra per-call checks, guest primitive types beyond long/double/boolean, duplicate scheduler, legacy fallback, observation-permit bypass, or invented Java infrastructure. Protos-first.

Concrete source observations at the indexed baseline:

- [ProtosCli.java](https://github.com/guillermomolina/protos/blob/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5/src/main/java/com/guillermomolina/protos/cli/ProtosCli.java): both input paths block on readLine; diagnostic render follows persistent evaluation return.
- [ProtosPolyglotExecutionContext.java](https://github.com/guillermomolina/protos/blob/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5/src/main/java/com/guillermomolina/protos/execution/host/embedding/ProtosPolyglotExecutionContext.java): evaluatePersistent directly calls the parsed target with activation; lifecycle read lock is not Actor exclusivity.
- [ProtosPolyglotProcessContext.java](https://github.com/guillermomolina/protos/blob/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5/src/main/java/com/guillermomolina/protos/execution/host/embedding/ProtosPolyglotProcessContext.java): persistent gate and scheduler observation permit protect completion; admission must encompass actual guest segments after scheduler progress is enabled.
- [ProtosHostEntrySuspension.java](https://github.com/guillermomolina/protos/blob/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5/src/main/java/com/guillermomolina/protos/execution/host/embedding/ProtosHostEntrySuspension.java): awaitReady dispatches ordinary domain work, confirming the HOST-FUT-1 discrepancy in conjunction with the witness.
- [ProtosActorExecutionDomain.java](https://github.com/guillermomolina/protos/blob/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5/src/main/java/com/guillermomolina/protos/runtime/ProtosActorExecutionDomain.java) and [ProtosActorScheduler.java](https://github.com/guillermomolina/protos/blob/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5/src/main/java/com/guillermomolina/protos/runtime/actors/ProtosActorScheduler.java): existing runnable dispatch, targeted completions, wakeup, observation admission and exclusive initialization custody. No blanket authorization for new Java.

## Alternatives and research limits

C0 status quo fails progress; C1 between-unit progress only is useful but incomplete; C2 is selected; C3 generalization to standard embedding reopens HOST-FUT-1 and was not approved; C4 real Task per expression changes structured child ownership; C5 synchronous draining fails independent liveness; C6 exclusive suspension cannot guarantee same-Actor producer progress; C7 wholly guest REPL is an implementation direction without established public evaluation and completion authority.

The presented comparison provisionally favored C1 on cost and C2 for full requirements; its dimensions were not the exact twelve mandatory GITHUB010 dimensions and it did not provide a complete per-cell justification. These scores are not ratification evidence. GraalPy source at [4651ab9b7869bbcdc590ec55a7ada57acc678f8d](https://github.com/oracle/graalpython/tree/4651ab9b7869bbcdc590ec55a7ada57acc678f8d) was inspected: GraalPythonMain.readEvalPrint (unannotated), GilNode.Uncached.acquire/release (Override, TruffleBoundary), acquireGilOrThrow (unannotated, TruffleSafepoint), ThreadModuleBuiltins.startThread(Thread) (TruffleBoundary), PythonLanguage.initializeThread/disposeThread (Override). The larger startThread overload is not itself annotated TruffleBoundary. These mechanisms do not establish equivalent Protos scheduling semantics. The other comparative precedents (GraalJS, TruffleRuby, Espresso, Sulong, SimpleLanguage, Pkl, CPython asyncio, IPython, Node.js, Julia, Lua, Erlang) were identified, but primary-source verification beyond GraalPy was not established in the evaluation. Complete that research and the mandatory scoring before ratification. Whole-document coverage of secondary normative owners and ACTORS was incomplete, not evidence of inaccessible sources. The exact error and stdin custody, close/suspended-entry races, lifecycle and observer/render admission consequences need final review. If any materially new consequence or changed invariant emerges, return it for explicit owner approval.

## Acceptance and release gates

Future implementation must demonstrate independent progress without further input (including I/O reactivation), exact C-prime resume and lost-wakeup exclusion, no duplicate execution or hidden ownership change, coherent mutable result rendering and completion, legitimate REPL error recovery, failed/cancelled Future identity, EOF/quit cancellation and cleanup, suspended-continuation invalidation, no post-terminal execution, PTY and stream JVM/Native behavior, preserved standalone/embedding/initialization and I115/PLAT084 contracts. No sleeps as sole race proof. Exact per-edit method, applicable annotation and equivalent behavior in another Truffle language (prefer GraalPy) must precede any production Java proposal. No production edits or tests authorized here.

Required next step: finish GITHUB010 and GITHUB021 ratification review, explicitly route embedding reconciliation, publish revision-bound final decision record in the language decision role (concurrency semantics are primary), reread authority and coordinate dependent work. Normative specification and implementation remain distinct; no version bump or closure by this evidence alone.

```text
DECISION_APPROVAL_PROVENANCE=PASS_C2_ONLY
DECISION_INVARIANT_CONSISTENCY=PRELIMINARY_REVIEW_FINAL_PENDING
GITHUB010_EXHAUSTIVE_RESEARCH=INCOMPLETE
REQUIRED_DURABLE_RATIFICATION=NOT_YET_SATISFIED
PRODUCT_REVISION=441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5
BUG057_IMPLEMENTATION_AUTHORIZED=NO
HOST_FUT_1_AMENDMENT_AUTHORIZED=NO
PRODUCT_FILES_CHANGED=NO
AGENT_TESTS_EXECUTED=NO
```
