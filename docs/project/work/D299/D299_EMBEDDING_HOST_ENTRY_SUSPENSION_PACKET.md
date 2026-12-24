# D299 — Standard embedding host-entry suspension: decision packet

Durable non-normative decision packet for [D299 #1501](https://github.com/protoslang/protos/issues/1501), prepared 2026-12-24 under GITHUB010/GITHUB021. Discovered during [BUG057 #1496](https://github.com/protoslang/protos/issues/1496) and [D298 #1499](https://github.com/protoslang/protos/issues/1499). Product revision: [`41df7f9f3`](https://github.com/protoslang/protos/commit/41df7f9f36512baba61560accdb99be9ffadd30b), specification 0.1.536. Findings come from source reading; nothing was executed for this packet. The owner reviewed a condensed version with the same candidates, scores and recommendation; per-score reasons were written out for this record.

## 1. Decision

A host calls `Value.execute()` on a Protos Closure, and the Closure waits on a pending Future produced by a Task of the same RootActor:

```protos
(() => 42).future().value()
```

May that Task run while the host entry is suspended?

- **Specification: no.** [FUTURES_AND_TASKS §29, HOST-FUT-1 rules 7 and 9](https://github.com/protoslang/protos/blob/41df7f9f36512baba61560accdb99be9ffadd30b/spec/concurrency/FUTURES_AND_TASKS.md#L441-L464), and ACTORS §24C, exclude every task of the same RootActor.
- **Implementation: yes.** [`awaitEmbeddedEntry`](https://github.com/protoslang/protos/blob/41df7f9f36512baba61560accdb99be9ffadd30b/src/main/java/com/guillermomolina/protos/execution/host/embedding/ProtosHostEntrySuspension.java#L154-L185) calls [`dispatchOne()`](https://github.com/protoslang/protos/blob/41df7f9f36512baba61560accdb99be9ffadd30b/src/main/java/com/guillermomolina/protos/runtime/ProtosActorExecutionDomain.java#L410), which runs any eligible Actor-local work.

## 2. Constraints and history

| Date | Event |
|---|---|
| 2026-10-08 | HOST-FUT-1 approved, with RootActor exclusivity still governing. The [approval record](../../evidence/PLAT054/PLAT054_3E1_HOST_SUSPENSION_AND_AUTHORITY_OWNER_APPROVAL.md) does not discuss a producer Task of the same Actor. |
| 2026-10-08 | The [3E2 implementation record](../../evidence/I086/I086_PLAT054_3E2_SUSPENDIBLE_HOST_ENTRY_FUTURE_PUBLICATION.md) already describes "Actor-local runnable producer progress". |
| 2026-10-25 | D215 (F10-C/F11) adds rule 9, which states the exclusion explicitly. |
| 2026-12-13 | D298-C2-R1 selects cooperative progress, for the persistent CLI REPL only. |

Binding constraints: ACTORS §5 (serial segments, reentrant at explicit suspension points), §6 (reentrancy is visible in the code) and §24D (no preemption); D251-A1 (initialization stays exclusive); D306-A (suspension without guest threads); synchronous foreign callbacks never suspend; no implicit Task; no replay; no cost for entries that do not suspend.

## 3. Findings beyond the Issue

- **F1. Enforcing the rules breaks library code.** These modules return Futures backed by Tasks or `then()` continuations: `std:io/files`, `std:io/commands`, the JSON, CSV and XML adapters, password hashing, and the Array parallel operations. Waiting on one of them inside `execute()` would never finish.
- **F2. It also breaks `parallel(...).value()`.** A [Task in the caller's domain](https://github.com/protoslang/protos/blob/41df7f9f36512baba61560accdb99be9ffadd30b/src/main/java/com/guillermomolina/protos/execution/runtime/concurrency/ProtosParallelRuntime.java#L151) completes the P Future. Without a redesign, exclusion would contradict rule 7 itself, which lets isolated parallel work terminate the observed Future.
- **F3. Dispatching only internal completions is not enough.** Text and buffered I/O drivers [use the ordinary runnable queue](https://github.com/protoslang/protos/blob/41df7f9f36512baba61560accdb99be9ffadd30b/src/main/java/com/guillermomolina/protos/runtime/ProtosActorExecutionDomain.java#L373), and some call guest code. D251's completion-only dispatch does not run them.
- **F4. `Context.eval` differs from `Value.execute`.** [`evaluate`](https://github.com/protoslang/protos/blob/41df7f9f36512baba61560accdb99be9ffadd30b/src/main/java/com/guillermomolina/protos/execution/host/resources/ProtosEmbeddedProcess.java#L381) runs a root Task and therefore waits for its structured children; `execute` does not. This is a separate discrepancy with rule 9.
- **F5. The existing test protects neither outcome.** [`sameRootActorProducerDuringSuspendedHostEntryCharacterization`](https://github.com/protoslang/protos/blob/41df7f9f36512baba61560accdb99be9ffadd30b/src/test/java/com/guillermomolina/protos/execution/compiler/control/ProtosHostEntryFutureSuspensionTest.java#L203) accepts both.

## 4. Prior art

| System | Behavior | Contribution |
|---|---|---|
| [Swift actors, SE-0306](https://github.com/swiftlang/swift-evolution/blob/d0aae69cad105358714847c79c2d4be5f16019fb/proposals/0306-actors.md) | Reentrant at suspension points | Avoids deadlock; state may change across `await` |
| [Orleans](https://learn.microsoft.com/en-us/dotnet/orleans/grains/request-scheduling) | Non-reentrant by default | Call cycles deadlock; needs timeouts and reentrancy options |
| [Erlang `gen_server`](https://erlang.org/pipermail/erlang-questions/2009-May/044039.html) | A server calling itself cannot progress | Exclusive waiting needs explicit failure detection |
| [Kotlin `runBlocking`](https://github.com/Kotlin/kotlinx.coroutines/blob/c4b492a719ab8e944c183cb7f00d8ba494fc2715/kotlinx-coroutines-core/jvm/src/Builders.kt) | The blocked thread processes its event loop | Same shape as C; [nesting can deadlock](https://github.com/Kotlin/kotlinx.coroutines/issues/3982) |
| [Tokio `LocalSet`](https://docs.rs/tokio/latest/tokio/task/struct.LocalSet.html) | Local tasks progress while the set is driven | Same as C, including work left pending afterwards |
| [Python asyncio](https://docs.python.org/3/library/asyncio-eventloop.html) | The loop runs until the Future completes | Forbids nested loops |
| [GraalJS](https://github.com/oracle/graaljs/blob/86e6ac75253305216b40b1b2664443447bd5e1fe/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/runtime/JSAgent.java#L149) | Drains promise jobs at its host boundary | Run-to-completion; not equivalent |

SE-0306, the Kotlin source and issue, and the GraalJS source were read directly. The Orleans, Erlang, Tokio and Python entries rest on search summaries of the linked pages.

## 5. Candidates

- **C — cooperative (selected).** The suspended entry keeps custody against other host entries, and releases execution to eligible work of its own Actor.
- **S — strict.** Change the implementation to match rules 7 and 9. Requires redesigning P completion and the I/O drivers (F2, F3), and still leaves F1 waiting forever.
- **Z — defer.** Keep the contradiction.
- **Eliminated: S plus an `Error` when progress is impossible.** Whether a Future depends on an excluded Task is not decidable in general.
- **Eliminated: run only the producer Task.** Needs transitive dependency tracking and a second scheduling rule.

## 6. Scores (1–5)

Confidence is high, except medium for scalability, portability and future options.

| | C | S | Z | Main reason |
|---|---|---|---|---|
| Correctness / invariants | 5 | 3 | 1 | C matches ACTORS §5; S conflicts with P progress until redesigned; Z leaves a contradiction |
| Protos alignment | 5 | 3 | 2 | C gives `value()` one meaning; S keeps a host-only exception |
| Pay for what you need | 5 | 2 | 4 | C needs no new mechanism; S needs two redesigns |
| Grow as you need | 4 | 3 | 2 | C can add an exclusive entry later; Z builds on forbidden behavior |
| Future options | 4 | 4 | 2 | C and S each leave a defined path; Z leaves none |
| Scalability | 4 | 2 | 4 | S blocks a host thread on common library calls |
| Conceptual simplicity | 5 | 2 | 1 | S needs users to know which Futures are Task-backed |
| Portability | 4 | 4 | 2 | C and S prescribe no mechanism; under Z implementations may diverge |
| Runtime cost | 5 | 4 | 5 | C and Z keep current costs; S adds completion paths |
| Failure / operability | 4 | 1 | 2 | S waits silently until the Context closes |
| Deferral / reversibility | 3 | 4 | 3 | Leaving C would break programs; S can be relaxed later |
| Evidence maturity | 4 | 2 | 3 | C is current behavior; S is untested |
| **Total** | **52** | **34** | **31** | |

The totals do not decide. Silent, permanent waits in ordinary library use disqualify S. S carries an underengineering red flag; C carries none.

## 7. Incremental design

- **Smallest sufficient solution:** specification, tests and guide. No production Java change is expected.
- **Can exclusion be added later?** Yes, as an explicit opt-in entry, without changing the default.
- **Cost of deferring:** each new library module that uses `.future()` depends further on behavior the specification forbids.
- **What we would regret building now:** an exclusive-entry option or dependency tracking, since no current user needs either.

## 8. Stress and counterexamples

- **Buried waits.** D306 rejected nested dispatch because one Task could be buried under another. That does not recur: with guest threads each Task waits on its own thread, and without them a Task that must suspend signals `Error` under D306-A.
- **Long CPU-bound Task.** It delays the entry, as it delays any other segment (ACTORS §24D).
- **Termination while suspended.** Unchanged: the entry never resumes (rule 5).
- **Many Actors or Contexts.** Dispatch stays within one RootActor.
- **Another runtime or scheduler.** The contract names no thread, queue or lock.
- **What would make us regret C:** an embedder that needs state to stay unchanged across `value()`. Escape path: the opt-in exclusive entry.

## 9. Strongest argument against C

RootActor state may change during a `value()` inside a host call, and a host author may not expect it. Returning to S later would break programs. Against that: the implementation has behaved this way since 3E2, and this is already the general rule of ACTORS §5.

## 10. Deferred

- `Context.eval` against `Value.execute` (F4). C does not depend on it.
- Tasks left pending after `execute()` returns. They wait until a later entry dispatches work, as today.
- A nested `eval` made from a synchronous callback. By source reading it might suspend where it must not; whether that is reachable was not established.
