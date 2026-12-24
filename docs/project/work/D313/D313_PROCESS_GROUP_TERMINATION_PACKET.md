# D313 — Termination of an external process and its descendants: decision packet

Durable non-normative decision packet for [D313 #1674](https://github.com/protoslang/protos/issues/1674), prepared 2026-12-24 under GITHUB010/GITHUB021. **The owner approved candidate C on 2026-12-24**; see the [ratification record](../../decisions/language/D313_C_OWNED_PROCESS_GROUP_RATIFIED_2026_12_24.md) for the exact contract. The packet was presented in the active interaction in Spanish; this is its English record.

Source revision: [`9c532f2ec`](https://github.com/protoslang/protos/commit/9c532f2ecd97888d7f7b6fa711f47482a7bdcc7d). Statements about the runtime come from reading source. No build, test or Protos program was run.

## 1. Decision

How does a Protos program make sure that a child process and the processes it started have ended, for example after a deadline?

- `terminate()` only sends a request to the direct child (`EXTERNAL_PROCESS.md` §7).
- The Linux launcher creates no group or session, so today there is no unit that can be ended.
- `timeout -k` sends SIGKILL only when the command it started is still running. A descendant that ignores SIGTERM can survive.

[AUD027](../AUD027/AUD027_PYTHON_AUTOMATION_AND_CAPABILITY_AUDIT_2026_12_24.md) counts 9 affected candidates, 6 with direct use and 2 with no other blocker. The need is not urgent and matters only if those harnesses are migrated.

| Script | Real use |
|---|---|
| `scripts/i190-a.py` | New session; SIGKILL to the group on timeout |
| `scripts/publication_validation.py` | New session; SIGTERM, then SIGKILL to the group |
| `scripts/publication_race_harness.py` | Ends its direct child; crash recovery signals a former group |
| `scripts/maven_local_repository_harness.py` | Ends its direct child only |

`restart-integration.py` of the example application could not be read: the branch named by the audit returned 404.

## 2. Constraints

- **D229-B1** fixes the exact list of operations and defers force-kill and process groups. Candidate C needs that point reopened explicitly.
- The explicit grant, Process custody, `wait()` independent of EOF, and cancellation that never ends a child are kept.
- PIDs and signal numbers are not exposed, and `terminate()` keeps its meaning.

## 3. Prior art

| System | Contribution |
|---|---|
| [POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap04.html) | A group is signalled as a unit. Its identifier is not reused while the group exists |
| [Linux cgroup v2](https://docs.kernel.org/admin-guide/cgroup-v2.html) | `cgroup.kill` ends the whole tree and handles concurrent forks, but needs delegation |
| [Windows job objects](https://learn.microsoft.com/en-us/windows/win32/procthread/job-objects) | End every process in the job. New child processes join it by default |
| [systemd](https://www.freedesktop.org/software/systemd/man/latest/systemd.kill.html) | SIGTERM, then SIGKILL, to the whole control group. Advises against ending only the main process |
| [Python](https://docs.python.org/3/library/subprocess.html) | Optional group or session. The timeout of `communicate()` does not end the child |
| [Go](https://pkg.go.dev/os/exec) | `WaitDelay` limits the wait, but only the direct child is ended |
| [Rust](https://doc.rust-lang.org/std/process/struct.Child.html) | `Child::kill` affects the child only; groups are a Unix extension |
| [Node.js](https://nodejs.org/api/child_process.html) | Documents that on Linux the children of a child are not terminated with it |
| [Java](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Process.html) | `descendants()` is a snapshot |
| [.NET](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.process.kill) | `Kill(true)` ends the descendant tree; `WaitForExit` does not reflect the descendants |
| [Erlang, with MuonTrap](https://muontrap.hexdocs.pm/readme.md) | Closing a port sends no signal; the library adds cgroups on Linux |
| [Swift](https://github.com/swiftlang/swift-subprocess) | A configurable teardown sequence that always ends in forced termination |

The Erlang row relies on a search summary of the MuonTrap documentation. The other pages were fetched on 2026-12-24. The common lesson is that containment must be set up at launch; looking for descendants later has races.

## 4. Candidates and scores (1–5)

- **A.** No change.
- **B.** Force-kill of the direct child.
- **C.** An optional group at launch. **Selected.**
- **D.** A deadline inside the Core operation.
- **E.** An external supervisor program.
- **F.** Walk the process tree and end what is found.
- **G.** Require a cgroup or job.

| Criterion | A | B | C | D | E | F | G |
|---|---|---|---|---|---|---|---|
| Correctness | 2 processes remain | 3 child only | 4 except those that leave | 3 mixes deadline and termination | 3 depends on supervisor | 2 races | 5 whole tree |
| Protos alignment | 3 unchanged | 4 small | 4 explicit mechanism | 2 policy in Core | 2 external institution | 2 guesses membership | 2 tied to the host |
| Pay for what you need | 4 nothing new | 3 need unmet | 4 two operations | 2 more rules | 2 new dependency | 3 scanning | 1 excessive |
| Grow as you need | 4 additive | 3 does not reach the tree | 5 allows cgroup or job | 2 fixed policy | 3 separate | 3 limited | 3 rigid |
| Future options | 5 all open | 4 open | 4 fixes "group" | 2 fixes timing | 4 open | 3 fixes discovery | 2 fixes the mechanism |
| Scalability | 3 leftovers accumulate | 3 same | 4 one request per group | 4 same | 3 extra process | 2 scans processes | 5 kernel |
| Simplicity | 5 unchanged | 4 one operation | 4 one more mode | 2 many rules | 2 two programs | 3 hidden races | 3 setup rules |
| Portability | 5 unchanged | 5 general | 4 POSIX and Windows | 4 same | 2 per host | 3 per host | 1 fails without delegation |
| Runtime cost | 5 none | 5 none | 4 only when used | 4 timer | 3 extra process | 3 scanning | 3 setup |
| Operability | 1 no remedy | 3 partial | 4 observable end | 4 same | 3 indirect | 1 silent omissions | 4 observable end |
| Reversibility | 5 additive later | 3 may be superseded | 4 additive | 2 hard to narrow | 5 removable | 2 weak promise | 2 hard to relax |
| Evidence | 4 current | 5 common | 4 POSIX, Windows | 4 Go, Swift | 3 mixed | 4 Java, .NET | 3 service managers |
| Total | 46 | 45 | **49** | 35 | 35 | 31 | 34 |

Confidence is medium for scalability, portability and future options, high elsewhere. The totals are a comparison aid. A and B do not meet the need; D puts policy in Core; E adds a dependency; F fails silently; G would not work in the inspected development container, where cgroups are mounted read-only.

## 5. Incremental design

- **Smallest sufficient solution:** two operations. Membership must be decided at launch, and ending the group needs a request.
- **Can it be added later?** Yes, without breaking the model.
- **What must be rewritten if it is omitted now?** Nothing in the language; the affected harnesses stay in Python.
- **What complexity would we regret building early?** Deadlines in Core, selectable signals, member listing or resource limits.
- **What would make us regret C?** A need to contain programs that leave the group on purpose. A strict mode based on a cgroup or job remains possible.
- **Scale and other runtimes:** each child already counts against the current limit of 16. A group with leftovers would keep its place until it ends. The group is local to one host and the contract does not depend on Truffle.

**Strongest argument against C:** a group is not every descendant. A nested program that creates its own session escapes, as the child of `publication_validation.py` does. A child in its own group also stops receiving Ctrl+C from the terminal, and can outlive a host that dies abruptly. This is why the mode is optional.

## 6. Implementation risks

- **Identifier reuse.** The provider now reaps the child as soon as it exits. For a group, the exit must be observed without reaping until the forced request has been sent.
- **Zombies.** They must not count as executing members, because PID 1 of some containers does not reap them.
- **Truffle.** `ProcessHandler.ProcessCommand` has no field for the group mode. A private host channel is needed; if it is a durable architecture choice, it goes through a PLAT decision.
- **Platforms.** The native provider supports Linux only, so other hosts would reject `startGroup` at first.

## 7. Related finding

`_terminate_group` in `scripts/publication_validation.py` returns when the direct child exits after SIGTERM, so a descendant that ignores SIGTERM can survive. Read from source, not reproduced. Tracked in [BUG069 #1698](https://github.com/protoslang/protos/issues/1698).
