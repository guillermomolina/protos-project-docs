# D306 — Suspension where no stack-preserving thread exists: decision packet

Durable non-normative decision packet for [D306 #1565](https://github.com/guillermomolina/protos/issues/1565), prepared 2026-12-20 under GITHUB010/GITHUB021. Discovered during [I217 #1564](https://github.com/guillermomolina/protos/issues/1564), the implementation of [PLAT086 #1563](https://github.com/guillermomolina/protos/issues/1563). Product revision investigated: branch `i217-task-threads` at `87415bccb`.

## 1. Decision

The question is what a pending `Future.value()`, or any other explicit suspension point, does in a Protos Process whose host cannot give the waiting execution its own stack-preserving thread. Today C′ continuations handle this case. PLAT086 selects one model with no C′ fallback, so I217-C cannot remove C′ until the case is decided.

## Corrections to the Issue framing

- **F1.** The largest case was the standalone host, not third-party embedding. `ProtosPolyglotExecutionContext.open` built every CLI, REPL, service, Test Tool, LSP and discovery Context without `allowCreateThread`, and only `ProtosEmbeddedProcess` provided Task threads. The owner approved giving the standalone host thread capacity as an implementation step (P0, delivered as I217-B4). After it, D306 concerns only third-party embeddings that deny guest thread creation.
- **F2.** The `OWNED` bootstrap placement and the explicitly supplied scheduler appear only on unhosted test paths. Every production Process is bound to an execution host. Confidence: medium-high.
- **F3.** Five runtime-owned I/O drivers run guest code and wait: `ProtosTextReaderCPrimeExecution`, `ProtosTextWriterCPrimeExecution`, `ProtosBufferedByteReaderCPrimeExecution`, `ProtosBufferedByteWriterCPrimeExecution` and `ProtosIoReleaseCPrimeExecution`. According to their documentation, each wait sits at the driver's own root after the guest send returned, with no guest frames below it. These waits therefore need no preserved stack. Only a guest `read`/`write` that calls `value()` internally does. Confidence: medium, from class documentation.

## 2. Constraints

- **PROCESS_IO §22:** no hidden threads that execute guest code where guest thread creation is not permitted.
- **FUTURES_AND_TASKS §29:** suspension does not require blocking an OS thread; lost wakeups are excluded.
- **HOST-FUT-1 rules 7 and 9, and D251 rule 6:** no progress is promised when an entry or initialization waits on a same-Actor task that it excludes.
- **Synchronous foreign callbacks:** an actual suspension signals a fresh `Error` before it commits. This is the closest precedent.
- **ACTORS §5:** a suspended task lets the Actor run other work.
- **ACTORS §7:** weak fairness.
- **ACTORS §8 and DISTRIBUTED_RUNTIME §43:** missing capacity never fails `spawn`.
- **PLAT086:** one model, no dual backend.
- **PLAT084:** roots are shared across Contexts.

## 3. Prior art

| System | Behavior | What it contributes |
|---|---|---|
| TruffleRuby (pinned `9c129173`) | `SINGLE_THREADED = !env.isCreateThreadAllowed() \|\| …`. `Thread.new` raises `SecurityError`. Fibers always need a Truffle thread. Truffle 25.6.5.1 refuses with "Creating threads is not allowed." | The model PLAT086 copies does not provide the capability at all. |
| GraalJS / GraalPy | Stackless async and generators; threads need permission (low confidence). | The cost of the stackless alternative sits in every frame. |
| JavaScript `Atomics.wait` | Throws on the browser main thread. | Refuses a wait that would deadlock the only thread. |
| Lua | "attempt to yield across a C-call boundary" | Refuses a suspension whose stack cannot be kept. |
| Python asyncio | Nested `run_until_complete` raises "This event loop is already running". | Nested dispatch rejected by design. |
| .NET `SynchronizationContext`, Kotlin `runBlocking` | Documented deadlock anti-patterns. | The failure mode of nested or blocking dispatch. |
| Go / BEAM | The runtime owns growable stacks. | The C′ ownership model, dropped by PLAT086. |
| Pkl | No suspension. | Not comparable. |

## 4. Candidates

- **A — Error at the actual suspension (selected).** Same shape as the foreign-callback rule. Host-initiated entries keep waiting on the host thread.
- **B — Keep C′ only where no thread may exist.** Eliminated. PLAT086 forbids a dual backend, every program pays the cost through shared roots, and per-Context roots would break PLAT084.
- **C1 — Unspecified nested in-place dispatch.** Eliminated. Counterexample: T1 waits on I/O, nested dispatch runs T2, which waits on T1's Future. The I/O completes, but T1 is buried under T2 forever. This violates ACTORS §5 and §7 and depends on timing.
- **C2 — Nested dispatch specified as a capacity limit.** Requires a platform-dependent exception to §5 and §7, and failures show up as hangs instead of errors.
- **D — `future()` and `then()` signal `Error` without threads.** Fails before the invariant is violated and refuses Tasks that never suspend.
- **Z — Defer.** Every program keeps paying the C′ cost.

## 5. Scores (1–5)

| | A | C2 | D | Z | B | C1 |
|---|---|---|---|---|---|---|
| Correctness / invariants | 4 | 2 | 4 | 5 | 5 | 1 |
| Protos alignment | 4 | 2 | 2 | 2 | 2 | 1 |
| Pay for what you need | 5 | 5 | 3 | 1 | 1 | 5 |
| Grow as you need | 4 | 3 | 3 | 3 | 2 | 2 |
| Future options | 4 | 3 | 3 | 3 | 2 | 2 |
| Scalability | 4 | 2 | 4 | 4 | 4 | 1 |
| Conceptual simplicity | 4 | 2 | 4 | 1 | 1 | 3 |
| Portability | 3 | 2 | 3 | 4 | 3 | 2 |
| Runtime cost | 5 | 5 | 5 | 1 | 1 | 5 |
| Failure / operability | 4 | 2 | 4 | 4 | 4 | 1 |
| Deferral / reversibility | 4 | 3 | 3 | 5 | 3 | 3 |
| Evidence maturity | 4 | 3 | 3 | 5 | 5 | 3 |

Red flags: Z and B fail pay-for-what-you-need (overengineering). A loses a capability that worked before in embeddings without threads (mild underengineering). F3 reduces that loss to guest code that suspends inside nested calls.

## 6. Incremental design and stress

- **Smallest sufficient solution:** P0 plus A.
- **Later capability:** a host-provided stack capacity, or Truffle continuations without threads, would turn the Error into success without breaking any program written under A.
- **What would make us regret A:** an important embedder that needs suspending Tasks under a sandbox that denies threads. The escape path is a D or PLAT amendment that adds host-provided capacity, with the model unchanged.

## 7. Strongest argument against A

A adds a semantic branch that depends on the host's thread policy, and it removes something that works today. In particular, HOST-NET-2 deliberately allowed Network without threads.

## Issues found outside D306 (not resolved here)

1. The embedded host-entry wait dispatches RootActor work through `domain.dispatchOne()` while it keeps RootActor exclusivity, apparently against HOST-FUT-1 rule 9.
2. In a Context without thread creation, `Actor.spawn` terminates the new Actor after the creation cutover. §43 requires it to stay `INITIALIZING`.
3. `ProtosParallelRuntime` creates raw P carrier threads independently of the Context's thread policy.
