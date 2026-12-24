# D320 — Deferred native provider of the default execution capability: decision packet

Durable non-normative decision packet for [D320 #1709](https://github.com/protoslang/protos/issues/1709), prepared 2026-12-24. **The owner approved candidate A on 2026-12-24**; see the [ratification record](../../decisions/tooling/D320_A_DEFERRED_DEFAULT_EXECUTION_PROVIDER_RATIFIED_2026_12_24.md). Sections 1 to 3 and the choice between A and B were presented before the approval. The survey, candidates C to E and the scores were completed afterwards and did not change the contract. Source revision: [`a9af2c79c`](https://github.com/protoslang/protos/commit/a9af2c79c21f945f46827878bad854654184e16c).

## 1. Decision

A local program receives `execution` by default. Must the host load its native process provider before the program starts, or may it wait for the first `execution.start`?

## 2. Constraints

- [D307-C #1643](https://github.com/protoslang/protos/issues/1643): an unavailable default capability is reported before guest execution and its slot is absent. An explicit one refuses the bootstrap.
- `EXTERNAL_PROCESS.md` §3.6: every backend start failure fails the start Future with `IOError`.
- `EXTERNAL_PROCESS.md` §4: native creation never waits inside the Actor turn. The launch already runs on a host worker.

## 3. Current behavior

Opening the Context of a Process with `execution` builds `ProtosPosixProcessHandler`. It copies a shared library to a temporary file, loads it and links eleven functions.

The owner measured `print("hello")` on the JVM: 15 processes per variant, rotated order, one at a time, 0.4.358-SNAPSHOT, GraalVM CE 25.6.5.1.

| Variant | Median | Loaded classes |
|---|---:|---:|
| `--restricted` | 894.3 ms | 4112 |
| Default | 947.1 ms | 4574 |
| Only `execution` | 935.3 ms | 4465 |
| Every default except `execution` | 900.7 ms | 4220 |
| Each other capability alone | 881.4 to 900.7 ms | 4110 to 4182 |

Differences of up to about 13 ms are noise. Native was not measured.

From reading only: a provider that cannot be built aborts the start of a default program. D307-C requires a notice and an absent slot instead.

## 4. Prior art

| System | When the dependency is loaded | Failure | Source |
|---|---|---|---|
| GraalPy | POSIX library on the first native call | That call fails | [`GenerateNativeDowncallsProcessor`](https://github.com/oracle/graalpython/blob/6ae52304c75be9f855c3fcc407458c161bbcd38a/graalpython/com.oracle.graal.python.processor/src/com/oracle/graal/python/processor/GenerateNativeDowncallsProcessor.java#L181), [`NativePosixSupport`](https://github.com/oracle/graalpython/blob/6ae52304c75be9f855c3fcc407458c161bbcd38a/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/runtime/NativePosixSupport.java#L649) |
| Python, PEP 810 | A `lazy` import on first use | Raised at first use; laziness is explicit | [PEP 810](https://peps.python.org/pep-0810/) |
| Java | Eager or lazy resolution | A linkage error must appear at an action that might need the class | [JLS §12.1.2](https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html) |
| Windows linker | `/DELAYLOAD`: on the first call into the DLL | At that call, or earlier if the program loads all imports itself | [MSVC](https://learn.microsoft.com/en-us/cpp/build/reference/linker-support-for-delay-loaded-dlls?view=msvc-170) |
| POSIX `dlopen` | Caller chooses `RTLD_LAZY` or `RTLD_NOW` | `RTLD_NOW` reports it at load | [dlopen(3)](https://man7.org/linux/man-pages/man3/dlopen.3.html) |
| Deno | Permission is fixed by the command line | A denied operation fails when used | [Security](https://docs.deno.com/runtime/fundamentals/security/) |

Deferring is common, and the failure then belongs to the first use. The systems that offer both modes let the caller choose the early check, which matches keeping `--allow-execution` eager.

## 5. Candidates

- **A.** Default: cheap checks at start, load at the first `start`. Explicit option: load at start.
- **B.** Keep loading at start. Deferring the decision has the same effect.
- **C.** Load at the first `start` for both.
- **D.** Load on a background thread during startup.
- **E.** Remove `execution` from the default set.

## 6. Scores (1–5)

Confidence is high, except medium for portability and runtime cost: Native and other systems were not measured.

| | A | B | C | D | E | Main reason |
|---|---|---|---|---|---|---|
| Correctness / invariants | 4 | 5 | 2 | 4 | 2 | C weakens the explicit guarantee; E reopens D307-C |
| Protos alignment | 4 | 3 | 4 | 2 | 3 | D adds coordination |
| Pay for what you need | 5 | 1 | 5 | 2 | 5 | B charges every program |
| Grow as you need | 4 | 3 | 4 | 3 | 3 | A can later cover other providers |
| Future options | 4 | 4 | 3 | 3 | 3 | Returning to B stays possible |
| Scalability | 5 | 5 | 5 | 4 | 5 | One load per Process Context |
| Conceptual simplicity | 3 | 5 | 4 | 2 | 4 | A has two load times |
| Portability | 4 | 3 | 4 | 3 | 5 | A's checks omit it on unsupported systems |
| Runtime cost | 5 | 2 | 5 | 3 | 5 | About 40 to 50 ms on the JVM |
| Failure / operability | 3 | 5 | 2 | 2 | 4 | A finds a load failure later |
| Deferral / reversibility | 4 | 4 | 3 | 4 | 2 | E breaks programs that launch others |
| Evidence maturity | 5 | 5 | 4 | 2 | 4 | GraalPy uses the same mechanism |

Totals are omitted because they do not decide.

**Eliminated:** B charges every program for something few use. C removes the early check that an explicit request asks for. D still spends the CPU time and must report a failure while the program runs. E changes the owner's default for a cost that can be avoided.

## 7. Recommendation: A

The exact contract is in the [ratification record](../../decisions/tooling/D320_A_DEFERRED_DEFAULT_EXECUTION_PROVIDER_RATIFIED_2026_12_24.md#selected-contract).

**Strongest argument against A.** A script can do part of its work before it learns that it cannot launch programs. Today it would not start. A script that needs certainty can use `--allow-execution`.

## 8. Incremental design and stress test

- **Smallest sufficient solution:** A. It adds no option, cache or guest API.
- **Cost of deferring A:** none in compatibility; every run keeps paying the time.
- **What we would regret building now:** a general lazy-provider framework. Only one provider has a measured cost.
- **Several concurrent first starts:** they share one load.
- **Actors and Tasks:** the load runs on the host worker that already launches, outside every Actor turn.
- **Process termination during the load:** the existing custody of a launch in flight applies.
- **Owned groups ([I224 #1699](https://github.com/protoslang/protos/issues/1699)):** `startGroup` would use the same provider, so the same rule should apply to it.
- **Requirement that would make us regret A:** programs that must know before acting whether launching works. The escape paths are `--allow-execution` or a future query operation.

## 9. Coverage

`EXTERNAL_PROCESS.md` §§1 to 4, the default-grant section of `PROCESS_IO.md`, the native provider, the Context construction and the launch path were read. The rest of both documents was searched.
