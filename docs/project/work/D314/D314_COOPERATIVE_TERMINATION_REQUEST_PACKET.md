# D314 — Cooperative cleanup on a host termination request: decision packet

Durable non-normative decision packet for [D314 #1675](https://github.com/protoslang/protos/issues/1675), prepared 2026-12-24 under GITHUB010/GITHUB021. **The owner approved candidate B on 2026-12-24**; see the [ratification record](../../decisions/language/D314_B_COOPERATIVE_TERMINATION_REQUEST_RATIFIED_2026_12_24.md) for the exact contract. The packet was presented in the active interaction in Spanish; this is its English record.

Source revision: [`fb25b17c4`](https://github.com/protoslang/protos/commit/fb25b17c479b2c8c660796ad63ba4769735eef88). Statements about the runtime come from reading source. No build, test or Protos program was run.

## 1. Decision

Can a standalone program run its cleanup when the host asks it to end, and under what contract?

- Today SIGTERM ends the program without running `ensure`. No shutdown hook was found in the Protos sources, so child processes may be left alive.
- [AUD027](../AUD027/AUD027_PYTHON_AUTOMATION_AND_CAPABILITY_AUDIT_2026_12_24.md) counts 4 affected candidates, 3 with direct use. **D314 is not the only blocker of any of them**: they also need D312 and D313. Both are now ratified and pending implementation.

## 2. Constraints

- **D297-C1-R1:** the option takes no value and is off by default. It covers SIGINT on Linux x86-64. Repeated requests add nothing and there is no deadline.
- **D312-B:** the precedence is 70, 1, 130, the selected status, then 0.
- **FUTURES_AND_TASKS §§23 and 24:** cancellation is observed only at suspensions. Cleanup that is already unwinding is shielded from that same cancellation and has no deadline.
- **PROCESS_IO §28:** Process termination runs no guest cleanup.

## 3. Prior art

| System | Behavior | Contribution |
|---|---|---|
| [Python `asyncio.Runner`](https://github.com/python/cpython/blob/38983f7d4173eeb9226582b494fa406f26096efe/Lib/asyncio/runners.py) | SIGINT cancels the main task; SIGTERM does not | The same asymmetry as Protos |
| [Go](https://github.com/golang/go/blob/d202d3e015894fd6c6157e661238197cd142d12c/src/os/signal/doc.go) | Delivers signals over channels | A general API. SIGINT or SIGHUP inherited as ignored stays ignored until `Notify` |
| [Node.js](https://github.com/nodejs/node/blob/2315006bd65ce19a776c8076698a03320358e076/doc/api/process.md) | One event per signal; the default exits with 128+n | Supports 143. A listener removes the default exit |
| [Java](https://github.com/openjdk/jdk/blob/2c90cf519f15c4e118f7f76c27f95e04032eaf49/src/java.base/unix/classes/java/lang/Terminator.java) | HUP, INT and TERM run the hooks and exit with 128+n | Treats the three alike |
| [Erlang/OTP](https://github.com/erlang/otp/blob/297479a5012a973030594a3118fa7289b26c5e33/lib/kernel/src/erl_signal_handler.erl) | SIGTERM starts `init:stop()` | Orderly stop by default |
| [.NET Hosting](https://github.com/dotnet/runtime/blob/4b7d5b97fb12c876d8d84568265c02cdf4d56048/src/libraries/Microsoft.Extensions.Hosting/src/Internal/ConsoleLifetime.netcoreapp.cs) | INT, QUIT and TERM request the same stop | One policy for several signals |
| [systemd](https://github.com/systemd/systemd/blob/415091c52e906c49b3f3900826adc66063481290/man/systemd.kill.xml), [Kubernetes](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/) | SIGTERM, a wait, then SIGKILL | The supervisor sets the deadline |
| [GNU `timeout`](https://github.com/coreutils/coreutils/blob/e4d4d72b1321229ee84abace1f8fb688e5d915ae/doc/coreutils.texi) | SIGTERM only, unless `-k` is given | Without `-k`, a program that does not cooperate does not end |
| [GitHub Actions runner](https://github.com/actions/runner/blob/55f52e57985ab40b2bce0e5747564787525abaae/src/Runner.Sdk/ProcessInvoker.cs) | SIGINT, 7.5 s, SIGTERM, 2.5 s, kill | **Both signals arrive in sequence in practice** |

Upstream sources were read on 2026-12-24. The last row is the most useful: today, with the option selected, the runner's SIGTERM cuts short the cleanup that its SIGINT started.

## 4. Candidates and scores (1–5)

- **A.** No change, or defer.
- **B.** SIGTERM as a second source of the same option. **Selected.**
- **B′.** As B, but on by default.
- **C.** A separate option for SIGTERM.
- **D.** A general signal API.
- **E.** As B, but a second request ends the program.

| Criterion | A | B | B′ | C | D | E |
|---|---|---|---|---|---|---|
| Correctness | 3 cleanup is lost | 4 widens D297 | 2 changes every program | 5 D297 intact | 3 new rules | 2 contradicts D297 |
| Protos alignment | 4 unchanged | 5 same mechanism | 3 hidden effect | 4 one more option | 2 new institution | 4 extra rule |
| Pay for what you need | 4 small need | 5 no new surface | 3 everyone pays | 3 two options | 1 excessive | 4 close to B |
| Grow as you need | 4 additive | 4 accepts more sources | 3 hard to narrow | 4 one option per source | 3 fixed API | 4 as B |
| Future options | 5 all open | 4 joins INT and TERM | 3 fixes the default | 5 separate | 2 fixes signals | 4 as B |
| Scalability | 5 neutral | 5 one request | 5 same | 5 same | 3 subscribers | 5 same |
| Simplicity | 5 unchanged | 5 one rule | 4 an exception | 3 combinations | 1 many rules | 3 two phases |
| Portability | 5 unchanged | 4 Linux | 3 default per host | 4 Linux | 2 visible signals | 4 Linux |
| Runtime cost | 5 none | 5 one handler | 4 always active | 5 one handler | 3 event delivery | 5 one handler |
| Operability | 2 abrupt end | 4 cleans and reclaims children | 2 programs that do not end | 3 INT then TERM cuts cleanup | 3 depends on the program | 3 INT then TERM cuts cleanup |
| Reversibility | 5 additive later | 3 removal breaks users | 1 | 4 separate | 1 | 3 as B |
| Evidence | 5 current | 5 .NET, Java | 3 mixed | 5 | 4 Go, Node.js | 4 |
| Total | 52 | **53** | 36 | 50 | 28 | 45 |

Confidence is medium for growth, future options and operability, high elsewhere. The totals are a comparison aid, and one point between A and B decides nothing.

- **B′** is rejected because a calculation without suspensions would no longer end under `timeout 10 protos ...`.
- **D** is overengineering: no case needs to observe signals.
- **E** would end the cleanup in the real GitHub Actions sequence.
- **C** is viable, but a user who selects SIGINT only would still suffer that cut.

## 5. Incremental design

- **Smallest sufficient solution:** B, with no deadline, visible signal or new option.
- **Can it be added later?** Yes. Only §28.1, the launcher, the tests and the guides change.
- **What must be rewritten if it is omitted now?** Nothing in the language.
- **What complexity would we regret building early?** Deadlines and escalation, which duplicate the supervisor.
- **What would make us regret B?** A need for different policies for the two signals. An additional option could separate them.
- **Scale and other runtimes:** there is one request per program, and existing propagation reaches its Tasks and Actors. The contract does not depend on Truffle.

**Strongest argument against B:** it removes a way out. Today `kill` ends a program that uses the option and ignores Ctrl+C; with B it needs `kill -9`. The demand is also small, so deferring was reasonable.

## 6. Consequences

- **Changes to D297 and D312-B:** listed in the ratification record.
- **Compatibility:** the option has been in releases since `v0.4.287`. Its users will see different behavior on SIGTERM.
- **systemd:** it treats exit status 143 as a failure unless `SuccessExitStatus=` lists it.
- **Normative owner:** `PROCESS_IO.md` §28.1.
- **Order:** implementing it after [I223 #1695](https://github.com/protoslang/protos/issues/1695) is advisable, because both change the same precedence. It is not a hard dependency.

## 7. Related finding

When a program starts with SIGINT inherited as ignored, as is common for `protos ... &` inside a script, neither the [JVM](https://github.com/openjdk/jdk/blob/2c90cf519f15c4e118f7f76c27f95e04032eaf49/src/hotspot/os/posix/jvm_posix.cpp) nor [Native Image](https://github.com/oracle/graal/blob/7b92e53c689d1a2b10f7a65b649365e980b50087/substratevm/src/com.oracle.svm.core.posix/src/com/oracle/svm/core/posix/PosixSignalHandlerSupport.java) installs the handler. `StandaloneInterruption.install()` in `ProtosCli.java` does not detect it, so the option has no effect and gives no notice, although D297 rule 9 requires a visible failure. Read from source, not reproduced. Rule 7 of D314-B accepts this behavior, so no separate BUG was opened.
