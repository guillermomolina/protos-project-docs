# D316 — Hidden terminal input for secrets: decision packet

Durable non-normative decision packet for [D316 #1677](https://github.com/protoslang/protos/issues/1677), prepared 2026-12-24 under GITHUB010/GITHUB021. **The owner approved candidates A and D together on 2026-12-24**, on a condition that was then met; see the [ratification record](../../decisions/language/D316_A_D_NO_HIDDEN_INPUT_API_RATIFIED_2026_12_24.md). The packet was presented in the active interaction before approval and is published here afterwards. Source revision: [`9c532f2ec`](https://github.com/protoslang/protos/commit/9c532f2ecd97888d7f7b6fa711f47482a7bdcc7d). Except for section 9, findings about Protos come from reading.

## 1. Decision

How does a terminal program ask for one secret, such as a token or password, without showing it on screen?

## 2. Constraints and findings

- No Protos operation reads a line with echo disabled.
- `Screen` ([TERMINAL.md](https://github.com/protoslang/protos/blob/9c532f2ecd97888d7f7b6fa711f47482a7bdcc7d/spec/io/TERMINAL.md)) takes the whole screen, belongs to the RootActor, needs `ncursesw` and `libc` to be authorized, and is supported only on Linux x86-64.
- **An external command is more viable than the Issue assumed.** A child of `execution.start` receives pipes, but it can open `/dev/tty`: the [native provider](https://github.com/protoslang/protos/blob/9c532f2ecd97888d7f7b6fa711f47482a7bdcc7d/src/main/native/process/protos_posix_process.c) calls neither `setsid` nor `setpgid`, so the child keeps the controlling terminal and the foreground process group.
- `execution` is a default grant of a local program (D307-C, [PROCESS_IO.md](https://github.com/protoslang/protos/blob/9c532f2ecd97888d7f7b6fa711f47482a7bdcc7d/spec/io/PROCESS_IO.md)).
- `std:ffi` can already change terminal modes; the Screen adapter does so through `ioctl`. It requires authorizing `libc`, which is trusted in-process code.
- [D313-C](../../decisions/language/D313_C_OWNED_PROCESS_GROUP_RATIFIED_2026_12_24.md) does not change `start`. A child of the future `startGroup` is outside the foreground group and would normally be stopped when it uses the terminal, so it is not suitable here.
- AUD027 found one consumer, a script in a private repository. It prefers an environment variable and prompts only when the variable is missing.

Boundaries set by the Issue: no general terminal-mode API, no promise that the secret is erased from memory, and no change to the `Screen` contract.

## 3. Prior art

| System | Reads from | Without a terminal | Restoration |
|---|---|---|---|
| [Python `getpass`](https://github.com/python/cpython/blob/3.14/Lib/getpass.py) | `/dev/tty`, then standard input | Warns and reads visibly | `finally` |
| [Go `x/term`](https://github.com/golang/term/blob/master/term_unix.go) | A given descriptor | Error | `defer`; does not cover death by a signal ([open issue](https://github.com/golang/go/issues/31180)) |
| [Java 25 `Console`](https://github.com/openjdk/jdk/blob/jdk-25%2B36/src/java.base/share/classes/jdk/internal/io/JdkConsoleImpl.java) | The console | The built-in console is not available | `finally` and a shutdown hook |
| [Rust `rpassword`](https://github.com/conradkleinespel/rpassword/blob/HEAD/src/unix.rs) | `/dev/tty` | Not checked | Restores, then raises SIGINT |
| [Bash `read -s`](https://github.com/bminor/bash/blob/devel/builtins/read.def) | Standard input or a given descriptor | Reads without hiding | Own cleanup, including a hook for signals |
| [Erlang/OTP 28](https://github.com/erlang/otp/blob/master/lib/stdlib/src/io.erl) | The shell in raw mode | Not checked | Left to the program |
| Node.js | No hidden mode in `readline` | — | [External packages](https://www.npmjs.com/package/mute-prompt) |

The sources were read on 2026-12-24; the Node.js row rests on search results. Several links follow moving branches.

Lessons: read from the controlling terminal, never fall back to visible input, and restore the terminal before the process ends.

## 4. Candidates

- **A.** No change: an environment variable, a file or standard input.
- **B.** Compose it from `Screen`. Disproportionate for one line.
- **C1.** A module over `std:ffi`. A clean API, but it requires authorizing `libc` and works only on Linux x86-64.
- **C2.** A host capability. The strongest restoration, but it needs a new grant, a change to the closed set of D307-C and production Java.
- **D.** A documented recipe that starts `bash`. No new API; `bash` must be installed.

Rejected: wrapping D in a library. It would hide a dependency on `bash` behind an API that looks portable.

## 5. Scores (1–5)

Confidence is medium for C1, C2 and D, which lacked terminal evidence when scored, and high for A and B.

| | A | B | C1 | C2 | D | Main reason |
|---|---|---|---|---|---|---|
| Correctness / invariants | 3 | 3 | 4 | 5 | 4 | A does not prompt; C2 can restore when the process ends |
| Protos alignment | 5 | 3 | 4 | 2 | 5 | C2 adds a special capability |
| Pay for what you need | 5 | 2 | 2 | 1 | 5 | There is one consumer |
| Grow as you need | 4 | 2 | 4 | 3 | 5 | A and D commit to no API |
| Future options | 5 | 4 | 4 | 3 | 5 | C2 commits to a grant |
| Scalability | 5 | 3 | 3 | 4 | 4 | B and C1 occupy the RootActor |
| Conceptual simplicity | 5 | 2 | 3 | 2 | 4 | D needs a line of shell |
| Portability | 5 | 2 | 2 | 4 | 3 | B and C1 are Linux x86-64 only |
| Runtime cost | 5 | 3 | 4 | 3 | 4 | D starts one process per prompt |
| Failure / operability | 4 | 2 | 3 | 5 | 3 | D gives poor diagnostics |
| Cost of deferral / reversibility | 5 | 4 | 3 | 2 | 5 | A public API is hard to withdraw |
| Evidence / risk | 5 | 4 | 3 | 3 | 3 | D had not been run |
| **Total** | **56** | **34** | **39** | **37** | **50** | Guidance only |

A scores highest but does not answer the question, so A and D are recommended together.

## 6. Incremental design

- **Smallest sufficient solution:** the recipe. No current requirement justifies more.
- **Can an API be added later?** Yes, without breaking anything. C1 would be a new module. C2 would also need a grant and a change to D307-C.
- **What would have to be rewritten?** Only programs that choose to replace the recipe.
- **What would we regret building now?** A public API, with signal tests on JVM and Native, for one script.

## 7. Future scenarios

- **What would make us regret this?** Several distributed programs that ask for secrets, systems without `bash`, or Windows support.
- **Escape path:** C1 or C2, as above.
- **Scale:** each prompt uses one child, and a terminal serves one user. Services and distributed execution are not affected.

## 8. Strongest argument against

Asking for a secret is a basic need of a command-line program, and a shell recipe is easy to copy incorrectly. If Protos should offer it directly, C2 is preferable to C1 because of its restoration.

## 9. Terminal check

The owner ran this program twice on 2026-12-24 with `bin/protos`, on the default grants. The checkout was at `1ec8723e7`, a local I221 commit; the revision of the built binary was not recorded.

```protos
script: "IFS= read -r -s -p \"$1\" s </dev/tty 2>/dev/tty || exit 1; printf '\\n' >/dev/tty; printf %s \"$s\""
child: execution.start("bash", ["-c", script, "bash", "Secret: "], Map(), null).value()
child.stdin().close().value()
reader: TextReader(child.stdout(), Encoding.UTF8)
secret: reader.readLine(4096).value()
status: child.wait().value()

if(status.exited() && (status.exitCode() == 0)) {
    length: 0
    if(secret !== null) { length = secret.size() }
    print(length)
} else {
    print("no secret: cancelled or no terminal")
}
```

| Check | Result |
|---|---|
| Typed text is not shown | PASS |
| The program receives the text | PASS: it printed `3` |
| Echo is on after a normal read | PASS: `stty -a` reported `echo` |
| Echo is on after Ctrl+C during the prompt | PASS: `stty -a` reported `echo` |
| SIGTERM, no terminal, Native executable | Not run; left to DOC032 |

The Ctrl+C state was read from the interactive Bash that started the program. That shell can restore terminal settings itself in some cases, so DOC032 should also check it without an interactive shell.
