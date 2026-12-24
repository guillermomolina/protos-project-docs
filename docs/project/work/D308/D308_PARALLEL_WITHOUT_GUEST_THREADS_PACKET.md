# D308 — `Closure.parallel` without guest thread creation: decision packet

Durable non-normative decision packet for [D308 #1645](https://github.com/protoslang/protos/issues/1645), prepared 2026-12-24 under GITHUB010/GITHUB021. Discovered during [BUG063 #1642](https://github.com/protoslang/protos/issues/1642). Product revision investigated: [`695e1a288`](https://github.com/protoslang/protos/commit/695e1a288cb4d5b770772bef4ca34bb248bcbc16). Findings about Protos code come from source reading unless stated otherwise.

## 1. Decision

The question is what `Closure.parallel(...)` does in a Process whose host does not permit guest thread creation, the `Context.newBuilder()` default. At the investigated revision the job is admitted and its Future then fails with a generic `Error`, as reproduced by the maintainer on 2026-12-24.

## 2. Constraints

- **PROCESS_IO §22:** no hidden thread may execute guest code.
- **PARALLEL_EXECUTION §71.7 and §71.7A:** admitted P work progresses, including nested work, and may execute inline.
- **PARALLEL_EXECUTION §71.12:** running inline or on another carrier does not change the result.
- **PARALLEL_EXECUTION §71.13:** `NonParallelValue` is signaled before a Future exists.
- **FUTURES_AND_TASKS §29, D306-A:** an actual suspension outside a host-initiated entry signals `Error`.
- **`src/AGENTS.md`:** every production Java mechanism needs a Truffle precedent.

## 3. Corrections to the Issue framing

- **F1. Caller-thread execution is two candidates.** The Issue described only deferred execution. There, a nested `parallel(x).value()` observes a pending Future and signals `Error`. If the job runs inside the call instead, the Future is already terminal and observing it does not suspend.
- **F2. A partial Truffle precedent exists.** TruffleRuby derives [`SINGLE_THREADED` from `!env.isCreateThreadAllowed()`](https://github.com/truffleruby/truffleruby/blob/3fd2a83eed9932bbf8a187950c7160260f754016/src/options.yml#L89). In that mode, [`processOnMainThread()`](https://github.com/truffleruby/truffleruby/blob/3fd2a83eed9932bbf8a187950c7160260f754016/src/main/java/org/truffleruby/core/ReferenceProcessingService.java#L84-L103) runs finalizers on the current thread, including user callables. It covers finalizers, not work submitted by the user.
- **F3. A library cannot write a faithful sequential fallback.** An ordinary call keeps the Closure's captures and does not isolate its arguments (§71.2, §71.14).

## 4. Prior art

| System | Behavior without threads | Supports |
|---|---|---|
| TruffleRuby `Thread` and `Fiber` | Raise `SecurityError` | A |
| TruffleRuby finalizers | Run on the current thread | B |
| GraalJS workers, GraalPy threads | Always try to create a thread | A |
| Espresso | Disables multithreading | A |
| [.NET `Parallel`](https://github.com/dotnet/runtime/blob/8259517f7e74a75c7d175cabe0e2fb3ef485fb1f/src/libraries/System.Threading.Tasks.Parallel/src/System/Threading/Tasks/TaskReplicator.cs#L133-L144) | Runs the action directly | B2 |
| [Rayon](https://github.com/rayon-rs/rayon/blob/599425d4a4c64714632817f48496dbc53f656a90/rayon-core/src/lib.rs#L22-L37) | `join` runs sequentially; `spawn` may never run | B2, against B1 |
| Java `ForkJoinPool`, common parallelism 0 | Guarantees only tasks joined by their callers | Against B1 |
| [Cilk](https://cilk.mit.edu/programming/) | The spawned child runs first on the same worker | B2 |
| [C++ `std::async`](https://timsong-cpp.github.io/cppwp/futures.async) | `launch::async` fails; the combined policy may defer | A, B1 |
| Flutter `compute` on the web | Runs on the same thread after yielding once | B1 |
| Dart `Isolate.spawn` on the web, Pyodide threads | Unsupported | A |
| Pkl | No use of the thread policy found | Not comparable |

APIs that promise a thread or an identity fail. APIs that promise a computation that may be parallel usually run it on the caller. §71.7 places `Closure.parallel` in the second group.

## 5. Candidates

- **A — synchronous `Error`, no Future.** Explicit, but needs an exception to §71.7. Every program that uses P must handle two host kinds.
- **B1 — run later on the caller's thread.** Fits §71.7 at the top level. Nested `parallel(...).value()` signals `Error`, and the outcome depends on dispatch order.
- **B2 — run inside the call and return a terminal Future (selected).** Nested work progresses with no exception to §71.7 or D306-A.
- **C — admit the job and fail the Future.** Today's behavior and the result of deferring. Contradicts §71.7A.
- **Eliminated: A plus a capability query.** Adds public API and does not solve F3.
- **Eliminated: require guest threads for every Process.** Breaks embeddings that never use P.

## 6. Scores (1–5)

Confidence is high except for evidence maturity, which is medium.

| | A | B1 | B2 | C | Main reason |
|---|---|---|---|---|---|
| Correctness / invariants | 3 | 2 | 5 | 1 | C breaks §71.7A; B1 fails nested work |
| Protos alignment | 3 | 2 | 5 | 1 | B2 adds no visible special case |
| Pay for what you need | 5 | 3 | 4 | 4 | A is minimal; B2 reuses the P domain |
| Grow as you need | 4 | 3 | 4 | 2 | A can later become B2 |
| Future options | 4 | 3 | 4 | 2 | B2 fixes a terminal Future on return |
| Scalability | 3 | 2 | 3 | 1 | B2 uses one core and the host stack |
| Conceptual simplicity | 4 | 2 | 5 | 2 | B1 depends on dispatch order |
| Portability | 3 | 3 | 5 | 2 | B2 runs the same program on both hosts |
| Runtime cost | 5 | 3 | 4 | 3 | B2 needs no queue or thread |
| Failure / operability | 5 | 2 | 3 | 2 | A is explicit; B2 can block the host |
| Deferral / reversibility | 4 | 3 | 3 | 2 | Moving from B2 to A would break programs |
| Evidence maturity | 5 | 3 | 4 | 1 | The Truffle precedent for B2 is partial |

## 7. Incremental design and stress

- **Smallest sufficient solution:** A is the smallest in code. B2 is the smallest that satisfies §71.7 without an exception.
- **Cost of deferral:** C stays in place and contradicts the specification. Embeddings that permit threads are not blocked.
- **Cost of changing later:** A to B2 changes normative text and one runtime branch. B2 to A also breaks programs that rely on it.
- **Avoided complexity:** a cooperative scheduler for a single thread.
- **What would make us regret B2:** single-threaded hosts that need bounded latency. They can permit threads, or a later decision can add explicit resource control.
- **`std:collections/array`:** under A and C every operation on non-empty input fails. Under B2, `parallelMap`, `parallelFilter`, `parallelFindIndex` and `parallelSort` are expected to work. `parallelReduce` is expected to fail from three elements, because it waits on another pending Task (D306-A).

## 8. Strongest argument against B2

`parallel(...)` becomes a blocking call. A computation that never terminates hangs its caller before the caller holds the Future, and speculative work cannot be cancelled early. An embedder may prefer A's explicit failure to a frozen interface. Deep nesting also consumes host stack.

Without another thread, the same computation would occupy the host as soon as anything waited for its result, so B2 was still recommended.
