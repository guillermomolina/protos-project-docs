# D311 — Tasks started by an embedding host entry: decision packet

Durable non-normative decision packet for [D311 #1664](https://github.com/protoslang/protos/issues/1664), prepared 2026-12-24 under GITHUB010/GITHUB021. **The owner approved A + P on 2026-12-24**; see the [ratification record](../../decisions/language/D311_A_P_HOST_ENTRY_LEFTOVER_TASKS_RATIFIED_2026_12_24.md). The rest of this packet is kept as presented for that decision. Source revision: [`da0b27dd5`](https://github.com/protoslang/protos/commit/da0b27dd5fcf1f54041c48bbb65d8affd722e1a0). The owner ran two temporary probes against the 0.4.354-SNAPSHOT JAR, built shortly before that revision, on the JVM only.

## 1. Decision

Work is started and not awaited:

```protos
(() => { slowWork() }).future()
```

1. Does `Context.eval` return without waiting for it, as `Value.execute` does?
2. After a host entry returns, when does the remaining work run?

## 2. Constraints and history

- [ACTORS §24C](https://github.com/protoslang/protos/blob/da0b27dd5fcf1f54041c48bbb65d8affd722e1a0/spec/concurrency/ACTORS.md#L1071): a synchronous host-initiated entry that executes ordinary code in the RootActor does not become a Task.
- [FUTURES_AND_TASKS §29, HOST-FUT-1](https://github.com/protoslang/protos/blob/da0b27dd5fcf1f54041c48bbb65d8affd722e1a0/spec/concurrency/FUTURES_AND_TASKS.md#L406): defines a host-initiated entry as a synchronous invocation of Protos code by the host. By rule 9, its Tasks belong to the root asynchronous scope and returning does not wait for them. By rule 5, a suspended entry never resumes after termination.
- [MODULES](https://github.com/protoslang/protos/blob/da0b27dd5fcf1f54041c48bbb65d8affd722e1a0/spec/semantics/MODULES.md#L695): later evaluations are additional direct entries. The first one initializes the initial module.
- [PLAT054](../../decisions/platform/PLAT054_STANDARD_POLYGLOT_EMBEDDING_CONTRACT.md), invariant 8: no universal Task or RootTask. Unsafe concurrent entries are rejected, not queued.
- [D298-C2-R1](../../decisions/language/D298_C2_R1_PERSISTENT_REPL_ROOT_ACTOR_PROGRESS_AND_INPUT_AUTHORITY.md): REPL inputs create no Task, and leftover work progresses between inputs. It deliberately excludes standard embedding.
- [D299-C](../../decisions/language/D299_C_COOPERATIVE_HOST_ENTRY_SUSPENSION_RATIFIED_2026_12_24.md): a suspended entry lets other RootActor work run. It deferred both D311 questions.
- D306-A and PROCESS_IO: no hidden thread runs guest code when guest threads are not permitted.

**How far the text already answers question 1.** Read literally, these rules cover `eval`, so the runtime departs from them. The approval of HOST-FUT-1 named only `Value.execute()`, however, and `eval` already used a root Task then. The owner should therefore decide explicitly.

**Question 2.** Weak fairness applies only if execution returns to a scheduling point. No rule says whether an idle embedded Process has one.

## 3. Evidence

Rows marked * gave the same result with and without guest threads. The others ran only with them.

| Case | Observed |
|---|---|
| `eval` starts a Task and does not wait * | The Task had finished when `eval` returned |
| `execute` does the same * | The Task had not run, nor after 300 ms idle |
| A later `eval` that waits for nothing * | The Task still had not run |
| A later `execute` that waits for an unrelated Future * | The Task ran during that wait |
| A child of `eval` fails * | `eval` returned normally; the Process stayed usable |
| `eval` starts Tasks that never end | `eval` did not return within 4 s |
| `eval` fails with a suspended child | The child's `ensure` cleanup ran before the Error reached the host |
| `execute` fails with a suspended leftover Task | No cleanup output before `close`. None after it either, but output may be refused once termination begins, so this does not show whether cleanup ran |

- **F1. The Issue was imprecise.** An `eval` advances leftover work only if it waits: [`dispatchUntilTerminal`](https://github.com/protoslang/protos/blob/da0b27dd5fcf1f54041c48bbb65d8affd722e1a0/src/main/java/com/guillermomolina/protos/runtime/ProtosActorExecutionDomain.java#L535) returns at once when the root Task is already terminal.
- **F2. I/O completions wait too.** By source reading, they are queued in the RootActor domain, so a leftover I/O Future also becomes terminal only when an entry dispatches.
- **F3. Defect: `Context.close(true)` cannot stop an `eval` that waits for its children.** It had not returned after 4 s. The stack shows `dispatchUntilTerminal` in a plain `Object.wait()`. The equivalent `execute` wait uses a Truffle-interruptible wait, and its `close(true)` returned.
- **F4. Defect: an ordinary `Context.close()` can hang.** This happened when a leftover Task's cleanup closed a TCP listener. [`finalizeForContextClose`](https://github.com/protoslang/protos/blob/da0b27dd5fcf1f54041c48bbb65d8affd722e1a0/src/main/java/com/guillermomolina/protos/execution/host/resources/ProtosEmbeddedProcess.java#L713) dispatches until idle and then waits for termination, so nothing remains to dispatch the later close completion. The stack confirms the wait; the missing dispatch is inferred from source.
- **F5. A nested `eval` made from a synchronous callback** runs a root Task that may wait on the host thread. By source reading, `execute` marks that case as non-suspending and `eval` does not. Not reproduced.

F3 and F4 are defects under every candidate and need their own bug work. Candidate A stops embedding `eval` from reaching F3; it does not fix F4.

## 4. Prior art

| System | Work left when the host call returns | Contribution |
|---|---|---|
| [Tokio, current-thread](https://github.com/tokio-rs/tokio/blob/master/tokio/src/runtime/runtime.rs) | Suspended until the next `block_on` | Exact precedent for P, as a documented contract |
| [Tokio, multi-thread](https://tokio.rs/tokio/topics/bridging) | Keeps running on workers | R; recommended when background progress is required |
| [Python asyncio](https://docs.python.org/3/library/asyncio-eventloop.html) | The loop runs only inside `run_until_complete` or `run_forever`; `asyncio.run` cancels what remains | P, plus a cancel-on-return variant |
| [Kotlin `runBlocking`](https://github.com/Kotlin/kotlinx.coroutines/blob/master/kotlinx-coroutines-core/concurrent/src/Builders.concurrent.kt) | None: it waits for every child | B |
| [GraalJS](https://github.com/oracle/graaljs/blob/master/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/lang/JavaScriptLanguage.java) | Promise jobs are drained at the outermost boundary | S; `eval` and function execution share one boundary |
| [V8](https://github.com/v8/v8/blob/main/include/v8-microtask.h) | Policy: automatic, scoped or explicit | S and Q are separate, selectable policies |
| [QuickJS](https://github.com/bellard/quickjs/blob/master/quickjs.h) | The host calls `JS_ExecutePendingJob` | Q |
| [GraalPy](https://github.com/oracle/graalpython/blob/master/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/runtime/PythonContext.java) | Python threads take turns through the GIL; closing joins or stops them | R needs threads and an execution lock |
| [TruffleRuby](https://github.com/oracle/truffleruby/blob/master/src/main/java/org/truffleruby/core/thread/ThreadManager.java) | Ruby threads are independent; closing kills and joins them | R; leftover work does not survive `close` |

Sources were read directly except the Tokio guide and the Python page's rendered form (its source text was read). SimpleLanguage and Pkl have no comparable leftover guest work. Espresso and Sulong were not surveyed: they inherit platform threads, already represented by GraalPy and TruffleRuby.

JavaScript jobs are short reactions, while a Protos Task may be a long computation, so draining them on return is not equivalent.

## 5. Candidates

Question 1:

- **A.** `eval` is a host entry like any other: no root Task, and its Tasks join the root asynchronous scope.
- **B.** `eval` is specified as a root Task, as today.

Question 2:

- **P.** Leftover work runs only while a host entry is suspended. A host gets a result with an entry that calls `value()`, including on `Future.all(...)`.
- **S.** Before an outermost entry returns, it runs everything already runnable.
- **Q.** New host operation that runs pending work.
- **R.** The Process runs it on its own thread between entries.

**Eliminated:**

- *Every entry waits, including `execute`:* contradicts rule 9 and PLAT054, and any endless Task would block every call.
- *Cancel leftovers on return:* breaks a Future returned to the host.
- *Only the first `eval` waits:* an identity-based exception.
- *B with S, Q or R:* these differ from B + P only in work left by `execute`, and keep two rules for question 1.

**Z** is deferral: keep the behavior and the unclear text.

## 6. Scores (1–5)

Confidence is medium for scalability, future options and evidence; high elsewhere.

| | A+P | B+P | A+S | A+Q | A+R | Z |
|---|---|---|---|---|---|---|
| Correctness / invariants | 5 matches §24C, rule 9 | 2 reopens three rules | 3 adds a yield rule 9 excludes | 5 as A+P | 2 collides with entry rejection | 1 contradiction stays |
| Protos alignment | 5 one rule | 2 two kinds of entry | 3 implicit execution on return | 4 extra institution | 2 depends on thread policy | 1 undefined |
| Pay for what you need | 5 removes a Task per `eval` | 3 a Task per `eval` | 3 check and drain per entry | 3 unused API | 1 thread and coordination | 3 as today |
| Grow as you need | 5 Q can be added | 3 new paths on a second model | 3 timing hard to retract | 4 can extend | 2 hard to retract | 2 no base |
| Future options | 4 Q stays open | 3 programs rely on waiting | 3 fixes return timing | 4 open | 2 fixes a concurrency model | 2 none defined |
| Scalability | 4 no endless `eval` | 2 a service loop blocks `eval` | 2 a busy queue may never empty | 4 host chooses | 3 progress, with contention | 2 as B |
| Conceptual simplicity | 5 single rule | 3 two rules | 3 ready work runs, I/O does not | 4 one more concept | 2 state changes between calls | 1 must be discovered |
| Portability | 5 no mechanism | 4 needs a root Task | 4 needs a drain point | 4 needs host API | 2 needs guest threads | 2 may diverge |
| Runtime cost | 5 lowest | 3 Task per `eval` | 3 drain | 5 only when used | 2 thread | 3 as B |
| Failure / operability | 3 forgotten work is silent | 3 work completes, but `eval` can hang | 3 fewer lost Tasks, unbounded return | 3 as A+P | 2 timing-dependent rejection | 1 both problems |
| Deferral / reversibility | 3 `eval` callers must adapt | 4 no migration | 2 changes both entries | 3 as A+P | 1 changes everything | 2 dependence grows |
| Evidence maturity | 4 `execute` and the REPL already work so | 4 current behavior | 3 GraalJS, different jobs | 3 QuickJS | 2 needs new design here | 2 none |
| **Total** | **53** | **36** | **35** | **46** | **23** | **22** |

Totals do not decide. A+R carries an overengineering flag, and so does A+Q, whose capability can be added later without changing the model.

## 7. Recommendation: A + P

Proposed contract:

1. Every standard embedding evaluation, including the first, is a host-initiated entry under HOST-FUT-1. It creates no Task.
2. Returning from a host entry neither waits for nor cancels the work it started.
3. Between host entries no guest work of the RootActor runs. Eligible work, including I/O completions, advances while an entry is suspended. A Future may therefore stay pending indefinitely.
4. Failure and termination keep their existing rules, including required cancellation cleanup when the Process terminates.

Program files, `-e`, the CLI REPL, service sessions and spawned Actors do not change.

### Observable changes

- `eval` returns without waiting for unobserved Tasks.
- If the `eval` fails, cleanup of its pending Tasks is no longer guaranteed before the Error reaches the host.
- If the Process terminates while `eval` is suspended, the evaluation never resumes, so its own `ensure` blocks do not run (rule 5). Today its root Task is cancelled and unwinds. This is from source reading.
- A nested `eval` in a synchronous callback can no longer suspend (F5).

### Invariant check

| Invariant | Result |
|---|---|
| HOST-FUT-1 rules 1–9, D299-C | Preserved and applied to `eval` |
| PLAT054: no universal Task; concurrent entries rejected | Preserved |
| D306-A: no hidden guest threads | Preserved |
| D298-C2-R1, D297-C1-R1, D251-A1 | Unchanged |
| ACTORS §7 weak fairness | Preserved; states when an embedded RootActor has a scheduling point |

## 8. Incremental design

- **Smallest sufficient solution:** clarify FUTURES_AND_TASKS §29, MODULES and PROCESS_IO; make `eval` use the entry `execute` already uses; update tests and guides. No new class, thread, queue or API is expected.
- **Can more be added later?** Q is additive. S or R would change when code runs and would need a new decision.
- **Cost of deferring:** more callers come to rely on `eval` waiting.
- **What we would regret building now:** a drain operation or background thread with no current user.
- **Implementation precedent to verify:** GraalJS uses the same `interopBoundaryEnter` / `interopBoundaryExit` pair for both entries. It drains jobs on exit, which A+P would not. The exact method and behavior correspondence remains a gate for the implementation change.

## 9. Stress and counterexamples

- **Endless server loop started by `eval`:** returns, but progresses only during entries. An autonomous service belongs in `ProtosRootActorServiceSession` or in a spawned Actor.
- **Many leftover Tasks:** they accumulate until an entry waits or the Context closes.
- **Long CPU-bound leftover:** it delays the next entry that waits, as ACTORS §24D already allows.
- **Many Contexts or another runtime:** independent; no thread or lock is prescribed.
- **What would make us regret it:** hosts that need background progress inside an ordinary `Context`. Escape path: Q, or the service session.

## 10. Strongest argument against A + P

Today `eval` completes work the program forgot to await. After the change, that work may never run and is cancelled at `close`, without a diagnostic. The same source run as a program file would still complete it. Against that: `execute` already behaves this way, the futures guide says returning a Future never waits, and calling `value()` states the intent.

If completing forgotten work matters more than a single rule, B + P is the alternative. It requires reopening ACTORS §24C, HOST-FUT-1 rule 9 and PLAT054 invariant 8 for `eval`.

## 11. Deferred

- F3 and F4, as defects.
- A host operation to run pending work (Q). Safe to defer because it is additive.
- A diagnostic for Tasks cancelled at `close` before they started.
- How many existing tests or embedders rely on `eval` waiting. Not measured; the implementation's full validation would show it for the repository.
