# D317 — Pseudoterminal support for external processes: decision packet

Durable non-normative decision packet for [D317 #1678](https://github.com/protoslang/protos/issues/1678), prepared 2026-12-24 under GITHUB010/GITHUB021. **The owner approved candidate A on 2026-12-24**; see the [ratification record](../../decisions/language/D317_A_NO_PSEUDOTERMINAL_SUPPORT_RATIFIED_2026_12_24.md). The packet was presented in the active interaction in Spanish; this is its English record.

Source revision: [`fb25b17c4`](https://github.com/protoslang/protos/commit/fb25b17c479b2c8c660796ad63ba4769735eef88). All findings come from reading. No build, test, Protos program or `script` command was run.

## 1. Decision

Should a Protos program be able to start a child attached to a pseudoterminal (PTY) and exchange its input and output, or should this stay outside Protos?

The need is smaller than the Issue suggests. [AUD027](../AUD027/AUD027_PYTHON_AUTOMATION_AND_CAPABILITY_AUDIT_2026_12_24.md) lists three affected migration candidates:

- **One uses a PTY directly:** `validate_repl_pty` in [`dist/validate_native.py`](https://github.com/protoslang/protos/blob/fb25b17c479b2c8c660796ad63ba4769735eef88/dist/validate_native.py#L1259), about 90 lines.
- **The other two open none.** `dist/test_external_foreign_providers.py` uses the harness `dist/terminal_screen_pty.py`, which AUD027 keeps in Python. `tools/ci_interop/artifacts.py` only imports the other two.
- **PTY support would unblock no script.** `validate_native.py` would still be blocked by CPU affinity, FFI and process termination.

No consumer was found outside tests. A shell such as [INC002 #1004](https://github.com/protoslang/protos/issues/1004) mainly needs its children to inherit its own terminal, plus job control. A PTY serves terminal emulators, multiplexers, recording and remote terminals.

## 2. Constraints

- [EXTERNAL_PROCESS.md](https://github.com/protoslang/protos/blob/fb25b17c479b2c8c660796ad63ba4769735eef88/spec/io/EXTERNAL_PROCESS.md) (D229-B1) fixes `start` with exactly four arguments and three separate byte endpoints. PTY, sessions and groups are outside it (§§2, 6 and 10).
- Closing an endpoint is never a termination request (§6). Closing the master side of a PTY hangs up the session and can end the child, so a PTY child would need a different contract.
- [FFI.md](https://github.com/protoslang/protos/blob/fb25b17c479b2c8c660796ad63ba4769735eef88/spec/semantics/FFI.md) limits native authority to the RootActor. Calls are synchronous and block their Actor.
- The [native launcher](https://github.com/protoslang/protos/blob/fb25b17c479b2c8c660796ad63ba4769735eef88/src/main/native/process/protos_posix_process.c) supports Linux only.

## 3. Prior art

| System | Contribution |
|---|---|
| [Python `pty`](https://github.com/python/cpython/blob/main/Lib/pty.py) | Separate module, Unix only. Its documentation warns that `fork` is unsafe on macOS when mixed with higher-level system APIs |
| [Ruby `PTY`](https://github.com/ruby/ruby/blob/master/ext/pty/pty.c) | Standard extension. Once the slave is closed, a read returns `nil` on FreeBSD and raises `EIO` on Linux |
| [Go `creack/pty`](https://github.com/creack/pty) | External library. `StartWithSize` is unsupported on Windows |
| [Rust `portable-pty`](https://github.com/wezterm/wezterm/blob/main/pty/src/lib.rs) | Own types for master and slave. Treats `EIO` as end of data |
| [node-pty](https://github.com/microsoft/node-pty) | External package, used mainly by terminal emulators |
| [Bun](https://github.com/oven-sh/bun/blob/main/docs/runtime/child-process.mdx) | Built in, as a launch option. The three ordinary streams become `null` |
| [erlexec](https://github.com/saleyn/erlexec) (Erlang) | External library. In OTP itself, a code search showed `openpty` used only by `run_erl` |
| [pty4j](https://github.com/JetBrains/pty4j) (Java) | Needs native code for `fork` and `exec` |
| [Windows ConPTY](https://github.com/MicrosoftDocs/Console-Docs/blob/main/docs/creating-a-pseudoconsole-session.md) | A different model. Bun documents that it re-encodes output, which is not byte-identical |
| [Linux `n_tty.c`](https://github.com/torvalds/linux/blob/master/drivers/tty/n_tty.c) | Reading after the other side has closed gives `EIO` |

Sources were read from moving branches on 2026-12-24. The POSIX text itself was not read directly.

A separate library is the usual answer. Most of these systems merge stdout and stderr, and need their own rules for size and end of data. On macOS there are [user reports of lost output](https://developer.apple.com/forums/thread/663632) when the child ends before its output is read; no official documentation of this was found.

## 4. Candidates

- **A.** No change; the harnesses stay in Python. This is also the deferral candidate. **Selected.**
- **B.** `script` as an external program. It appears sufficient for the REPL check, with limits visible in [util-linux 2.40.2](https://github.com/util-linux/util-linux/blob/v2.40.2/lib/pty-session.c):
  - when its input is not a terminal, the PTY starts without a size; the command would have to set it with `stty`, and it cannot be changed from outside;
  - the command runs through a shell;
  - a signal is returned as 128+n, the same as a normal exit with that code; and
  - the options differ on BSD.
- **C.** A library over `std:ffi`. It looks possible without `fork`: open the master through FFI and start `sh` with `setsid --ctty`. The descriptor would be outside Protos custody, and reads would block the Actor.
- **D.** An opt-in launch mode of the execution capability. The most complete. The C launcher already performs `fork` and `exec` and could add the session and terminal. The Truffle process API in use has no PTY option, so another path would be needed.

## 5. Scores (1–5)

| Criterion | A | B | C | D |
|---|---|---|---|---|
| Correctness | 4 contract intact | 3 ambiguous status | 2 no custody | 5 exact contract |
| Protos alignment | 5 nothing new | 4 composition | 2 bypasses custody | 3 new category |
| Pay for what you need | 5 no cost | 5 no API | 3 a module for one use | 2 one use |
| Grow as you need | 5 D is additive | 4 replaceable | 2 would be rebuilt | 5 extensible |
| Future options | 5 all open | 5 all open | 3 fixes an API | 4 fixes names |
| Scalability | 5 neutral | 3 extra process | 2 blocks the Actor | 4 I/O per child |
| Simplicity | 5 unchanged | 4 shell and `stty` | 2 many steps | 3 second child kind |
| Portability | 5 unchanged | 2 options differ | 1 Linux x86-64 | 3 Windows differs |
| Runtime cost | 5 none | 3 extra process | 3 polling | 4 only when used |
| Failure / operability | 3 need unmet | 2 ambiguous failures | 1 leaks possible | 4 defined failures |
| Reversibility | 5 additive later | 5 nothing public | 4 a module | 3 public contract |
| Evidence | 5 current state | 3 not run | 2 not tried | 4 wide precedent |
| **Total** | **57** | **43** | **27** | **44** |

Confidence is high for A, medium for B and D, and low for the cost and feasibility of C. The totals are a comparison aid.

**Red flags:** D is overengineering for the present need. C is rejected for custody and blocking.

## 6. Incremental design

- **Smallest sufficient solution:** A. The only direct use already works in Python.
- **Can it be added later?** Yes, as a new operation and type. `start`, `ChildProcess` and their endpoints would not change.
- **What must be rewritten if it is omitted now?** Nothing in the language; only the harnesses that someone chooses to migrate.
- **What would we regret building now?** Fixing hang-up, end of data and session ownership for a single test.
- **What would make us regret A?** An approved application that needs a live terminal. The escape path is D.
- **Scale and other runtimes:** A adds no state, threads or dependency on Truffle. D would add a descriptor and I/O work per child.

**Strongest argument against A:** Protos already has `Screen` and a terminal editor, yet its users cannot test their own terminal applications from Protos.

## 7. Consequences

- **A:** none for the specification, implementation or compatibility.
- **D, if reopened:** extend `EXTERNAL_PROCESS.md` and `BYTE_IO.md`, and review `PROCESS_IO.md`, `ACTORS.md`, `PARALLEL_EXECUTION.md` and `COMMANDS.md`.

## 8. Later information

When the packet was presented, D313 was open and was given as one more reason to wait. [D313-C](../../decisions/language/D313_C_OWNED_PROCESS_GROUP_RATIFIED_2026_12_24.md) was ratified before publication. The scores and the recommendation do not depend on it.

The packet also noted that a child can probably open `/dev/tty`, because the launcher creates no new session. [D316](../D316/D316_HIDDEN_TERMINAL_INPUT_PACKET.md) covers that point.
