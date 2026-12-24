# D312 — Program-selected exit status: decision packet

Durable non-normative decision packet for [D312 #1673](https://github.com/protoslang/protos/issues/1673), prepared 2026-12-24 under GITHUB010/GITHUB021. **The owner approved candidate B on 2026-12-24**; see the [ratification record](../../decisions/language/D312_B_PROGRAM_SELECTED_EXIT_STATUS_RATIFIED_2026_12_24.md) for the exact contract. The packet was presented in the active interaction in Spanish; this is its English record.

Source revision: [`0eec12f03`](https://github.com/protoslang/protos/commit/0eec12f0355c042f9e41501452efc30e04ae91d7). Statements about the runtime come from reading source. No build, test or Protos program was run.

## 1. Decision

How does a standalone program finish with a status that it chooses, after its output is written and its owned cleanup has run?

[AUD027](../AUD027/AUD027_PYTHON_AUTOMATION_AND_CAPABILITY_AUDIT_2026_12_24.md) found 26 scripts that select their status; for 21 it is the only blocker. Today a program can only complete (0) or let an Error escape (1, with a diagnostic). The need is not urgent: no automated consumer was found that treats 2 or 3 differently from 1.

## 2. Constraints

- **PROCESS_IO §28:** Process termination runs no cleanup callbacks, performs no implicit flush and is not operating-system exit.
- **PROCESS_IO §28.1 (D297-C1-R1):** 1 for failure, 130 for accepted interruption, 70 for internal failure.
- **FUTURES_AND_TASKS §24:** a completing RootTask waits for its structured children.
- **PROCESS_IO §§22 and 26:** another Actor may receive a proxy of `process`; isolated parallel work cannot.
- **EXTERNAL_PROCESS §5:** a child ended by a signal gives `exitCode() === null` and exposes no signal number.

## 3. Prior art

| System | Mechanism | Contribution |
|---|---|---|
| [Python](https://docs.python.org/3/library/sys.html#sys.exit), [Ruby](https://github.com/ruby/ruby/blob/master/process.c) | `exit` raises `SystemExit` | Cleanup runs, but the exit can be intercepted. Python uses 120 when the final flush fails |
| [Node.js](https://github.com/nodejs/node/blob/main/doc/api/process.md) | `process.exitCode` and `process.exit()` | Recommends `exitCode`, because `exit()` can truncate stdout |
| [Deno](https://github.com/denoland/deno/blob/main/cli/tsc/dts/lib.deno.ns.d.ts) | `Deno.exitCode` and `Deno.exit()` | Validates the type. In a worker, `exit()` closes only that worker |
| [Dart](https://github.com/dart-lang/sdk/blob/main/sdk/lib/io/process.dart) | Global `exitCode` and `exit()` | The last assignment from any isolate wins; `exit()` skips `finally` |
| [Go](https://github.com/golang/go/blob/master/src/os/proc.go) | `os.Exit` | Deferred functions do not run. Recommends 0–125 |
| [Rust](https://github.com/rust-lang/rust/blob/master/library/std/src/process.rs) | `ExitCode` returned from `main`, or `exit()` | Prefers returning; `ExitCode` is built from a `u8` |
| [C#](https://learn.microsoft.com/dotnet/api/system.environment.exitcode) | Result of `Main`, or `Environment.ExitCode` | The property is ignored when `Main` returns a value |
| [Java](https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/java/lang/Runtime.java) | `Runtime.exit` | Blocks forever; only the first call selects the status |
| [Erlang](https://github.com/erlang/otp/blob/master/erts/preloaded/src/init.erl) | `init:stop(N)` and `halt(N)` | Separates orderly stop from halt. Large codes are truncated on many platforms |

Upstream sources were read from their development branches on 2026-12-24. Systems with immediate exit lose cleanup or output, or need extra rules to keep them.

## 4. Candidates and scores (1–5)

- **A.** No change.
- **B.** A recorded status, applied on ordinary completion, settable only by the RootActor. **Selected.**
- **B′.** As B, for any Actor that holds a Process proxy.
- **C.** An operation that ends the program at once.
- **D.** The entry's result becomes the status.
- **E.** A distinguished Error that carries a status.

| Criterion | A | B | B′ | C | D | E |
|---|---|---|---|---|---|---|
| Correctness | 2 loses information | 5 keeps cleanup | 4 race between Actors | 2 conflicts with §28 | 3 changes existing programs | 3 can be intercepted |
| Protos alignment | 3 unchanged | 5 ordinary operation | 3 shared state | 2 new control transfer | 2 guesses intent | 2 expected result as failure |
| Pay for what you need | 3 need unmet | 5 one operation | 4 unused reach | 2 many rules | 4 no API | 3 new Error |
| Grow as you need | 4 open | 5 can be widened | 4 hard to narrow | 3 hard to withdraw | 3 tied to the value | 3 tied to Error |
| Future options | 5 all open | 4 fixes a name | 3 fixes concurrency | 2 fixes preemption | 3 fixes the final value | 3 fixes unwinding |
| Scalability | 5 neutral | 5 no coordination | 3 uncertain order | 2 must stop Actors | 5 local | 4 local to a Task |
| Simplicity | 5 unchanged | 4 one state | 3 plus ordering | 2 many interactions | 4 implicit rule | 3 special exception |
| Portability | 5 unchanged | 5 host independent | 5 as B | 3 host dependent | 4 needs a range | 5 host independent |
| Runtime cost | 5 none | 5 one integer | 5 almost none | 3 coordination | 5 none | 4 unwinding |
| Operability | 2 every failure is 1 | 4 clear precedence | 3 uncertain last writer | 2 loses output | 3 accidental statuses | 2 accidental capture |
| Reversibility | 4 additive later | 4 additive | 2 narrowing breaks | 2 | 2 | 2 |
| Evidence | 5 current | 5 Node.js, Deno, C# | 4 Dart | 3 mixed | 5 Rust, C# | 4 Python, Ruby |
| Total | 48 | **56** | 43 | 28 | 43 | 38 |

Confidence is medium for scalability and future options, high elsewhere. The totals are a comparison aid. C is rejected for its undefined interaction with `ensure`, Tasks and Actors; D for changing the meaning of a final Integer; E because an expected result can be caught as a failure. Passing the result of a function to `process.setExitCode` gives the convenience of D explicitly.

## 5. Incremental design

- **Smallest sufficient solution:** one operation, with no getter, constants or immediate exit.
- **Can it be added later?** Yes, without breaking the model. Until then migrated scripts return 1 for every failure and must be revised afterwards.
- **What must be rewritten if it is omitted now?** Nothing in the language; only those scripts.
- **What complexity would we regret building early?** C would require defining forced termination of Tasks and Actors now.
- **What would make us regret B?** A need to exit from deep code, or 32-bit Windows statuses. A separate exit operation and a wider range remain possible.
- **Scale and other runtimes:** the state is one integer per Process. It does not affect other Processes or nodes and does not depend on Truffle.

**Strongest argument against B:** it does not stop execution. A programmer used to `sys.exit(2)` can record 2 and continue without noticing.

## 6. Consequences

- **Change to D297:** status 0 for normal completion becomes the selected status, or 0. The rest of its precedence stays.
- **Normative owner:** `PROCESS_IO.md` §§22, 26, 28 and 28.1.
- **Implementation:** the Process protocol, launcher, JVM and Native tests, and guides, under [I223 #1695](https://github.com/protoslang/protos/issues/1695).

## 7. Related findings

- **Failed standard-output writes appear to be reported as successful.** `ProtosStandaloneHostedExecution.writableBackend` fails a write only when the stream throws, but `java.io.PrintStream`, the type of `System.out`, absorbs `IOException`. Contract rule 8 depends on a failed write being reported. Read from source, not reproduced. Tracked in [BUG068 #1694](https://github.com/protoslang/protos/issues/1694).
- **CLI guide.** `docs/guide/tools/cli.md` says that an uncaught Error prints `Runtime error:`, while `ProtosCli.reportUncaughtError` prints `Error:`. Its status table for direct execution omits 130.
