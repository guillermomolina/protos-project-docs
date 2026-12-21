# PLAT086 — Stack-preserving resumable execution (P3)

- Decision: [PLAT086 / #1563](https://github.com/guillermomolina/protos/issues/1563). Successor investigation to the administratively cancelled [D305 / #1562](https://github.com/guillermomolina/protos/issues/1562).
- Selection: **P3 — TruffleRuby-style stack-preserving execution on Truffle virtual threads.**
- Approval: 2026-12-20. The project owner first selected the TruffleRuby model and waived the F0/F1/F2 measurement phases ("decido copiar a truffle ruby ... no hay nada que medir ... es pay as you grow"). After the invariant consequences below were presented, the owner explicitly approved the exact candidate ("sí, apruebo P3"). This is a report of approval in the active interaction, recorded in the [approval comment](https://github.com/guillermomolina/protos/issues/1563#issuecomment-7879938443). It is not a fabricated owner comment.
- Product revision at approval: [a3f3ad97d0d463c06ffb46e1deb11d67e4d13049](https://github.com/guillermomolina/protos/tree/a3f3ad97d0d463c06ffb46e1deb11d67e4d13049); Graal/Truffle 25.6.5.1.
- Implementation: [I217 / #1564](https://github.com/guillermomolina/protos/issues/1564).
- This is a non-normative architecture record. It makes no normative change and claims no performance measurement.

## Selected architecture

- Each started resumable unit runs on its own Truffle thread created with the public `env.newTruffleThreadBuilder(...).virtual(true)` API. The thread is created lazily on first execution. The handoff uses a queue plus `leaveAndEnter` at a `@TruffleBoundary`, following TruffleRuby [ThreadManager.createFiberJavaThread](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/main/java/org/truffleruby/core/thread/ThreadManager.java#L135-L152) and [FiberManager.resumeAndWait](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/main/java/org/truffleruby/core/fiber/FiberManager.java#L296-L320).
- Observing a pending Future parks the logical thread, which keeps its Java stack. It no longer composes a C′ continuation. The suspension-result protocol, continuation composition and yield sites on ordinary operations are removed, so non-suspending code pays no suspension cost. A suspension cost is paid only when a suspension actually happens (pay-as-you-grow).
- One architectural model on JVM and Native Image. There is no dual backend and no C′ fallback engine.

## Rationale and accepted costs

The owner judged it established that the C′ suspension-result protocol penalizes Protos ordinary paths, whereas TruffleRuby's model does not. The owner accepted any per-suspension cost as pay-as-you-grow and waived the matched baseline and attribution phases. The inherited [D305 research packet](https://github.com/guillermomolina/protos/issues/1562#issuecomment-7879331419) remains historical context, not evidence of a selection.

On Graal 25.6.5.1, Native Image with Truffle runtime compilation backs `virtual(true)` threads with platform threads (`ContinuationsFeature` excludes runtime deoptimization; [oracle/graal#7520](https://github.com/oracle/graal/issues/7520)). On Native Image, each suspended execution therefore retains one OS thread until upstream supports continuations together with runtime compilation. On the JVM, suspended executions are unmounted virtual threads. The owner accepted this cost explicitly and treats future upstream support as a strategic assumption, not an existing capability.

## Invariant/delta consistency (GITHUB021)

| Prior platform invariant | Disposition |
|---|---|
| PLAT014: rejection of a thread per resumable unit; C′ capture/release topology | **Superseded** by this decision. |
| PLAT010/011: P bounds all physical carriers, including suspended work | **Replaced**: P bounds the carriers that execute guest code at the same time. Parked executions do not count against P. A P permit is released on park and re-acquired on resume, which preserves nested progress at all-carriers-occupied, including width one. |
| PLAT019/030 continuation and lifecycle ownership | Ownership is carried by the logical thread. Release semantics are retained: cancelled Task vs taskless/host/REPL, and committed release only during TERMINATING. |
| PLAT035 one standard DSL backend; PLAT084 shared roots and primitive/boxing shape; I115 internal messages; PLAT070 independent unwind | Retained unchanged. |

All normative semantics are unchanged, so no D gate applies. The following remain binding:

- arbitrary-depth pending Future observation through ordinary calls;
- no async/await and no new callable category;
- no hidden Task/thread identity;
- exactly-once effects, Error/NLR identity and handler precedence;
- cancellation, and cleanup that suspends again;
- Actor serialization and isolation, FIFO/backpressure, and no hidden guest preemption;
- the D204/I107, D251, HOST-FUT-1 and D298 host/init/REPL/foreign/I/O rules.

Every production Java change still requires a verified equivalent method, annotation and behavior in TruffleRuby, GraalJS Bytecode DSL or GraalPy.

## Amendment A1 — platform Task threads (2026-12-20)

- Approval: the project owner explicitly approved this amendment in the active interaction ("sí, apruebo virtual(false), publica la enmienda") after the evidence below was presented.
- Change: Task threads are created with `virtual(false)`, so they are platform Truffle threads on both the JVM and Native Image. This replaces the `virtual(true)` choice above. Everything else in the selected architecture and the invariant/delta table is unchanged.
- Evidence: during I217-B1 focal validation, all 9 tests of `ProtosTerminationCleanupCloseTest` failed on HotSpot with `UnsupportedOperationException: OptimizedFrameInstance#getFrame(READ_WRITE|MATERIALIZE) is not yet supported on virtual threads on HotSpot`. The failing access is Protos' caller-frame materialization in `ProtosReadCallerFrameNode`, reached while compact activations are materialized for builtins.
- Precedent: TruffleRuby uses the same kind of access in [ReadCallerVariablesNode](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/main/java/org/truffleruby/language/arguments/ReadCallerVariablesNode.java#L46-L48) (`FrameAccess.MATERIALIZE` fallback), and its fibers use platform threads by default ([`virtual-thread-fibers=false`](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/options.yml#L108)).
- Accepted cost: each suspended execution retains one platform thread on the JVM as well as on Native Image. P still bounds the threads that execute guest code at the same time.
- Re-evaluation trigger: when Truffle supports write/materialize frame access on virtual threads (and, for Native Image, continuations together with runtime compilation), switching back to `virtual(true)` is a one-line change, subject to the same gates.

## Delta D306-A — suspension without guest threads (2026-12-20)

- [D306-A](../language/D306_A_SUSPENSION_WITHOUT_GUEST_THREADS_RATIFIED_2026_12_20.md) narrows the binding "arbitrary-depth pending Future observation through ordinary calls" in one case. In a Process whose host does not permit guest thread creation, an actual suspension outside a host-initiated entry signals a fresh `Error` and does not wait. This is a normative change approved by the owner through D306, not a change to this platform architecture.
- Contexts of the standalone host now permit thread creation, so their Tasks use the Task threads selected here (owner-approved prerequisite P0, delivered as I217-B4).
- The single-model rule is unchanged: C′ remains only until I217-C removes it.

## Scope note — internal waits of runtime I/O drivers (2026-12-20)

- Owner decision during I217-C2: the five runtime-owned I/O drivers (TextReader, TextWriter, BufferedReader, BufferedWriter flush and lifecycle release) become re-entrant step functions driven by callbacks on their lower Futures. They keep no Bytecode DSL `Yield` and no continuation. The owner first chose to keep `Yield` ("mantenemos yield"), then switched after a comparison was presented ("sí, opción 2, empieza por el TextReader").
- Rationale: one suspension model. Guest code waits on its own thread, and runtime drivers are callback state machines, as in libuv, Go's netpoller, Tokio and .NET I/O. `enableYield` on the single shared root class can then be disabled after I217-C3. A driver whose source is native needs no Task thread, so an I/O wait costs a Future registration rather than a platform thread.
- Unchanged: guest code invoked by a driver waits on a thread where guest threads are permitted, and signals the D306-A `Error` where they are not.
- Rejected alternative: keeping `Yield` for the drivers' internal waits. It costs less to implement, but it keeps two mechanisms, keeps continuation support on every guest root and keeps one platform thread per waiting I/O execution.
- Delivery: TextReader (I217-C2a), then TextWriter, BufferedReader and the BufferedWriter flush (I217-C2b).
- Exception, owner decision during I217-C2 ("deja el release con yield"): the lifecycle-release driver keeps its Bytecode DSL `Yield`. Its PLAT070 transfer cleanup runs mandatory finalizers inside a Bytecode `TryFinally` while an escaping control transfer is in flight, and a finalizer may wait there. Making that a re-entrant step would mean catching and storing a `ControlFlowException` in Java and rethrowing it on a later dispatch. No verified precedent exists in GraalJS, TruffleRuby or GraalPy (src/AGENTS.md rule 1), and it would bypass Bytecode DSL `TryFinally` (rule 5). The precedent for waiting inside a `finally` is Bytecode DSL `Yield`, as GraalPy and GraalJS do for generators and async functions. Whether `enableYield` can be disabled is therefore decided in I217-C3, once the remaining uses are known.

## Outcome note — remaining `Yield` after I217-C3 (2026-12-20)

- Implementation record, not a new owner decision. I217-C3 removed C′ from every shared root ([PR #1566](https://github.com/guillermomolina/protos/pull/1566), PROTOS_REVISION `05e0b4b3d4b20953c9d76ba04784c09a71351a49`). Ordinary calls compose no continuation, and `ProtosTailCallContinuation` and `ProtosNativeSuspension` are removed.
- On its own Task thread, the lifecycle-release driver now waits in place for its lower Future, like the four step drivers.
- Its Bytecode DSL `Yield` remains only for a release in a Process without guest threads. There no thread may keep the stack, a release must complete, and blocking the domain owner could deadlock on the lower Future. This is the only remaining use, so `enableYield` stays enabled. Disabling it requires a new design decision: either another wait mechanism for thread-less releases, or a verified precedent for resuming a `finally` with a pending transfer outside Bytecode.
- Evidence: [I217 / PLAT086-P3 publication and validation](../../evidence/I217/I217_PLAT086_P3_PUBLICATION_AND_VALIDATION_2026_12_20.md).
